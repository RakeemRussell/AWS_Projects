# AWS Networking and IAM Projects

Hands-on AWS labs that build the same network three ways: in the console, with an AWS CLI Bash script, and in Terraform. Plus S3 static hosting and IAM access control.

**What this shows:** I understand how VPC traffic flows (route tables, internet gateways, security groups, NACLs) well enough to build it by hand, script it, codify it, and prove it works with connectivity tests.

## Projects

| Folder | What I built | Tools |
|---|---|---|
| `AWS-IAM-S3-Project/01-s3-website-hosting` | Static website hosted on S3 with a bucket policy | Console |
| `AWS-IAM-S3-Project/02-security-with-iam` | Production and development EC2 instances, with a tag-based IAM policy, user group and user that can reach only the development instance | Console |
| `AWS-Network-Project/01-virtual-private-cloud` | VPC, subnet and internet gateway | Console, AWS CLI |
| `AWS-Network-Project/02-vpc-traffic-flow-and-security` | Route table, security group and NACL, plus resources in a second region tracked with AWS Global View | Console, AWS CLI |
| `AWS-Network-Project/03-createing-a-private-subnet` | Rebuilt the public network one CLI command at a time, then added a private subnet, route table and NACL | AWS CLI, Console |
| `AWS-Network-Project/04-launching-vpc-resources` | Bash script that creates the VPC, subnets, internet gateway, route tables, security group and NACLs with the AWS CLI; then public and private EC2 instances | Bash, AWS CLI |
| `AWS-Network-Project/05-testing-vpc-connectivity` | The segmented network in Terraform, with connectivity tests between the public and private instances and out to the internet | Terraform |
| `AWS-Network-Project/06-vpc-peering` | In progress | Terraform |

## Featured: testing VPC connectivity (05)

| Resource | CIDR | Zone |
|---|---|---|
| VPC | 10.90.0.0/16 | us-east-1 |
| Public subnet | 10.90.1.0/24 | us-east-1a |
| Private subnet | 10.90.11.0/24 | us-east-1a |

- Public security group: HTTP, HTTPS and SSH in; all traffic out.
- Private security group: SSH and ICMP only from the public security group.
- Private NACL: allows traffic only from inside the VPC CIDR.
- Private route table: no route to the internet gateway.

### Deploy

```bash
cd AWS-Network-Project/05-testing-vpc-connectivity/terraform
terraform init
terraform plan
terraform apply
```

### Validate (from the public instance)

```bash
ping <private-instance-private-ip>
curl -I https://aws.amazon.com
```

Screenshots of each resource and each test are in `screenshots/`. Remove everything with `terraform destroy`.

## Security notes

- SSH on the public instance is open to 0.0.0.0/0 for the lab. In real use I would limit it to my IP or use SSM Session Manager.
- `.gitignore` excludes state files, `.tfvars` and key files.

## What I learned

- S3: a bucket policy has to be exactly right, and the error does not say what to fix.
- IAM: a typo in a tag silently breaks a tag-based policy, so check that tags and policy match exactly.
