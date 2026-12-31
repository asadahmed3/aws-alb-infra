# AWS Application Load Balancer with Private EC2

![Amazon EC2](https://img.shields.io/badge/Amazon%20EC2-E87928?style=flat-square)
![Application Load Balancer](https://img.shields.io/badge/Application%20Load%20Balancer-7551A8?style=flat-square)
![NGINX](https://img.shields.io/badge/NGINX-009639?style=flat-square&logo=nginx&logoColor=white)
![Route 53](https://img.shields.io/badge/Route%2053-7551A8?style=flat-square)
![AWS Certificate Manager](https://img.shields.io/badge/AWS%20Certificate%20Manager-B74646?style=flat-square)
![EC2 Auto Scaling](https://img.shields.io/badge/EC2%20Auto%20Scaling-E87928?style=flat-square)

I deployed a public HTTPS endpoint backed by two private NGINX instances across two Availability Zones in **AWS Canada (Central)**.

- An Application Load Balancer handles web traffic.
- Auto Scaling launches instances from a launch template.
- I administer the private servers through AWS Systems Manager Session Manager.

> [!NOTE]
> **Verified result** - Both targets became **Healthy**, I connected through Session Manager, and [www.as2-a.ca](https://www.as2-a.ca/) loaded over HTTPS.

## Table of Contents

1. [Architecture](#architecture)
2. [Verification](#verification)
3. [Implementation](#implementation)
4. [Troubleshooting](#troubleshooting)

## Architecture

![Public ALB forwarding web traffic to two private EC2 instances, with outbound access through a regional NAT gateway](as2-architecture.png)

## Verification

https://github.com/user-attachments/assets/f3ab6cc2-0c8f-4130-9bb4-39beae09476d

| Check | What I observed |
| --- | --- |
| **Private administration** | Session Manager connected after I restored outbound access through the regional NAT gateway. |
| **Target health** | NGINX responded locally after recovery, and both targets showed **Healthy**. |
| **Web access** | The ALB DNS name worked over HTTP, and the custom domain worked over HTTPS. I gave the original backends distinct greetings so I could identify the responding instance. |
| **Automated provisioning** | After I created the Auto Scaling group, it launched EC2 instances using my launch template. |

I verified instance launches through Auto Scaling. Load-driven scale-out, failover, and end-to-end NGINX bootstrap on a fresh instance remain unverified.

## Implementation

- **Load balancing and TLS** — `as2-alb` spans two public subnets. A Route 53 **A Alias** points `www.as2-a.ca` to the ALB. ACM provides the certificate for HTTPS on port 443. The ALB forwards HTTP on port 80 to the instance target group and checks `GET /`.
- **Private application tier** — Two Amazon Linux 2023 instances run NGINX without public IPv4 addresses. `ec2-sg` accepts HTTP on port 80 only from `alb-sg`.
- **Auto Scaling** — The group spans both private subnets, maintains a minimum of two instances, and registers its instances with the target group. Launch template user data installs NGINX and writes a page containing the instance hostname.
- **Administration** — The `As` instance profile includes `AmazonSSMManagedInstanceCore`. Session Manager uses outbound HTTPS and requires no inbound SSH rule.

### Subnet layout

| Availability Zone | Public subnet | Private subnet |
| --- | --- | --- |
| `ca-central-1a` (`cac1-az1`) | `as2-public-a` | `as2-private-a` |
| `ca-central-1b` (`cac1-az2`) | `as2-public-b` | `as2-private-b` |

### Default routes

> [!IMPORTANT]
> Private EC2 egress depends on two routes. The private subnet route table sends traffic to `as2-nat`. The regional NAT gateway’s own route table then sends it to `as2-igw`.

| Route table | IPv4 default route |
| --- | --- |
| `as2-public-route` | `0.0.0.0/0 → as2-igw` |
| `as2-private-route` | `0.0.0.0/0 → as2-nat` |
| Regional NAT gateway’s own route table | `0.0.0.0/0 → as2-igw` |

[AWS Regional NAT gateways](https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateways-regional.html) · [How Elastic Load Balancing works](https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/how-elastic-load-balancing-works.html)

## Troubleshooting

### A missing NAT route blocked Session Manager and NGINX setup

**Symptoms**

- Session Manager timed out on TCP 443. The ALB returned `502 Bad Gateway`, both targets were unhealthy, and a local HTTP request returned `Connection refused`. The cloud-init log showed where the install stopped:

```text
Curl error (28): Timeout was reached
Ignoring repositories: amazonlinux, kernel-livepatch
No match for argument: nginx
Failed to run module scripts-user
```

**Diagnosis**

- The instance profile had the required permissions, the EC2 security group allowed outbound TCP 443, and the private subnet had an active route to `as2-nat`.
- I followed the traffic one hop farther and found that the **regional NAT gateway’s own route table had only a local route**.

**Fix**

- I added `0.0.0.0/0 → as2-igw` to the NAT gateway’s route table. Session Manager connected after the fix. Since the first-boot script had already stopped at the failed package install, I installed and started NGINX manually on the original instances.
- Both targets then became healthy.

**Diagnostic commands**

```bash
# Check NGINX service status
sudo systemctl status nginx

# Verify the local HTTP response
curl -I http://127.0.0.1/

# Inspect cloud-init output for installation errors
sudo tail -n 100 /var/log/cloud-init-output.log
```

![Session Manager showing the outbound connection timeout](screenshots/ssm-connectivity-issue.png)

*The SSM Agent timed out while reaching the regional Systems Manager endpoint.*

![VPC route tables showing the regional NAT gateway association](screenshots/routes.png)

*The edge association identifies the route table that belongs to the regional NAT gateway.*

[AWS Session Manager network prerequisites](https://docs.aws.amazon.com/systems-manager/latest/userguide/setup-create-vpc.html) · [EC2 user data and cloud-init logs](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/user-data.html)

### Subnet placement

After AWS rejected an overlapping subnet configuration:

- I rebuilt the VPC with four distinct subnets.
- Later found that I had launched the instances without public IPs but selected the public subnets.
- Compared the instance subnet IDs with the route table associations and relaunched the instances in the intended private subnets.

### Route 53 delegation

I corrected the alias from `as2.ca` to my registered domain, `as2-a.ca`.

- Public lookups still returned `SERVFAIL`, but querying a Route 53 authoritative nameserver directly returned two A records.
- Updated the registered domain’s nameservers to match the correct hosted zone, verified the custom URL, and then added HTTPS using ACM DNS validation.

[Route 53 nameserver troubleshooting](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/troubleshooting-new-dns-settings-not-in-effect.html) · [ACM DNS validation](https://docs.aws.amazon.com/acm/latest/userguide/dns-validation.html)
