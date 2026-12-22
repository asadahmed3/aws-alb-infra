# AWS Application Load Balancer with Private EC2

![Amazon EC2](https://img.shields.io/badge/Amazon%20EC2-E87928?style=flat-square)
![Application Load Balancer](https://img.shields.io/badge/Application%20Load%20Balancer-7551A8?style=flat-square)
![NGINX](https://img.shields.io/badge/NGINX-009639?style=flat-square&logo=nginx&logoColor=white)
![Route 53](https://img.shields.io/badge/Route%2053-7551A8?style=flat-square)
![AWS Certificate Manager](https://img.shields.io/badge/AWS%20Certificate%20Manager-B74646?style=flat-square)
![EC2 Auto Scaling](https://img.shields.io/badge/EC2%20Auto%20Scaling-E87928?style=flat-square)

I deployed a public HTTPS endpoint backed by two private NGINX instances across two Availability Zones in **AWS Canada (Central)**. The Application Load Balancer (ALB) is the public entry point. EC2 Auto Scaling maintains a minimum of two instances, and I use AWS Systems Manager Session Manager for administration.

> [!NOTE]
> **Result:** Both targets became healthy, and I loaded the site in my browser at [www.as2-a.ca](https://www.as2-a.ca/).

[Architecture](#architecture) · [Verification](#verification) · [Implementation](#implementation) · [Troubleshooting](#troubleshooting)

## Architecture

![AWS architecture showing the public HTTP and HTTPS listeners, two private EC2 targets, and the regional NAT gateway's separate route to the Internet Gateway](as2-architecture.png)

## Verification

https://github.com/user-attachments/assets/f3ab6cc2-0c8f-4130-9bb4-39beae09476d



| Check | What I observed |
| --- | --- |
| Private access | Session Manager connected after I fixed regional NAT egress. |
| NGINX and target health | Local HTTP worked after recovery, and both targets showed **Healthy**. |
| ALB listener | I opened the ALB’s AWS DNS name over HTTP. Distinct page content makes repeated requests a way to identify which backend responded. |
| DNS and HTTPS | The custom hostname resolved and the HTTPS page loaded in my browser. |

The Auto Scaling group is configured with a two-instance minimum. The checks above cover connectivity and serving traffic. A load-driven scale-out or failover test is outside the evidence captured here.

## Implementation

### Subnet layout

| Availability Zone | Public subnet | Private subnet |
| --- | --- | --- |
| `ca-central-1a` (`cac1-az1`) | `as2-public-a` · `10.0.0.0/24` | `as2-private-a` · `10.0.1.0/24` |
| `ca-central-1b` (`cac1-az2`) | `as2-public-b` · `10.0.2.0/24` | `as2-private-b` · `10.0.3.0/24` |

### What I built

| Capability | Implementation |
| --- | --- |
| **Load balancing and health checks** | The internet-facing `as2-alb` spans both public subnets. I started with an HTTP listener on port 80 and registered both EC2 instances in an instance target group. The ALB forwards HTTP to port 80 and uses `GET /` for the health check. |
| **Private application tier** | Two Amazon Linux 2023 EC2 instances run NGINX in private subnets within `as2-vpc` (`10.0.0.0/16`). The instances have no public IPv4 addresses. `alb-sg` allows inbound HTTP on TCP 80 from anywhere. `ec2-sg` allows inbound HTTP on TCP 80 only from `alb-sg`, so internet users reach the web servers through the ALB. |
| **User data** | The launch template installs and starts NGINX and generates a page containing the instance hostname so I can distinguish the two backends. |
| **Administration** | Each private instance uses the `As` instance profile with `AmazonSSMManagedInstanceCore`. Session Manager uses outbound HTTPS and requires no inbound SSH rule. |

### Bonus features

- **Route 53:** An **A Alias** points `www.as2-a.ca` to `as2-alb`.
- **HTTPS with ACM:** The ALB listens on TCP 443 and terminates TLS with an ACM certificate for `www.as2-a.ca`. It forwards requests to the same HTTP target group on port 80.
- **Auto Scaling:** The group spans both private subnets, maintains a **minimum of two instances**, and registers its instances with the existing ALB target group.

### How private instances reach AWS services

> [!IMPORTANT]
> The private subnet’s route to the regional NAT gateway is only the first hop. **The regional NAT gateway’s own route table also needs a default route to the VPC Internet Gateway.**

| Route table | IPv4 default route | What it serves |
| --- | --- | --- |
| `as2-public-route` | `0.0.0.0/0 → as2-igw` | The two public ALB subnets |
| `as2-private-route` | `0.0.0.0/0 → as2-nat` | Outbound traffic from the two private EC2 subnets |
| Regional NAT gateway’s own route table | `0.0.0.0/0 → as2-igw` | The NAT gateway’s path from the VPC to public service endpoints |

`as2-nat` is a **regional** NAT gateway, which is associated with its own route table at the VPC edge. Its egress path supports Session Manager registration and NGINX package downloads during bootstrap. Browser traffic reaches the ALB, and the ALB reaches the instances over their private IPs.

[AWS Regional NAT gateways](https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateways-regional.html) · [How Elastic Load Balancing works](https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/how-elastic-load-balancing-works.html)

## Troubleshooting

### The subnet associations sent EC2 traffic down the wrong path

AWS rejected an earlier subnet configuration with an overlap error, so I rebuilt the VPC with four distinct `/24` subnets in a `/16`. I later found that I had launched the instances without public IPs but selected the public subnets.

I confirmed the issue by comparing each instance’s subnet ID with the route table associations. I relaunched them in `as2-private-a` and `as2-private-b`, where the default route points to `as2-nat`.

### Session Manager timed out even with the correct IAM role

The SSM Agent log showed `dial tcp …:443: i/o timeout`. The instance profile already had the right policy, the EC2 security group allowed outbound 443, and the private subnet had an active route to the NAT.

I opened the unnamed route table associated with the **regional NAT gateway** and found only `10.0.0.0/16 → local`. I added `0.0.0.0/0 → as2-igw` there. Session Manager worked after the routing fix.

<details>
<summary>View the Session Manager timeout and NAT route-table screenshots</summary>

![Session Manager showing an outbound TCP 443 timeout](screenshots/ssm-connectivity-issue.png)

![VPC route tables showing the regional NAT gateway association](screenshots/routes.png)

</details>

[AWS Session Manager network prerequisites](https://docs.aws.amazon.com/systems-manager/latest/userguide/setup-create-vpc.html)

### User data ran, but NGINX never installed

The ALB returned **502 Bad Gateway** and both targets were unhealthy. A local request to `http://127.0.0.1/` returned **Connection refused**. The cloud-init log showed the earliest failure was the package download:

```text
Curl error (28): Timeout was reached
Ignoring repositories: amazonlinux, kernel-livepatch
No match for argument: nginx
Failed to run module scripts-user
```

I also saw DNF wait on a process ID when I attempted a manual install while cloud-init was still running its own DNF command. With `set -e`, the failed install stopped user data before it could write the page or start NGINX.

Once egress was restored, I installed and started NGINX manually on the original instances and gave A and B distinct greetings. Both targets became healthy. For the Auto Scaling group, I put the setup into its launch template so new instances receive the same boot configuration.

[EC2 user data and cloud-init logs](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/user-data.html)

### The Route 53 record worked in its hosted zone before public DNS worked

I first created the alias in `as2.ca`, then checked my domain registration and found that the lab domain was actually `as2-a.ca`. I recreated the alias as `www.as2-a.ca` in the correct public hosted zone.

Public lookups still returned `SERVFAIL` while a direct query to a Route 53 authoritative nameserver returned two A records. I updated the registered domain’s nameservers to match the hosted zone. The URL worked after the delegation update. I then used ACM DNS validation and added the HTTPS listener.

[Route 53 nameserver troubleshooting](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/troubleshooting-new-dns-settings-not-in-effect.html) · [ACM DNS validation](https://docs.aws.amazon.com/acm/latest/userguide/dns-validation.html)
