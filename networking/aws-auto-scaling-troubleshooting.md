# Practical 8 – AWS Auto Scaling Troubleshooting

## Objective

Create an EC2 launch template and an Auto Scaling group (ASG), verify an automatically launched instance, inspect scaling activity, investigate a scaling-policy creation error, and safely reduce capacity and clean up the resources.

## Environment and configuration

- **AWS Region:** US East (N. Virginia) — `us-east-1`
- **Launch template:** `p8-asg-launch-template`
- **Auto Scaling group:** `p8-web-asg`
- **AMI:** Ubuntu Server 24.04 LTS
- **Instance type:** `t3.micro`
- **Web server:** Nginx, configured through launch-template user data
- **Selected Availability Zones:** `us-east-1a` and `us-east-1c`

## 1. Auto Scaling group capacity fundamentals

An ASG uses three capacity settings:

- **Minimum capacity** is the lowest number of instances the group should maintain.
- **Desired capacity** is the target number of instances the group should run.
- **Maximum capacity** is the upper limit the group may reach.

For the initial configuration, the group was set to **minimum 1, desired 1, maximum 2**. These settings establish the permitted capacity range; they do not, by themselves, define a metric-based scaling response.

## 2. Create the launch template

Created `p8-asg-launch-template` using Ubuntu Server 24.04 LTS and a `t3.micro` instance type. User data installed and started Nginx and wrote a simple lab homepage so that an instance launched by the ASG could provide a basic web-server check.

![Launch-template user data](screenshots/AWS%20Auto%20Scaling%20Troubleshooting/p8-01-launch-template-user-data.png)

*The user-data field contains the Nginx setup and a simple HTML homepage. No credentials or access tokens are included in the script shown.*

![Launch template created](screenshots/AWS%20Auto%20Scaling%20Troubleshooting/p8-02-launch-template-created.png)

*AWS confirmed creation of `p8-asg-launch-template`.*

## 3. Create the Auto Scaling group

Created `p8-web-asg` from the launch template and selected subnets in `us-east-1a` and `us-east-1c`. The initial capacity settings were minimum 1, desired 1, and maximum 2.

![ASG Availability Zone and subnet selection](screenshots/AWS%20Auto%20Scaling%20Troubleshooting/p8-03-asg-vpc-subnet-selection.png)

*The configuration selected two Availability Zones to give the group placement options across zones.*

## 4. Verify the automatically launched instance

After the group was created, EC2 Auto Scaling launched an instance to meet the desired capacity of one. The ASG view showed **1 of 1 instance healthy**.

![ASG instance healthy](screenshots/AWS%20Auto%20Scaling%20Troubleshooting/p8-04-asg-instance-healthy.png)

*This confirms that the group reached its initial desired capacity and reported the instance as healthy.*

## 5. Attempt target tracking and investigate the error

A target tracking policy was configured in the creation workflow using **average CPU utilization** and a target value of **50%**, with a **300-second** instance warm-up setting.

![Target tracking policy configuration](screenshots/AWS%20Auto%20Scaling%20Troubleshooting/p8-06-asg-target-tracking-policy.png)

*This screenshot documents the policy settings entered during the attempt; it does not establish that the policy was successfully created or became active.*

AWS reported that it could not create the scaling policy because the EC2 Auto Scaling service-linked role was not yet available. The console message advised waiting for the role to propagate and retrying.

![Scaling policy creation error](screenshots/AWS%20Auto%20Scaling%20Troubleshooting/p8-05-asg-created-scaling-policy-error.png)

*The ASG itself was created successfully, but creation of the scaling policy failed. Therefore, metric-driven dynamic scaling was not demonstrated in this practical.*

## 6. Review ASG activity history

The activity history recorded a successful instance launch when the group’s desired capacity increased from zero to one. It also recorded the instance being selected for termination after desired capacity was changed from one to zero.

![ASG activity history showing launch and termination](screenshots/AWS%20Auto%20Scaling%20Troubleshooting/p8-07-asg-activity-history-launch-and-termination.png)

*The activity history provides evidence of the launch and subsequent termination events. The scale-down shown here followed a manual desired-capacity change; it is not evidence of a target tracking policy scaling the group in response to CPU utilization.*

## 7. Reduce capacity to zero

For the cleanup phase, the ASG capacity settings were changed to **minimum 0, desired 0, maximum 2**. The group then showed zero running instances and zero desired capacity.

![ASG capacity settings changed to zero](screenshots/AWS%20Auto%20Scaling%20Troubleshooting/p8-08-asg-capacity-set-to-zero.png)

*The minimum and desired values were set to zero so the group could scale down to no running instances.*

![ASG at zero capacity](screenshots/AWS%20Auto%20Scaling%20Troubleshooting/p8-09-asg-scaled-to-zero.png)

*The ASG overview showed zero instances at desired capacity zero.*

## 8. Cleanup

The lab resources were subsequently checked and cleaned up: the Auto Scaling group and its launch template were removed. The supplied screenshot set documents the zero-capacity state, but does **not** include a dedicated deletion-confirmation screenshot for either resource; the cleanup completion is recorded from the lab walkthrough rather than represented as screenshot evidence.

## Key takeaways

- A launch template provides a repeatable EC2 configuration, including user data for basic instance setup.
- An ASG maintains its desired capacity within configured minimum and maximum limits.
- The ASG successfully launched an instance and reported it healthy.
- The target tracking policy attempt failed because the service-linked role was not yet available; dynamic metric-based scaling was therefore not validated.
- Activity history is useful for tracing why instances launch or terminate.
- Reducing minimum and desired capacity to zero is a useful way to stop ASG-managed instances before cleanup.
