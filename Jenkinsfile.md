# Documentation: Rolling Deployment (Immutable Infra)

## Author Information

| **Author** | **Created on** | **Version** | **L0 Reviewer** | **L1 Reviewer** | **L2 Reviewer** |
| ---------- | -------------- | ----------- | --------------- | --------------- | --------------- |
| Yogesh     | 07-12-2026     | v1.0        | anirudh        | Aman raj | Sandeep/Ravindra |


---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Deployment Flow Diagram](#2-deployment-flow-diagram)
3. [How to Achieve via Terraform](#3-how-to-achieve-via-terraform)
4. [Demo Steps (Manual & Terraform)](#4-demo-steps-manual--terraform)
5. [Rollback Strategy](#5-rollback-strategy)
6. [Contact Information](#6-contact-information)
7. [References](#7-references)

---

## 1. Introduction

This document explains how to deploy **Immutable Infrastructure** using the **Rolling Deployment** strategy.

In Rolling Deployment, application instances are gradually replaced with new instances running the updated application version. Instead of replacing all instances at once, the deployment happens in smaller batches to maintain application availability.

In this approach, existing EC2 instances are not modified. New instances are launched using an updated AMI through a new Launch Template version, and old instances are gradually terminated after the new instances pass health checks.

**Key Objectives:**

- Deploy new application versions without modifying existing instances.
- Maintain application availability during deployment.
- Replace instances gradually in controlled batches.
- Validate new instances through health checks.
- Support rollback using the previous AMI and Launch Template version.

---

## 2. Deployment Flow Diagram

### Rolling Deployment Workflow

**Architecture Components:**

- Jenkins: Triggers and manages the deployment pipeline.
- Packer: Builds a new immutable AMI.
- Launch Template: Defines the AMI and EC2 instance configuration.
- Auto Scaling Group (ASG): Manages instance replacement.
- Application Load Balancer (ALB): Distributes application traffic.
- Target Group: Performs health checks on application instances.

### Deployment Steps

| Step | Stage | What Happens |
| :--- | :--- | :--- |
| **1** | **Initial State (v1)** | Existing EC2 instances running application version v1 serve user traffic through ALB. |
| **2** | **Build New AMI (v2)** | Packer creates a new AMI containing the updated application version. |
| **3** | **Update Launch Template** | A new Launch Template version is created with the updated AMI ID. |
| **4** | **Start Rolling Update** | ASG Instance Refresh starts replacing existing instances gradually with new instances. |
| **5** | **Health Check** | ALB Target Group validates newly launched instances before they receive traffic. |
| **6** | **Terminate Old Instances** | After successful replacement and health validation, old instances are terminated. |
| **7** | **Deployment Complete** | All instances run the updated application version v2. |

### Example: Rolling Replacement

Assume the application is running on 4 EC2 instances.

| Deployment Stage | Old Instances (v1) | New Instances (v2) |
| :--- | :---: | :---: |
| Initial State | 4 | 0 |
| Stage 1 | 3 | 1 |
| Stage 2 | 2 | 2 |
| Stage 3 | 1 | 3 |
| Final State | 0 | 4 |

**Note:** The actual number of instances during deployment depends on ASG capacity settings, minimum and maximum healthy percentages, and the Instance Refresh configuration.

---

## 3. How to Achieve via Terraform

Terraform provides resources and configurations to implement Rolling Deployment using AWS infrastructure.

| Terraform Resource / Setting | Role in Rolling Deployment | How It Works |
| :--- | :--- | :--- |
| **AMI** | Immutable server image | Stores the application and its required dependencies for a specific release. |
| **Launch Template** | Instance configuration | Uses the updated AMI ID to launch new EC2 instances. |
| **Auto Scaling Group (ASG)** | Instance management | Maintains the desired number of instances and manages instance replacement. |
| **Instance Refresh** | Rolling replacement | Gradually replaces existing instances with instances using the updated Launch Template. |
| **Target Group** | Health check | Checks whether new EC2 instances are healthy and ready to receive traffic. |
| **ALB** | Traffic distribution | Routes user traffic to healthy registered instances. |
| **CloudWatch** | Monitoring | Monitors instance health, application metrics and deployment status. |

### 3.1 Launch Template Configuration

A new Launch Template version is created whenever a new application AMI is available.

```hcl
resource "aws_launch_template" "app" {
  name_prefix   = "employee-api-"
  image_id      = var.app_ami_id
  instance_type = "t3.micro"

  vpc_security_group_ids = [
    aws_security_group.app.id
  ]

  lifecycle {
    create_before_destroy = true
  }
}
```

### 3.2 Auto Scaling Group Configuration

The Auto Scaling Group uses the latest Launch Template version and maintains the required instance capacity.

```hcl
resource "aws_autoscaling_group" "app" {
  name                = "employee-api-asg"
  min_size            = 2
  max_size            = 4
  desired_capacity    = 2
  vpc_zone_identifier = var.private_subnet_ids

  target_group_arns = [
    aws_lb_target_group.app.arn
  ]

  launch_template {
    id = aws_launch_template.app.id

    version = aws_launch_template.app.latest_version
  }

  health_check_type         = "ELB"
  health_check_grace_period = 300

  instance_refresh {
    strategy = "Rolling"

    preferences {
      min_healthy_percentage = 50
      max_healthy_percentage = 100
      instance_warmup        = 300
      skip_matching          = true
    }

    triggers = ["launch_template"]
  }
}
```

### 3.3 How Instance Refresh Works

- Terraform detects a new Launch Template version.
- ASG Instance Refresh identifies the existing instances that need replacement.
- New instances are launched using the updated AMI.
- New instances are registered with the Target Group.
- ALB health checks validate the new instances.
- Old instances are gradually terminated.
- The process continues until all instances use the updated configuration.

**Important:** The example uses `min_healthy_percentage = 50` and `max_healthy_percentage = 100`. These are demonstration settings, not a guarantee of zero downtime. Configure them according to application capacity, desired instance count and availability requirements.

---

## 4. Demo Steps (Manual & Terraform)

| Step | Terraform Demo (Recommended) | Manual AWS Console Demo |
| :--- | :--- | :--- |
| **1. Deploy Initial Version (v1)** | Run `terraform apply` to create the Launch Template, ASG and ALB configuration using the v1 AMI. | Launch EC2 instances using v1 AMI and register them with the ALB Target Group through ASG. |
| **2. Build New Version (v2)** | Build a new AMI using Packer and update the `app_ami_id` variable. | Create a new AMI containing the updated application version. |
| **3. Update Launch Template** | Run `terraform plan` and `terraform apply` to create a new Launch Template version. | Create a new Launch Template version and select the updated AMI. |
| **4. Start Rolling Deployment** | Terraform triggers ASG Instance Refresh when the Launch Template changes. | Open ASG, select Instance Refresh and start the refresh process. |
| **5. Verify New Instances** | Check instance health through `aws elbv2 describe-target-health`. | Open the Target Group in AWS Console and verify that new instances show **Healthy** status. |
| **6. Complete Deployment** | Wait for Instance Refresh to complete successfully. | Monitor ASG Activity History and confirm that old instances are replaced. |
| **7. Verify Application** | Test the application endpoint using `curl` or a browser. | Access the ALB DNS URL and verify that the updated application version is running. |

### Useful AWS CLI Commands

**Check Auto Scaling Group:**

```bash
aws autoscaling describe-auto-scaling-groups \
  --auto-scaling-group-names employee-api-asg
```

**Check Instance Refresh Status:**

```bash
aws autoscaling describe-instance-refreshes \
  --auto-scaling-group-name employee-api-asg
```

**Check Target Group Health:**

```bash
aws elbv2 describe-target-health \
  --target-group-arn <target-group-arn>
```

**Check Launch Template Versions:**

```bash
aws ec2 describe-launch-template-versions \
  --launch-template-id <launch-template-id>
```

---

## 5. Rollback Strategy

Rollback is required when the new application version fails during deployment.

In Rolling Deployment, rollback can be performed by restoring the previous Launch Template version and initiating another Instance Refresh.

### Rollback Steps

1. Identify the deployment failure through ALB health checks, application monitoring or Jenkins.
2. Stop the ongoing Instance Refresh if required and supported by its current state.
3. Restore the previous Launch Template version containing the old AMI.
4. Update the ASG to use the previous Launch Template version.
5. Start a new Instance Refresh to replace instances running the failed version.
6. Verify that the previous application version is healthy.
7. Test the application endpoint to confirm successful recovery.

**Rollback Benefits:**

- Restores the previously working application version.
- Reduces the impact of failed deployments.
- Maintains application availability when sufficient healthy capacity is maintained.
- Provides a repeatable recovery process.

**Important:** Keep previous AMIs and Launch Template versions available until the new deployment is successfully validated. Application rollback does not automatically reverse database schema or data changes.

---

## 6. Contact Information

| Name | Email |
| :--- | :--- |
| Yogesh | yogesh.snaatak@mygurukulam.co |

---

## 7. References

| Resource | Link |
| :--- | :--- |
| AWS Instance Refresh | [AWS Documentation](https://docs.aws.amazon.com/autoscaling/ec2/userguide/instance-refresh-overview.html) |
| Terraform AWS Auto Scaling Group | [Terraform Documentation](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/autoscaling_group) |
| Terraform AWS Launch Template | [Terraform Documentation](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/launch_template) |
| AWS Launch Templates | [AWS Documentation](https://docs.aws.amazon.com/autoscaling/ec2/userguide/launch-templates.html) |
| AWS Application Load Balancer | [AWS Documentation](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html) |
| AWS Target Group Health Checks | [AWS Documentation](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/target-group-health-checks.html) |
| HashiCorp Packer | [Packer Documentation](https://developer.hashicorp.com/packer/docs) |

---

**Conclusion:** Rolling Deployment with Immutable Infrastructure provides a controlled way to deploy updated application versions by gradually replacing existing EC2 instances. By combining Terraform, Packer, Launch Templates, Auto Scaling Groups and ALB, we can achieve consistent deployments, health-based validation and a reliable rollback mechanism.
