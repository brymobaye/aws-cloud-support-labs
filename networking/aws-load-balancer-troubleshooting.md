# Practical 7 – AWS Load Balancer Troubleshooting

## Overview

This practical demonstrates the configuration and validation of an AWS Application Load Balancer (ALB) in front of an existing EC2-hosted Nginx web server.

The exercise covered ALB creation, listener configuration, target group registration, health-check inspection, application access through the load balancer DNS name, and resource cleanup after testing.

> **Evidence standard:** This document records the configuration and results reported during the hands-on practical. It does not claim that additional failure-injection or troubleshooting tests were performed.

## Environment and architecture

- AWS Region: `us-east-1` (N. Virginia).
- Load balancer: `p7-web-alb`.
- Load balancer type: Application Load Balancer.
- Scheme: Internet-facing.
- IP address type: IPv4.
- Availability Zones selected: `us-east-1a` and `us-east-1c`.
- Listener: HTTP on port `80`.
- Target group: `p7-web-tg`.
- Registered target: Existing EC2 instance labelled **AWS Cloud Support**, using port `80`.
- Backend web server: Nginx.

### Architecture and traffic flow

The practical used the following traffic path:

```text
Internet Client
      |
      | HTTP Request (Port 80)
      v
Application Load Balancer
      |
      | HTTP Listener (Port 80)
      v
Target Group: p7-web-tg
      |
      | Forward to Registered Target (Port 80)
      v
EC2 Instance: AWS Cloud Support
      |
      v
Nginx Web Server
      |
      | HTTP Response
      v
Internet Client
```

The ALB provided the internet-facing entry point, while the target group identified the EC2 instance that received forwarded requests.

## 1. Application Load Balancer configuration

An Application Load Balancer named `p7-web-alb` was created.

Configuration:

- Scheme: Internet-facing.
- IP address type: IPv4.
- Availability Zones: `us-east-1a` and `us-east-1c`.
- Listener protocol: HTTP.
- Listener port: `80`.

An Application Load Balancer operates at Layer 7 of the OSI model. It can route HTTP and HTTPS requests to registered targets based on listener rules.

**Why this matters:** The load balancer provides a managed entry point for incoming application traffic instead of requiring clients to connect directly to the EC2 instance.

## 2. Target group configuration

A target group named `p7-web-tg` was created.

The existing EC2 instance labelled **AWS Cloud Support** was registered as a target on port `80`.

The target group provides the destination to which the ALB forwards incoming requests.

After registration, the target became **Healthy**.

**Why this matters:** A registered target must pass its configured health checks before the load balancer considers it healthy for normal traffic routing.

## 3. Health-check configuration

The target group's health-check settings were inspected.

| Setting | Configured value |
|---|---|
| Protocol | HTTP |
| Path | `/` |
| Port | Traffic port |
| Healthy threshold | 5 |
| Unhealthy threshold | 2 |
| Timeout | 5 seconds |
| Interval | 30 seconds |
| Success code | 200 |

The health check used HTTP requests to the root path (`/`) on the registered target's traffic port.

A successful HTTP response with status code `200` met the configured success-code requirement.

The registered EC2 target became **Healthy**, confirming that it passed the configured health checks.

**Why this matters:** Health checks help the load balancer determine whether registered backend targets are able to respond to application requests.

## 4. Application access through the ALB

The website was accessed successfully using the Application Load Balancer's DNS name.

The existing Nginx homepage loaded correctly through the ALB.

This demonstrated that:

- The ALB was created successfully.
- The HTTP listener was configured on port `80`.
- The target group contained the registered EC2 instance.
- The target was reported as Healthy.
- The application was accessible through the load balancer DNS name.

The successful homepage response confirmed end-to-end application access through the configured load-balancing path.

## 5. Resource cleanup and EC2 verification

After completing the tests, the Application Load Balancer and its target group were deleted to avoid ongoing charges from unused resources.

The original EC2 instance was retained.

A final EC2 inspection confirmed:

- Instance state: Running.
- Instance status checks: 3/3 passed.

This confirmed that the original EC2 instance remained running after the load balancer and target group were removed.

## 6. Troubleshooting methodology

The practical reinforced a structured approach to investigating an application behind an ALB.

