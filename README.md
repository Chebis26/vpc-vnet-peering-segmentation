# VPC & VNet Peering + Network Segmentation

[![AWS](https://img.shields.io/badge/AWS-VPC_Peering-FF9900?logo=amazon-aws)](https://aws.amazon.com/)
[![Azure](https://img.shields.io/badge/Azure-VNet_Peering-0078D4?logo=microsoft-azure)](https://azure.microsoft.com/)
[![Terraform](https://img.shields.io/badge/Terraform-1.7+-623CE4?logo=terraform)](https://www.terraform.io/)

> **JD Alignment:** "Ability to design and implement VPC and VNet peering, hybrid connectivity solutions, and multi-region or multi-cloud architectures"

Production VPC/VNet peering patterns: hub-and-spoke, full mesh, cross-account, cross-region, and security zone segmentation with Terraform automation.

---

## Peering Patterns Comparison

```
PATTERN 1: FULL MESH (≤ 5 VPCs)
  VPC-A ↔ VPC-B ↔ VPC-C
  VPC-A ↔ VPC-C
  Connections: n(n-1)/2 → 5 VPCs = 10 peering connections
  Pros: no transit hop, low latency
  Cons: doesn't scale (100 VPCs = 4,950 connections)

PATTERN 2: HUB-AND-SPOKE via Peering (≤ 20 VPCs)
  Spoke-A → Hub → Spoke-B (requires route propagation)
  ⚠ NOT transitive: Spoke-A CANNOT reach Spoke-B directly via Hub
  Must use TGW for spoke-to-spoke traffic

PATTERN 3: HUB-AND-SPOKE via Transit Gateway (Enterprise)
  Spoke-A → TGW → Spoke-B (transitive, fully routable)
  Spoke-A → TGW → DX/VPN → On-prem
  Scales to 5,000 VPC attachments
  Cost: $0.05/GB data processed

PATTERN 4: CROSS-ACCOUNT PEERING
  Prod Account VPC ↔ Shared Services Account VPC
  Requires: RAM share or cross-account peering invite/accept
  Security: SCPs cannot block peering traffic (use SGs + NACLs)

AZURE — VNet Peering vs Virtual WAN:
  ≤ 10 VNets:  Manual VNet peering (hub ↔ each spoke)
  > 10 VNets:  Azure Virtual WAN (hub, fully managed, transitive)
  Global peering: costs differ (intra-region < cross-region)
```

---

## Security Zone Segmentation Design

```
ZONE MODEL (least privilege network access):

  Zone 1: DMZ (internet-facing)
    ├── Public subnets
    ├── ALB, NAT GW, Bastion/Session Manager
    └── No direct app access

  Zone 2: Application (private)
    ├── ECS/EKS workloads
    ├── Can reach: Zone 3 (DB), VPC Endpoints, Shared SVC
    └── Cannot reach: internet directly (via NAT only)

  Zone 3: Data (isolated)
    ├── RDS, ElastiCache, OpenSearch
    ├── Can reach: nothing outbound
    └── Only reachable from: Zone 2 (app SG → db SG)

  Zone 4: Shared Services
    ├── DNS resolvers, AD, monitoring, ECR endpoints
    ├── Reachable from: all other zones (pull model)
    └── Cannot initiate connections to application zones

  Zone 5: Management (out-of-band)
    ├── Session Manager endpoints, Patch Manager
    ├── Reachable from: management tools only
    └── No inbound from internet
```

---

## Step-by-Step Execution

### Part 1 — AWS Cross-Account VPC Peering

#### Step 1: Create peering connection

```bash
# From REQUESTER account (Prod account)
PEERING_ID=$(aws ec2 create-vpc-peering-connection \
  --vpc-id $PROD_VPC_ID \
  --peer-vpc-id $SHARED_SVC_VPC_ID \
  --peer-owner-id $SHARED_SVC_ACCOUNT_ID \
  --peer-region us-east-1 \
  --query 'VpcPeeringConnection.VpcPeeringConnectionId' \
  --output text)
echo "Peering request: $PEERING_ID"

# Tag the peering connection
aws ec2 create-tags \
  --resources $PEERING_ID \
  --tags Key=Name,Value=prod-to-shared-services \
         Key=Environment,Value=production

# From ACCEPTER account (Shared Services) — must be accepted within 7 days
aws ec2 accept-vpc-peering-connection \
  --vpc-peering-connection-id $PEERING_ID \
  --profile shared-services-admin
echo "Peering accepted"
```

#### Step 2: Update route tables in both VPCs

```bash
# In PROD account — add route to Shared Services VPC
aws ec2 create-route \
  --route-table-id $PROD_PRIVATE_RT_ID \
  --destination-cidr-block $SHARED_SVC_CIDR \
  --vpc-peering-connection-id $PEERING_ID

# In SHARED SERVICES account — add route back to Prod VPC
aws ec2 create-route \
  --route-table-id $SHARED_SVC_PRIVATE_RT_ID \
  --destination-cidr-block $PROD_VPC_CIDR \
  --vpc-peering-connection-id $PEERING_ID \
  --profile shared-services-admin

echo "Routes configured. Verifying..."
aws ec2 describe-route-tables \
  --route-table-ids $PROD_PRIVATE_RT_ID \
  --query 'RouteTables[0].Routes[*].{Dest:DestinationCidrBlock,Target:VpcPeeringConnectionId,State:State}' \
  --output table
```

---

### Part 2 — Azure VNet Peering Hub-and-Spoke

#### Step 3: Create hub-spoke peering with Terraform

```hcl
# terraform/azure/peering/main.tf

locals {
  spokes = {
    prod = { id = var.spoke_prod_vnet_id; name = "spoke-prod" }
    dev  = { id = var.spoke_dev_vnet_id;  name = "spoke-dev" }
    data = { id = var.spoke_data_vnet_id; name = "spoke-data" }
  }
}

# Hub → Spoke peering (allow gateway transit = true)
resource "azurerm_virtual_network_peering" "hub_to_spoke" {
  for_each = local.spokes

  name                         = "peer-hub-to-${each.key}"
  resource_group_name          = var.hub_rg_name
  virtual_network_name         = var.hub_vnet_name
  remote_virtual_network_id    = each.value.id
  allow_virtual_network_access = true
  allow_forwarded_traffic      = true
  allow_gateway_transit        = true    # Hub GW shared with spokes
  use_remote_gateways          = false
}

# Spoke → Hub peering (use remote gateways = true)
resource "azurerm_virtual_network_peering" "spoke_to_hub" {
  for_each = local.spokes

  name                         = "peer-${each.key}-to-hub"
  resource_group_name          = var.spoke_rg_name
  virtual_network_name         = each.value.name
  remote_virtual_network_id    = var.hub_vnet_id
  allow_virtual_network_access = true
  allow_forwarded_traffic      = true
  allow_gateway_transit        = false
  use_remote_gateways          = true    # Use hub's GW for on-prem access
}
```

```bash
cd terraform/azure/peering/
terraform apply

# Verify peering state (must be Connected on BOTH sides)
az network vnet peering list \
  --vnet-name vnet-hub \
  --resource-group rg-hub-network \
  --query '[*].{Name:name,State:peeringState,Traffic:allowVirtualNetworkAccess}' \
  --output table

# Expected:
# peer-hub-to-prod   Connected  true
# peer-hub-to-dev    Connected  true
# peer-hub-to-data   Connected  true
```

---

### Part 3 — Security Group Segmentation

#### Step 4: Implement zone-based Security Group rules

```bash
# Create Security Groups per zone (layered references — no IP-based rules)

# Zone 2: Application SG
APP_SG=$(aws ec2 create-security-group \
  --group-name sg-application \
  --description "Application tier — receives from ALB only, sends to DB" \
  --vpc-id $VPC_ID \
  --query 'GroupId' --output text)

# Zone 3: Database SG
DB_SG=$(aws ec2 create-security-group \
  --group-name sg-database \
  --description "Database tier — receives from App SG only" \
  --vpc-id $VPC_ID \
  --query 'GroupId' --output text)

# ALB SG → App SG: allow port 8080
aws ec2 authorize-security-group-ingress \
  --group-id $APP_SG \
  --protocol tcp --port 8080 \
  --source-group $ALB_SG
echo "App SG: allow 8080 from ALB SG only"

# App SG → DB SG: allow PostgreSQL
aws ec2 authorize-security-group-ingress \
  --group-id $DB_SG \
  --protocol tcp --port 5432 \
  --source-group $APP_SG
echo "DB SG: allow 5432 from App SG only"

# Verify: nothing else can reach the DB
aws ec2 describe-security-groups \
  --group-ids $DB_SG \
  --query 'SecurityGroups[0].IpPermissions' \
  --output table
```

#### Step 5: Test segmentation enforcement

```bash
echo "=== SEGMENTATION VALIDATION ==="

# Test 1: ALB → App should work
curl -s https://api.company.com/health | grep "ok" && echo "ALB→APP: PASS"

# Test 2: Direct internet → App should fail (no public IP on app)
PRIVATE_APP_IP="10.1.10.5"
timeout 5 nc -zv $PRIVATE_APP_IP 8080 2>&1 | grep -E "success|refused|timeout"
echo "Expected: Connection refused/timeout (no inbound from internet)"

# Test 3: App → DB works (correct zone)
aws ssm start-session --target $APP_INSTANCE \
  --document-name AWS-RunShellScript \
  --parameters commands='["nc -zv '$DB_ENDPOINT' 5432 && echo APP_TO_DB_PASS"]'

# Test 4: Admin instance → DB should fail (wrong SG)
aws ssm start-session --target $ADMIN_INSTANCE \
  --document-name AWS-RunShellScript \
  --parameters commands='["timeout 3 nc -zv '$DB_ENDPOINT' 5432 || echo ADMIN_TO_DB_BLOCKED_PASS"]'
```

---

## VPC Peering Limits Reference

| Limit | AWS | Azure |
|-------|-----|-------|
| Max peering per VPC | 125 | 500 |
| Transitive peering | ❌ | ❌ |
| Cross-region peering | ✅ | ✅ (Global VNet Peering) |
| Cross-account | ✅ | ✅ (cross-subscription) |
| Max transit hops | 1 | 1 |
| Alternative for scale | Transit Gateway | Virtual WAN |

## License

MIT License
