# Week 2 Project Report — Cloud Computing Internship

| Field | Details |
| :--- | :--- |
| **Name** | Rahul Lengare |
| **Role** | Cloud Computing Intern |
| **Company** | WeIntern Pvt Ltd |
| **Report** | Week 2: Tasks 1 to 3 |
| **Date** | 30 Nov 2026 |
| **Cloud / Tools** | AWS (EC2, VPC, Security Groups, AMI, S3, CloudFront, ALB, Auto Scaling, RDS Multi-AZ, WAF, IAM), Ubuntu Linux, Nginx, SSH |

---

## Summary of Tasks

| # | Task | What I Did | Output |
| :-: | :--- | :--- | :--- |
| **1** | **AWS Cloud Setup (EC2 & Nginx)** | Launched Ubuntu EC2 instance in `ap-south-1`, configured SG ports `22` and `80`, installed and enabled Nginx via SSH, and created an AMI | Live Nginx page at `http://3.110.124.162` and AMI snapshot |
| **2** | **Static Website Hosting (S3)** | Created S3 bucket `rahul-week2-static-site`, uploaded 5 website files to root, enabled static hosting, and applied public read bucket policy | Live multi-page portfolio website over HTTP |
| **3** | **Cloud Architecture Design (3-Tier)** | Designed a Multi-AZ scalable AWS architecture across public and private subnets with security boundaries and cost trade-offs | Architecture diagram and technical design documentation |

---

## Task 1: AWS Cloud Setup (EC2 & Nginx)

**Name:** Rahul Lengare | **Region:** `ap-south-1` (Mumbai) | **Instance ID:** `i-0f5cf307888707a8a` | **Public IP:** `3.110.124.162`

### Aim
Launch and configure an Ubuntu Linux virtual machine on Amazon EC2 in the Mumbai region, set security group inbound rules for SSH and HTTP, connect via SSH using a key pair, install and start the Nginx web server, verify it in a browser through the public IP, and create an AMI snapshot of the configured server.

### Steps (How I Did It)
* **Launched EC2 instance:** Logged in to the AWS console in Asia Pacific (Mumbai) `ap-south-1`, opened EC2, and launched a Free Tier Ubuntu Server instance (ID `i-0f5cf307888707a8a`, private IP `172.31.2.124`) in the default VPC (`vpc-0785580ff5cbcb23b`) and public subnet (`subnet-0ed842e2a6f821c14`) with Auto-assign Public IP enabled.
* **Checked public subnet and Internet Gateway:** Opened the subnet route table (`rtb-0983b6db7aabd0997`) and confirmed that `0.0.0.0/0` routes to the Internet Gateway (`igw-0cf062045205924bd`).
* **Set security group rules:** Updated security group `sg-03585327fcbc1ffb8` to allow inbound SSH on TCP port `22` and inbound HTTP on TCP port `80` from anywhere (`0.0.0.0/0`).
* **Connected via SSH:** Used Git Bash on Windows with the downloaded `.pem` key and the default `ubuntu` user:
  ```bash
  ssh -i <key>.pem ubuntu@3.110.124.162
  ```
* **Installed and enabled Nginx:** Installed Nginx and enabled it on boot:
  ```bash
  sudo apt update && sudo apt install nginx -y
  sudo systemctl start nginx
  sudo systemctl enable nginx
  ```
* **Verified the web server:** Ran `curl localhost` over SSH, then opened `http://3.110.124.162` in Chrome and saw the `"Welcome to nginx!"` page.
* **Created AMI snapshot:** In the EC2 console, selected the instance and used **Actions > Image and templates > Create image** for backup and reuse.

### Output

| Parameter | Configured Value |
| :--- | :--- |
| **AWS Region and AZ** | `ap-south-1` (Mumbai), `ap-south-1b` |
| **Instance ID and OS** | `i-0f5cf307888707a8a` (Ubuntu Server) |
| **VPC and Subnet** | `vpc-0785580ff5cbcb23b` / `subnet-0ed842e2a6f821c14` (public) |
| **Route Table and IGW** | `rtb-0983b6db7aabd0997` (`0.0.0.0/0` to `igw-0cf062045205924bd`) |
| **Security Group** | `sg-03585327fcbc1ffb8`, inbound TCP `22` (SSH) and TCP `80` (HTTP) |
| **Public IPv4 / URL** | `3.110.124.162` / `http://3.110.124.162` |
| **Web Server Status** | Nginx active, running, and enabled via `systemd` |

