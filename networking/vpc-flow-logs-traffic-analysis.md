# AWS VPC Flow Logs — Traffic Analysis

## Practical 2C — Cloud Support Networking Lab

## 1. Project Overview

This practical demonstrates how AWS VPC Flow Logs can be used to capture and analyze network traffic flowing to and from cloud resources.

The exercise focuses on understanding traffic acceptance and rejection, examining network flow records, and using Amazon CloudWatch Logs to investigate network connectivity.

The objective is to develop a structured approach to network traffic analysis and demonstrate how VPC Flow Logs can support cloud troubleshooting and root cause investigation.

---

## 2. Environment

| Component | Configuration |
|---|---|
| Cloud Provider | Amazon Web Services (AWS) |
| Networking Service | Amazon VPC |
| Traffic Logging | VPC Flow Logs |
| Log Destination | Amazon CloudWatch Logs |
| Compute | Amazon EC2 |
| Operating System | Ubuntu Linux |
| Web Server | Nginx |
| Client | Windows PowerShell |
| Protocols | TCP / HTTP |

---

## 3. Objective

The objective of this practical was to enable and examine AWS VPC Flow Logs to understand network traffic flowing to and from an EC2 instance.

The exercise focused on:

- Understanding how VPC Flow Logs capture network traffic metadata.
- Identifying accepted and rejected traffic.
- Examining source and destination IP addresses.
- Reviewing traffic protocols and port information.
- Using Amazon CloudWatch Logs to investigate network activity.
- Applying flow log evidence to cloud network troubleshooting.

## 4. Flow Log Configuration

This section documents the creation and configuration of AWS VPC Flow Logs, including the CloudWatch log group used to collect and store network traffic records.

![CloudWatch VPC Flow Logs log group](screenshots/04-vpc-flow-logs-cloudwatch-log-group-redacted.png)

The Flow Log configuration was:

| Setting | Configuration |
|---|---|
| Flow Log Name | ec2-network-flow-log |
| Status | Active |
| Traffic Type | All traffic |
| Destination | Amazon CloudWatch Logs |
| Log Group | /aws/vpc/flowlogs/ec2-network-lab |
| Maximum Aggregation Interval | 10 minutes |
| Log Record Format | AWS default format |

The Flow Log was configured to capture both accepted and rejected network traffic for analysis in CloudWatch Logs.

## 5. Understanding VPC Flow Log Records

VPC Flow Logs capture metadata about IP traffic flowing through network interfaces within an AWS environment.

Each flow log record contains fields that help identify and investigate network communication.

Important fields include:

| Field | Description |
|---|---|
| version | Version of the VPC Flow Logs format |
| account-id | AWS account associated with the traffic |
| interface-id | Network interface associated with the traffic |
| srcaddr | Source IP address |
| dstaddr | Destination IP address |
| srcport | Source port |
| dstport | Destination port |
| protocol | IANA protocol number |
| packets | Number of packets transferred |
| bytes | Number of bytes transferred |
| start | Start time of the captured traffic |
| end | End time of the captured traffic |
| action | Indicates whether traffic was accepted or rejected |
| log-status | Indicates whether the flow log record was successfully captured (`OK`), contained no data (`NODATA`), or had records skipped (`SKIPDATA`). |

The `action` field is particularly useful when investigating connectivity issues:

- `ACCEPT` — Traffic was permitted by the applicable network controls.
- `REJECT` — Traffic was rejected by the applicable network controls.

These records provide valuable evidence when troubleshooting network connectivity. However, an `ACCEPT` record does not guarantee that the application successfully processed the request or returned an HTTP response.

---

## 6. Traffic Analysis

This section examines the VPC Flow Log records delivered to Amazon CloudWatch Logs.

The analysis focuses on identifying source and destination addresses, traffic protocols, port numbers, and whether network traffic was accepted or rejected.

The goal is to use recorded network activity as evidence when investigating connectivity issues.

---

### 6.1 Reviewing Accepted Traffic Records

The CloudWatch log stream was filtered using the `ACCEPT` search term to examine network traffic permitted by the applicable network controls.

The records showed both inbound and outbound traffic associated with the EC2 instance.

The observed traffic included:

- TCP traffic using protocol number 6.
- UDP traffic using protocol number 17.
- Traffic involving destination or source port 80.
- Traffic involving port 443.
- UDP traffic involving port 123.

Each record contained network metadata, including source and destination addresses, source and destination ports, protocol number, packet count, byte count, start time, end time, action, and log status.

**Finding:** The records demonstrated that the VPC Flow Logs were capturing accepted network traffic and providing useful evidence for investigating communication between the EC2 instance and external endpoints.

An `ACCEPT` record confirms that the traffic was permitted at the network-control level. It does not independently confirm successful application processing or an HTTP response.
![CloudWatch accepted VPC Flow Logs](screenshots/05-vpc-flow-logs-accepted-traffic-redacted.png)

### 6.2 Reviewing Rejected Traffic Records

The CloudWatch log events were filtered using the `REJECT` keyword to identify network traffic rejected by applicable network controls.

The records showed multiple rejected traffic entries, demonstrating that VPC Flow Logs were capturing traffic that was not permitted.

**Finding:** The `REJECT` records provide useful evidence for investigating network connectivity problems and identifying traffic denied by network controls.

A `REJECT` record indicates that traffic was rejected at the network-control level. Further investigation may be required to identify the specific control responsible.

