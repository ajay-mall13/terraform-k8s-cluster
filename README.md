# AWS EKS Cluster with Terraform

This repository contains Terraform configuration files to deploy a production-ready Amazon EKS (Elastic Kubernetes Service) cluster with a custom VPC on AWS.

## 📋 Overview

This Terraform project provisions:
- **VPC** with public, private, and intra subnets across 2 availability zones
- **EKS Cluster** (version 1.29) with public endpoint access
- **Managed Node Group** using SPOT instances for cost optimization
- **Essential EKS Add-ons**: VPC-CNI, Kube-proxy, and CoreDNS

## 🏗️ Architecture

```
├── VPC (10.0.0.0/16)
│   ├── Public Subnets (10.0.101.0/24, 10.0.102.0/24)
│   ├── Private Subnets (10.0.1.0/24, 10.0.2.0/24)
│   └── Intra Subnets (10.0.5.0/24, 10.0.6.0/24)
│
└── EKS Cluster
    ├── Control Plane (Kubernetes 1.29)
    └── Managed Node Group
        ├── Instance Type: t2.medium
        ├── Capacity Type: SPOT
        ├── Min Size: 2 nodes
        ├── Max Size: 3 nodes
        └── Desired Size: 2 nodes
```

## 📁 Project Structure

```
.
├── terraform.tf      # Terraform and provider version requirements
├── provider.tf       # AWS provider configuration
├── local.tf          # Local variables and configuration
├── vpc.tf            # VPC module configuration
├── eks.tf            # EKS cluster and node group configuration
└── README.md         # This file
```

## 📝 File Descriptions

### `terraform.tf`
Defines the required Terraform version and AWS provider version (5.11.0).

### `provider.tf`
Configures the AWS provider with the region specified in local variables.

### `local.tf`
Contains all local variables:
- Region: `us-east-2`
- Cluster name: `eks-cluster`
- VPC CIDR and subnet ranges
- Availability zones
- Environment: `dev`