### Problem Faced and How I Solved It
* **Issue:** After Nginx started (`curl localhost` worked), `http://3.110.124.162` timed out with `ERR_CONNECTION_TIMED_OUT` in the browser.
* **Cause:** The security group allowed only SSH (port `22`). HTTP (port `80`) was missing.
* **Fix:** Confirmed the route table already sent `0.0.0.0/0` to the Internet Gateway, then added an inbound HTTP rule (TCP `80`, source `0.0.0.0/0`). The Nginx page loaded right away.

### What I Learned
* How to launch an Ubuntu EC2 instance in a public subnet with a public IPv4 address and connect securely with an SSH key pair.
* How route tables (`0.0.0.0/0` to Internet Gateway) and security group inbound rules work together to allow web traffic.
* How to install and manage services with `apt` and `systemctl`, and how to create an AMI for backup.

### Conclusion
The Ubuntu EC2 instance is configured and serves the Nginx page publicly at `http://3.110.124.162`. An AMI snapshot was created in the Mumbai region. Task 1 is complete.

---

## Task 2: Static Website Hosting (Amazon S3)

**Name:** Rahul Lengare | **Bucket:** `rahul-week2-static-site` | **Region:** `ap-south-1`

### Aim
Host a multi-page personal portfolio website on Amazon S3 in the Mumbai region using static website hosting, set public read access with bucket settings and a JSON bucket policy, upload all HTML and CSS files to the bucket root, and verify live page navigation on the S3 website endpoint.

### Steps (How I Did It)
* **Created S3 bucket:** Opened S3 in Asia Pacific (Mumbai) and created the general-purpose bucket `rahul-week2-static-site`.
* **Uploaded website files to the bucket root:** Selected all 5 files (`index.html`, `about.html`, `projects.html`, `contact.html`, `style.css`) and uploaded them so `index.html` sits at the top level.
* **Turned off Block all public access:** **Permissions > Block public access**, set **Block all public access** to **Off**, and confirmed.
* **Enabled static website hosting:** **Properties > Static website hosting > Enable**, with `index.html` as the Index document.
* **Applied the public read bucket policy:** **Permissions > Bucket policy**, saved a JSON policy that allows public `s3:GetObject` on `arn:aws:s3:::rahul-week2-static-site/*`.
* **Verified the live site:** Opened the website endpoint in Chrome and checked that `index.html`, `style.css`, and the linked pages (`about`, `projects`, `contact`) load properly.

### Output
* **Live URL:** `http://rahul-week2-static-site.s3-website.ap-south-1.amazonaws.com`