When an application is unavailable through a load balancer, the following areas should be examined:

1. **Load balancer state:** Confirm that the ALB is active and configured as expected.
2. **Listener configuration:** Verify the listener protocol and port.
3. **Listener forwarding:** Confirm that the listener forwards requests to the intended target group.
4. **Target registration:** Check that the correct EC2 instance and port are registered.
5. **Target health:** Inspect the target health state and health-check configuration.
6. **Application availability:** Confirm that the backend application is running and responding on the expected port.
7. **Network access:** Where required, inspect Security Group rules and other network controls between the ALB and its targets.

These are troubleshooting checks to apply when investigating a failure; they are not additional failure scenarios claimed as tested in this practical.

## 7. Lessons learned

- An Application Load Balancer provides an internet-facing entry point for application traffic.
- ALB listeners define how incoming connections are accepted.
- Target groups identify the backend resources that receive forwarded traffic.
- Target health checks help determine whether backend resources are available.
- A Healthy target and a successful application request provide useful evidence that the load-balancing path is working.
- The ALB DNS name can be used to access an application without directly using the EC2 instance's public address.
- Resource cleanup is important when using temporary AWS infrastructure for hands-on labs.
- Load balancer health and EC2 instance health are separate checks and should be considered independently.

## 8. Interview questions and answers

**1. What is an Application Load Balancer?**

An Application Load Balancer is an AWS managed load-balancing service that operates at Layer 7 and distributes HTTP and HTTPS application traffic across registered targets.

**2. What is the purpose of a target group?**

A target group defines the backend targets that receive requests forwarded by a load balancer. It also maintains health-check settings for those targets.

**3. What is the purpose of an ALB listener?**

A listener checks for incoming connection requests using a configured protocol and port, then applies its forwarding or routing rules.

**4. What does a Healthy target indicate?**

It indicates that the target is responding successfully to the configured health checks and meets the target group's health criteria.

**5. What could cause an ALB target to become unhealthy?**

Possible causes include an application that is not responding, an incorrect health-check path or port, an unexpected response code, or network access restrictions.

**6. Why might an EC2 instance be running while an ALB target is unhealthy?**

EC2 instance status checks assess instance health, while ALB health checks assess whether the application target responds according to the target group's configuration. An instance can be running while its web application is unavailable.

**7. Why should temporary AWS resources be deleted after a lab?**

Deleting resources that are no longer needed helps avoid unnecessary AWS charges and keeps the environment clean.

## 9. Evidence and Visual Validation

This section presents the practical evidence collected during
the Application Load Balancer implementation and troubleshooting
exercise.

The screenshots document the AWS infrastructure configuration,
target registration, traffic routing, security controls,
application accessibility, health verification, and cleanup.

### 9.1 Initial Environment and ALB Configuration

#### Initial Load Balancer Inventory

![Initial Load Balancers](<screenshots/AWS Load Balancers/p7-01-no-existing-load-balancers.png>)

#### ALB Configuration Review

![ALB Configuration](<screenshots/AWS Load Balancers/p7-01-alb-configuration-review.png>)

#### Initial Target Group Inventory

![Initial Target Groups](<screenshots/AWS Load Balancers/p7-02-no-existing-target-groups.png>)

### 9.2 Target Group Creation and Registration

#### Target Group Creation

![Target Group Created](<screenshots/AWS Load Balancers/p7-03a-target-group-created.png>)

#### Registered EC2 Target

![Registered EC2 Target](<screenshots/AWS Load Balancers/p7-01-target-group-instance-registered.png>)

#### Target Registration Review

![Registered Target Review](<screenshots/AWS Load Balancers/p7-02b-registered-target-review.png>)

#### Target Group Health Check Review

![Target Group Health Review](<screenshots/AWS Load Balancers/p7-02a-target-group-health-check-review.png>)

### 9.3 ALB Activation and Availability Zones

#### ALB Listener Creation

![ALB Listener Created](<screenshots/AWS Load Balancers/p7-03-alb-created-listener.png>)

#### Registered Target Status

![Registered Target Status](<screenshots/AWS Load Balancers/p7-03b-registered-target-unused.png>)

#### Active Application Load Balancer

![Active ALB](<screenshots/AWS Load Balancers/p7-04-alb-active.png>)