### `vpc.tf`
Uses the official [terraform-aws-modules/vpc/aws](https://registry.terraform.io/modules/terraform-aws-modules/vpc/aws) module to create:
- VPC with custom CIDR block
- Public, private, and intra subnets
- NAT Gateway for private subnet internet access
- VPN Gateway (optional)

### `eks.tf`
Uses the official [terraform-aws-modules/eks/aws](https://registry.terraform.io/modules/terraform-aws-modules/eks/aws) module to create:
- EKS cluster with public endpoint access
- Managed node group with SPOT instances
- Essential cluster add-ons (VPC-CNI, Kube-proxy, CoreDNS)

## 🚀 Prerequisites

Before you begin, ensure you have:

1. **Terraform** installed (version compatible with AWS provider 5.11.0)
   ```bash
   terraform --version
   ```

2. **AWS CLI** configured with appropriate credentials
   ```bash
   aws configure
   ```

3. **IAM Permissions** to create:
   - VPC and networking resources
   - EKS clusters
   - EC2 instances
   - IAM roles and policies

4. **Sufficient AWS Quotas** for:
   - VPCs
   - Elastic IPs
   - NAT Gateways
   - EC2 instances (t2.medium)

## 📦 Installation & Deployment

### Step 1: Clone or Navigate to the Project Directory
```bash
cd d:\teraform\eks
```

### Step 2: Initialize Terraform
```bash
terraform init
```
This will download the required provider plugins and modules.

### Step 3: Review the Execution Plan
```bash
terraform plan
```
Review the resources that will be created.

### Step 4: Apply the Configuration
```bash
terraform apply
```
Type `yes` when prompted to confirm the deployment.

> ⏱️ **Note**: The deployment typically takes 10-15 minutes to complete.

## 🔧 Configuration

### Customize Variables

Edit `local.tf` to customize your deployment:

```hcl
locals {
  region          = "us-east-2"           # Change AWS region
  name            = "eks-cluster"         # Change cluster name
  vpc_cidr        = "10.0.0.0/16"        # Change VPC CIDR
  azs             = ["us-east-2a", "us-east-2b"]  # Change AZs
  env             = "dev"                 # Change environment
  private_subnets = ["10.0.1.0/24", "10.0.2.0/24"]
  public_subnets  = ["10.0.101.0/24", "10.0.102.0/24"]
  intra_subnets   = ["10.0.5.0/24", "10.0.6.0/24"]
}
```

### Adjust Node Group Settings

Edit `eks.tf` to modify the node group:

```hcl
eks_managed_node_groups = {
  ajay_eks_cluster = {
    ami_type       = "AL2023_x86_64_STANDARD"
    instance_types = ["t2.medium"]        # Change instance type
    min_size       = 2                    # Change minimum nodes
    max_size       = 3                    # Change maximum nodes
    desired_size   = 2                    # Change desired nodes
    capacity_type  = "SPOT"               # Change to "ON_DEMAND" for stability
  }
}
```

## 🔐 Accessing the EKS Cluster

After successful deployment, configure `kubectl` to access your cluster:

```bash
aws eks update-kubeconfig --region us-east-2 --name eks-cluster
```

Verify the connection:
```bash
kubectl get nodes
kubectl get pods -A
```

## 💰 Cost Optimization

This configuration uses **SPOT instances** to reduce costs:
- SPOT instances can be up to 90% cheaper than On-Demand
- Suitable for development and non-critical workloads
- For production, consider changing `capacity_type` to `"ON_DEMAND"`

### Estimated Monthly Costs (us-east-2):
- **EKS Control Plane**: ~$73/month
- **NAT Gateway**: ~$32/month
- **EC2 SPOT Instances** (2x t2.medium): ~$12-24/month
- **Total**: ~$117-129/month

> 💡 **Tip**: To reduce costs further, consider removing `enable_vpn_gateway = true` from `vpc.tf` if you don't need VPN access.

## 🧹 Cleanup

To destroy all resources and avoid ongoing charges:

```bash
terraform destroy
```

Type `yes` when prompted to confirm deletion.

> ⚠️ **Warning**: This will permanently delete all resources including the EKS cluster and VPC.

## 📊 Cluster Add-ons

The following add-ons are automatically installed:

| Add-on | Purpose |
|--------|---------|
| **VPC-CNI** | Provides native VPC networking for pods |
| **Kube-proxy** | Maintains network rules on nodes |
| **CoreDNS** | Provides DNS services for the cluster |

All add-ons are configured to use the most recent version.

## 🔍 Troubleshooting

### Issue: Terraform init fails
**Solution**: Ensure you have internet connectivity and proper AWS credentials configured.

### Issue: Insufficient capacity for SPOT instances
**Solution**: Change `capacity_type = "ON_DEMAND"` in `eks.tf` or try a different instance type.

### Issue: VPC quota exceeded
**Solution**: Delete unused VPCs or request a quota increase from AWS Support.

### Issue: kubectl cannot connect to cluster
**Solution**: Ensure your AWS credentials match the account that created the cluster and run:
```bash
aws eks update-kubeconfig --region us-east-2 --name eks-cluster
```

## 📚 Additional Resources

- [AWS EKS Documentation](https://docs.aws.amazon.com/eks/)
- [Terraform AWS EKS Module](https://registry.terraform.io/modules/terraform-aws-modules/eks/aws)
- [Terraform AWS VPC Module](https://registry.terraform.io/modules/terraform-aws-modules/vpc/aws)
- [Kubernetes Documentation](https://kubernetes.io/docs/)

## 📄 License

This project is open source and available for educational and commercial use.

## 👤 Author

**Ajay**

---

**Note**: This is a development configuration. For production deployments, consider:
- Using On-Demand instances instead of SPOT
- Implementing proper backup strategies
- Adding monitoring and logging (CloudWatch, Prometheus)
- Implementing security best practices (Pod Security Standards, Network Policies)
- Using private endpoint access for enhanced security