**Bucket policy used (public read of the website files only):**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::rahul-week2-static-site/*"
    }
  ]
}
```

| Parameter | Configured Value |
| :--- | :--- |
| **S3 Bucket and Region** | `rahul-week2-static-site`, Asia Pacific (Mumbai) `ap-south-1` |
| **Uploaded Root Objects (5)** | `index.html` (1.8 KB), `about.html` (2.1 KB), `projects.html` (3.3 KB), `contact.html` (1.3 KB), `style.css` (2.1 KB) |
| **Block Public Access** | `Off` (public read enabled for static site delivery) |
| **Bucket Policy** | `PublicReadGetObject`, Allow `s3:GetObject` on `arn:aws:s3:::rahul-week2-static-site/*` |
| **Live Website Endpoint** | `http://rahul-week2-static-site.s3-website.ap-south-1.amazonaws.com` |
| **Verified Routes** | Home (`/index.html`) and About (`/about.html`) tested live in Chrome |

### Problem Faced and How I Solved It
* **Issue:** Saving the bucket policy failed with `"Policy has invalid resource"`.
* **Cause:** A placeholder or malformed ARN in the `Resource` field did not match the bucket ARN format S3 requires.
* **Fix:** Set `Resource` to `arn:aws:s3:::rahul-week2-static-site/*` with valid JSON, made sure **Block all public access** was **Off**, and checked the live endpoint over HTTP.

### Security Note
The site uses HTTP only and the bucket is public read. This is fine for a public portfolio with no secrets. For a real deployment I would keep the bucket private and serve it through CloudFront with Origin Access Control and HTTPS.

### What I Learned
* How to host a multi-page HTML and CSS website directly from an S3 bucket with static website hosting.
* How Block Public Access settings and bucket policies (`s3:GetObject`) decide who can read the files.
* Why static files go in the bucket root and are reached over HTTP through the region-specific website endpoint.

### Conclusion
The multi-page portfolio website is live at `http://rahul-week2-static-site.s3-website.ap-south-1.amazonaws.com`, and all pages and the stylesheet load from Amazon S3. Task 2 is complete.

---

## Task 3: Cloud Architecture Design (3-Tier)

**Name:** Rahul Lengare | **Pattern:** Multi-AZ 3-tier web architecture | **Region:** `ap-south-1` (Mumbai)

### Aim
Design a scalable, fault-tolerant, and secure 3-tier web application architecture on AWS across two Availability Zones. It separates the presentation, application, and data tiers across public and private subnets, documents the security boundaries, and covers monthly cost and design trade-offs.

### Output
* **Architecture diagram:** `Week2_Task3_AWS_3Tier_Architecture_Rahul_Lengare.pdf` — AWS 3-Tier Scalable and Fault-Tolerant Web Application across `ap-south-1a` and `ap-south-1b`.

### Component and Tier Breakdown

| Tier | AWS Services | Role and Traffic Flow |
| :--- | :--- | :--- |
| **Edge and Static Delivery** | CloudFront, S3 (OAC), WAF and Shield | WAF and Shield filter malicious traffic and DDoS at the edge. CloudFront caches static assets from a private S3 bucket and forwards dynamic requests to the ALB. |
| **Web / Presentation Tier** | VPC (`10.0.0.0/16`), Internet Gateway, public subnets (2 AZs), ALB, NAT Gateways | The Internet Gateway sends traffic to the ALB across public subnets `10.0.1.0/24` and `10.0.2.0/24`. NAT Gateways allow outbound updates from private subnets. |
| **Application Tier** | Private app subnets (`10.0.11.0/24`, `10.0.12.0/24`), EC2 Auto Scaling, IAM roles | Auto Scaling Group (`Min 2`, `Desired 2`, `Max 6`) runs Ubuntu/Nginx instances in two AZs and scales on CPU/request metrics, using least-privilege IAM roles. |
| **Data Tier** | Private DB subnets (`10.0.21.0/24`, `10.0.22.0/24`), RDS Multi-AZ | The primary RDS instance serves queries and replicates synchronously to a standby in the second AZ for automatic failover and backups. |

### Security Controls
* **Network isolation:** Only the ALB is in public subnets (HTTP `80` / HTTPS `443`). EC2 servers and RDS databases stay in private subnets with no public IP.
* **Security group chaining:** The App SG accepts port `80`/`8080` only from the ALB SG, and the DB SG accepts port `3306`/`5432` only from the App SG.
* **IAM and private storage:** EC2 instances use IAM roles for AWS access (S3, CloudWatch, Parameter Store) with no stored keys, and S3 stays private behind CloudFront Origin Access Control.

### Cost Estimate and Trade-Offs (AWS Pricing Calculator)

| Service | Baseline (`ap-south-1`) | Cost and Design Trade-Off |
| :--- | :--- | :--- |
| **EC2 Auto Scaling + EBS** | `2x t3.micro` / `t3.small` On-Demand + `20 GB gp3` EBS | Auto Scaling matches capacity to demand. `t3.micro` fits Free Tier in dev/test and scales out under load. |
| **Amazon RDS Multi-AZ** | `db.t3.micro` / `db.t3.small` Multi-AZ + `20 GB gp3` | Multi-AZ doubles compute cost for a synchronous standby. Single-AZ cuts dev cost but loses automated high availability. |
| **Application Load Balancer** | 1 ALB + baseline LCU usage across 2 AZs | Gives cross-AZ health checks, SSL termination, and Auto Scaling integration. |
| **NAT Gateways** | 2 NAT Gateways (1 per AZ) + data processing | One NAT per AZ avoids a cross-AZ single point of failure. Using 1 NAT saves about `$32/month` in a lab with minor cross-AZ risk. |
| **S3, CloudFront and WAF** | S3 standard storage + CloudFront transfer + Web ACL | CloudFront offloads static bandwidth from EC2, reducing compute load and improving global latency. |

### What I Learned
* How to structure a Multi-AZ VPC with public subnets for load balancers and NAT, and private subnets for compute and databases.
* How Auto Scaling Groups and RDS Multi-AZ remove single points of failure across Availability Zones.
* How to balance high availability, security (WAF, security group chaining, IAM roles), and monthly cost.

### Conclusion
The architecture combines CloudFront and S3 edge caching, ALB load distribution, EC2 Auto Scaling in private subnets, and RDS Multi-AZ replication with layered security. Task 3 and the Week 2 report are complete.