#### Availability Zones and Subnets

![VPC Availability Zones](<screenshots/AWS Load Balancers/p7-05-vpc-subnets-availability-zones.png>)

### 9.4 Security Group Configuration

#### Initial Security Group Inventory

![Security Group Inventory](<screenshots/AWS Load Balancers/p7-13-security-group-inventory-before-alb.png>)

#### ALB Security Group Configuration

![ALB Security Group Configuration](<screenshots/AWS Load Balancers/p7-alb-security-group-configuration.png>)

#### ALB Security Group Creation

![ALB Security Group Created](<screenshots/AWS Load Balancers/p7-alb-security-group-created.png>)

#### Backend Security Group Configuration

![Backend Security Group Configuration](<screenshots/AWS Load Balancers/p7-alb-backend-security-group-configuration.png>)

#### Backend Security Group Creation

![Backend Security Group Created](<screenshots/AWS Load Balancers/p7-alb-backend-security-group-created.png>)

#### ALB Security Group Identification

![ALB Security Group Identified](<screenshots/AWS Load Balancers/p7-11-alb-security-group-identified.png>)

#### ALB Security Group Attachment

![ALB Security Group Attached](<screenshots/AWS Load Balancers/p7-05-alb-security-group-attached.png>)

#### EC2 Security Group Verification

![EC2 Security Groups](<screenshots/AWS Load Balancers/p7-05-ec2-security-groups-verified.png>)

#### EC2 Inbound Security Rules

![EC2 Inbound Rules](<screenshots/AWS Load Balancers/p7-10-ec2-security-group-inbound-rules.png>)

#### EC2 Security Group Inbound Sources

![EC2 Inbound Sources](<screenshots/AWS Load Balancers/p7-11-ec2-security-group-inbound-sources.png>)

#### Updated EC2 Security Groups

![Updated EC2 Security Groups](<screenshots/AWS Load Balancers/p7-04-ec2-instance-security-groups-updated.png>)

#### EC2 Security Group Outbound Rule

![EC2 Outbound Rule](<screenshots/AWS Load Balancers/p7-12-ec2-security-group-outbound-rule.png>)

### 9.5 Network Routing and Application Accessibility

#### Internet Gateway Attachment

![Internet Gateway Attached](<screenshots/AWS Load Balancers/p7-07-internet-gateway-attached.png>)

#### VPC Route Table and Internet Gateway

![VPC Route Table](<screenshots/AWS Load Balancers/p7-06-vpc-route-table-internet-gateway.png>)

#### ALB Listener Forwarding Configuration

![ALB Listener Configuration](<screenshots/AWS Load Balancers/p7-06-alb-listener-target-group.png>)

#### Successful Application Access

![ALB Application Access](<screenshots/AWS Load Balancers/p7-06-alb-application-access.png>)

### 9.6 Health Checks and Network ACL Verification

#### Target Group Health

![Target Group Health](<screenshots/AWS Load Balancers/p7-05-target-group-health.png>)

#### ALB Health Check Settings

![ALB Health Check Settings](<screenshots/AWS Load Balancers/p7-07-alb-health-check-settings.png>)

#### Network ACL Inbound Rules

![Network ACL Inbound Rules](<screenshots/AWS Load Balancers/p7-08-network-acl-inbound-rules.png>)

#### Network ACL Outbound Rules

![Network ACL Outbound Rules](<screenshots/AWS Load Balancers/p7-09-network-acl-outbound-rules.png>)

### 9.7 Resource Cleanup and Final Verification

#### ALB Deletion

![ALB Deleted](<screenshots/AWS Load Balancers/p7-08-alb-deleted.png>)

#### Target Group Deletion Confirmation

![Target Group Deletion](<screenshots/AWS Load Balancers/p7-09-target-group-deletion-confirmation.png>)

#### ALB Security Group Deletion

![ALB Security Group Deleted](<screenshots/AWS Load Balancers/p7-12-alb-security-group-deleted.png>)

#### Final EC2 Health Verification

![Final EC2 Health Checks](<screenshots/AWS Load Balancers/p7-04-ec2-instance-health-checks-passed.png>)

![Final EC2 Health Verification](<screenshots/AWS Load Balancers/p7-13-final-ec2-health-check.png>)