![CloudWatch rejected VPC Flow Logs](screenshots/06-vpc-flow-logs-rejected-traffic-redacted.png)

### 6.3 Comparing ACCEPT and REJECT Records

VPC Flow Logs use the `action` field to indicate whether traffic was permitted or rejected by network controls.

| Action | Meaning | Troubleshooting significance |
|---|---|---|
| ACCEPT | Traffic was permitted by the applicable network controls. | Confirms network-level permission, but not successful application communication. |
| REJECT | Traffic was denied by the applicable network controls. | Indicates that network controls may be blocking communication and require further investigation. |

**Key observation:** Comparing ACCEPT and REJECT records helps identify differences in network traffic behavior and provides useful evidence when troubleshooting connectivity issues.

VPC Flow Logs should be used alongside Security Group rules, Network ACLs, route tables, and application-level tests to investigate the underlying cause of a connectivity problem.

## 7. Troubleshooting Workflow

### 7.1 Define the Connectivity Test

Before investigating network traffic, identify the connection being tested.

Record the following details:

- **Source:** The client or system initiating the connection.
- **Destination:** The target EC2 instance or service.
- **Destination port:** The port the application is expected to use.
- **Protocol:** TCP or UDP.
- **Timestamp:** The approximate time the connectivity test was performed.

Defining these details helps narrow down the relevant VPC Flow Logs records during the investigation.

### 7.2 Review Relevant Flow Log Records

Open the VPC Flow Logs log group in Amazon CloudWatch Logs and narrow the results to the time of the connectivity test.

Review the matching records and examine the following fields:

- **Source and destination addresses:** Identify the systems communicating.
- **Protocol:** Determine whether the traffic uses TCP or UDP.
- **Source and destination ports:** Identify the service involved.
- **Action:** Check whether the traffic was accepted or rejected.
- **Log status:** Confirm whether the flow log record was successfully captured.

Correlating these fields with the connectivity test helps determine whether the traffic reached the network controls and whether it was permitted or rejected.

### 7.3 Interpret the Findings

Use the flow log records to determine what happened during the connectivity test.

- **ACCEPT:** The traffic was permitted by the applicable network controls. If the application is still unreachable, continue investigating the application, service configuration, and response.
- **REJECT:** The traffic was denied by network controls. Review the Security Group rules, Network ACLs, and other relevant network configurations.
- **No matching records:** Confirm the flow log configuration, capture window, traffic direction, and whether the expected traffic was generated.

The findings should be correlated with the original connectivity test results before identifying a likely cause.

VPC Flow Logs provide network-level evidence, but they do not independently confirm that an application successfully processed a request.

### 7.4 Document the Findings

Record the results of the investigation, including:

- **Connectivity test:** The command or test used and its result.
- **Flow log evidence:** Whether matching ACCEPT or REJECT records were identified.
- **Network observations:** Relevant protocols, ports, and traffic direction.
- **Likely cause:** The network or application component requiring further investigation.
- **Next action:** The corrective action or additional test required.

Clear documentation provides a repeatable troubleshooting record and makes it easier for other engineers to understand the investigation.

## 8. Practical Results and Key Takeaways
### 8.1 Practical Results

This practical demonstrated how Amazon VPC Flow Logs can be used to monitor and investigate network traffic associated with an EC2 instance.

The lab activities included:

- Configuring VPC Flow Logs to capture network traffic.
- Sending flow log records to Amazon CloudWatch Logs.
- Reviewing accepted (`ACCEPT`) and rejected (`REJECT`) traffic records.
- Examining source and destination addresses, protocols, ports, timestamps, and traffic actions.
- Using network connectivity test results alongside flow log evidence to support troubleshooting.

**Outcome:** Successfully configured and reviewed VPC Flow Logs in CloudWatch, gaining practical experience interpreting network-level traffic records.

### 8.2 Technical Skills Demonstrated

This exercise strengthened practical skills in the following areas:

- **AWS CloudWatch:** Configuring and reviewing VPC Flow Logs in CloudWatch Logs.
- **AWS Networking:** Understanding traffic flow within a VPC and communication involving EC2 instances.
- **Network Troubleshooting:** Investigating accepted and rejected traffic using flow log records.
- **TCP/IP Fundamentals:** Interpreting protocols, source and destination ports, and network addresses.
- **Log Analysis:** Filtering and interpreting network events to identify relevant troubleshooting evidence.
- **Technical Documentation:** Recording procedures, observations, findings, and troubleshooting steps in Markdown.

These skills are relevant to Cloud Support, Cloud Engineering, and Infrastructure Support responsibilities.

### 8.3 Key Takeaways

The main lessons from this practical include:

1. **Visibility matters:** VPC Flow Logs provide valuable network-level visibility into traffic associated with AWS resources.
2. **ACCEPT and REJECT have different meanings:** ACCEPT confirms traffic was permitted by network controls, while REJECT indicates traffic was denied.
3. **Logs support troubleshooting:** Flow log records help narrow down connectivity problems by examining addresses, protocols, ports, and traffic actions.
4. **Multiple checks are necessary:** Flow Logs should be analyzed alongside Security Groups, Network ACLs, route tables, and application-level tests.
5. **Evidence-based troubleshooting is essential:** Network logs and connectivity test results should be correlated before identifying a likely root cause.

This practical reinforced the importance of structured troubleshooting, careful log analysis, and clear technical documentation in AWS environments.

