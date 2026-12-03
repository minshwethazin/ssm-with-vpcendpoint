# AWS Session Manager with VPC Interface Endpoints

This Terraform lab uses AWS Systems Manager Session Manager to access an Ubuntu EC2 instance in a private subnet in Tokyo (`ap-northeast-1`). The instance uses AWS PrivateLink to reach Systems Manager without a public IP, NAT gateway, internet gateway, or inbound SSH rule.

## Architecture

```mermaid
flowchart TD
    Operator["Operator in AWS Console"] -->|Start session| SSM["AWS Systems Manager"]
    subgraph VPC["Tokyo VPC · 10.0.0.0/16"]
        subgraph Subnet["Private subnet · 10.0.253.0/24"]
            EC2["Ubuntu 22.04 EC2 · SSM Agent"]
            Endpoints["Interface endpoints · ssm, ssmmessages, ec2messages"]
            EC2 -->|Outbound TCP 443| Endpoints
        end
    end
    Endpoints -->|AWS PrivateLink| SSM
```

- **Network** — The subnet uses a route table with the VPC local route and no default internet route.
- **Private DNS** — The standard regional Systems Manager hostnames resolve to the interface endpoints' private IPs from inside the VPC.
- **Security groups** — The EC2 group has no inbound rules and allows outbound TCP 443 to the endpoint security group. The endpoint group accepts inbound TCP 443 from the VPC CIDR.
- **IAM** — The EC2 instance profile supplies a role with the `AmazonSSMManagedInstanceCore` policy. The identity starting the session needs its own Session Manager permissions.
- **EC2** — A `t3.micro` instance uses the latest matching Canonical Ubuntu Server 22.04 LTS amd64 AMI found by the Terraform data source.

## Terraform files

| File | Purpose |
|---|---|
| `versions.tf` | Terraform and AWS provider requirements |
| `providers.tf` | AWS provider configuration |
| `variables.tf` | Region, VPC CIDR, project name, and instance type |
| `data.tf` | Canonical Ubuntu AMI lookup |
| `main.tf` | VPC, subnet, route table, IAM, security groups, interface endpoints, and EC2 |

## Deploy

Use Terraform 1.12 or later and AWS credentials with permission to create the lab resources and pass the EC2 role. EC2, EBS, and interface endpoints can incur charges.

```bash
terraform init
terraform validate
terraform plan
terraform apply
```

The initial plan for this configuration showed `15 to add, 0 to change, 0 to destroy`. Review the plan before confirming the apply.

## Verify the private connection

1. In the Tokyo VPC console, check that `ssm`, `ssmmessages`, and `ec2messages` are **Available** and have **Private DNS** enabled.
2. In the Tokyo EC2 console, select **frontend-instance**. Confirm it has a private IPv4 address and no public IPv4 address.
3. Choose **Connect → Session Manager → Connect**. If the instance has just launched, allow time for SSM Agent registration before retrying.
4. Run the following commands inside the session.

```bash
hostname
snap list amazon-ssm-agent
getent ahostsv4 ssmmessages.ap-northeast-1.amazonaws.com
sudo grep 'Successfully opened websocket' /var/log/amazon/ssm/amazon-ssm-agent.log | tail -n 5
```

A hostname confirms access to the EC2 shell. Compare the private IP returned by DNS and the WebSocket destination in the agent log with the private IP of the `ssmmessages` endpoint's network interface. A match confirms the session used the private endpoint. To verify internet isolation, check that the subnet route table has no `0.0.0.0/0` route.

## Lab evidence
![alt text](<Pasted Graphic.png>)

## Clean up

Exit the Session Manager shell, then remove the resources from the same Terraform directory and workspace.

```bash
terraform destroy
```
