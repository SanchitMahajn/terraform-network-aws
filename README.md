# terraform-network-aws

A single Terraform file that stands up a small, complete AWS network from nothing and puts a running Apache web server on it, reachable at a static public IP.

![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=flat-square&logo=ubuntu&logoColor=white)

> Built while following a guided Terraform course; written out by hand to learn how the pieces of an AWS network fit together.

<p align="center">
  <a href="docs/demo.mp4"><img src="docs/demo.gif" alt="Demo: main.tf builds a VPC, subnet, gateway, routes, security group and EC2, then serves a web page at the Elastic IP" width="800"></a>
  <br><sub>▶ Click for the full video with sound</sub>
</p>

## What gets built

```mermaid
flowchart TB
    U((🌐 Internet)) <--> IGW[Internet Gateway]

    subgraph VPC["VPC · 10.0.0.0/16 · us-east-1"]
        IGW <--> RT["Route table<br/>0.0.0.0/0 → IGW<br/>::/0 → IGW"]
        subgraph SUB["Subnet · 10.0.1.0/24 · us-east-1a"]
            ENI["Network interface<br/>private IP 10.0.1.50"]
            EC2["EC2 · t2.micro · Ubuntu<br/>user_data installs Apache"]
            ENI --- EC2
        end
        RT --- SUB
        SG{{"Security group<br/>in: 22 · 80 · 443"}} -.guards.- ENI
    end

    EIP["Elastic IP"] --- ENI
```

## Build order

Terraform works out the dependency graph itself; this is the order resources actually come up in:

```mermaid
flowchart LR
    A[VPC] --> B[Internet Gateway] --> C[Route table]
    A --> D[Subnet]
    C & D --> E[Route table association]
    A --> F[Security group]
    D & F --> G[Network interface<br/>10.0.1.50]
    B & G --> H[Elastic IP]
    G --> I[EC2 + Apache]
```

| Resource | Purpose |
|---|---|
| `aws_vpc.prod-vpc` | Isolated `10.0.0.0/16` network |
| `aws_internet_gateway.gw` | Lets the VPC talk to the internet |
| `aws_route_table.prod-route-table` | Default IPv4 and IPv6 routes out through the gateway |
| `aws_subnet.subnet_1` | `10.0.1.0/24` in `us-east-1a` |
| `aws_security_group.allow_web` | Inbound SSH (22), HTTP (80), HTTPS (443); all outbound |
| `aws_network_interface.web-server-nic` | Fixed private IP `10.0.1.50` |
| `aws_eip.one` | Static public IP bound to that interface |
| `aws_instance.web-server-instance` | Ubuntu `t2.micro`; `user_data` installs and starts Apache and writes a "your very first web server" page |

## Run it

The provider reads credentials from your `default` AWS CLI profile, so set that up once (region `us-east-1`):

```bash
aws configure
```

```bash
terraform init
terraform plan
terraform apply
```

Open the Elastic IP shown in the AWS console in a browser to see the page. Tear everything down when you're done so it doesn't bill you:

```bash
terraform destroy
```

## If I wrote it again

- Lock SSH to my own IP instead of `0.0.0.0/0`.
- Pull the AMI from a `data "aws_ami"` lookup rather than hard-coding it.
- Add `output "public_ip"` so the address prints after `apply`.
