# Practical 6 – AWS VPC and Security Group Troubleshooting

## Objective

Investigate the network path to an EC2-hosted web service by checking the instance network interface, Security Group, Network ACL, subnet and route-table associations, Internet Gateway, and application-level responses. The practical also compares local and external TCP connectivity and uses a temporary inbound rule to isolate a port 81 reachability problem.

## Environment and evidence

- AWS Region: `us-east-1` (N. Virginia).
- EC2 instance: the instance labelled **AWS Cloud Support** in the supplied console evidence; state shown as **Running** and instance type shown as `t3.micro`.
- The screenshots include EC2 instance/subnet identification and VPC resource inspection. Account, instance, ENI, VPC, subnet, route-table and public-IP identifiers are intentionally not reproduced here.
- The practical used an Ubuntu EC2 web server with Nginx. The HTTP response identifies `nginx/1.24.0 (Ubuntu)`.

> **Evidence discipline:** This document records results visible in the supplied screenshots and classroom notes. Where the exact rule values or route entries are not legible/available in the evidence reviewed, they are described without guessing. Confirm exact values from the AWS console before adding them to this report.

## 1. EC2 networking configuration and ENI inspection

The EC2 console evidence identifies the running **AWS Cloud Support** instance and its subnet. The attached Elastic Network Interface (ENI) is the instance's virtual network interface in the VPC. The ENI is the point where the instance's private addressing and attached Security Group controls are associated.

**Why inspect it:** Confirm the instance is attached to the expected subnet and network interface before investigating higher-level controls. A running instance alone does not prove that its network path is correct.

**Sensitive evidence:** Redact account ID, instance ID, ENI ID, VPC ID, subnet ID, private/public IPv4 addresses, MAC address, and any other unique resource identifiers in screenshots.

## 2. Security Group inbound and outbound rules

The practical inspected the Security Group attached to the EC2 instance (labelled `my web` in the classroom notes). HTTP on TCP port 80 was the intended externally reachable service. The experiment later added a temporary inbound Custom TCP rule for port 81, restricted to the operator's public IP as a `/32`, and removed it after testing.

Security Groups are stateful. An allowed inbound connection's response traffic is permitted automatically; outbound rules still govern traffic initiated by the instance. Do not assume the outbound rule set from the inbound view—record the actual outbound tab separately if exact values are required.

**Why inspect it:** Security Groups are instance/ENI-level virtual firewalls. A missing inbound rule can prevent external TCP access even when the service is listening locally.

## 3. Network ACL inbound and outbound rules

The supplied Network ACL evidence shows the default Network ACL and its inbound/outbound rule views. The practical evidence identifies the default allow-all behavior in both directions. The ACL is associated with the relevant subnets shown in the console evidence.

Network ACLs are stateless. Return traffic must be permitted by the applicable outbound/inbound rules, including ephemeral ports where required. This differs from stateful Security Groups.

**Why inspect it:** Verify that subnet-level filtering is not denying the traffic before attributing a failure to the Security Group or application.

## 4. Subnet associations and route-table inspection

The screenshots show the main route table and its subnet-association view. The route-table details view displays **zero explicit subnet associations** and **six subnets without explicit associations**. Those subnets therefore use the VPC's main route table by default unless another association is configured.

The practical also inspected the relevant subnet and route-table relationship. Do not describe the six subnets as explicit associations: the console distinguishes explicit associations from subnets inheriting the main route table.

**Why inspect it:** A subnet needs an applicable route table. For direct IPv4 internet access, the route table must have an appropriate route to an Internet Gateway, and the instance must have a public IPv4 address (or another valid egress path).

## 5. Internet Gateway verification

The supplied VPC console screenshots show an Internet Gateway attached to the VPC. Attachment alone is not proof that the instance's subnet has a usable internet route; the effective route table must also contain the appropriate route.

**Why inspect it:** The Internet Gateway provides the VPC's internet connectivity boundary. Verify both attachment to the correct VPC and the effective subnet route.

## 6. External TCP connectivity test on port 80

From Windows PowerShell, the external TCP test was run against the EC2 public address:

```powershell
Test-NetConnection <EC2_PUBLIC_IP> -Port 80
```

The recorded result was:

```text
TcpTestSucceeded : True
```

The public IP is represented by a placeholder in this public-facing document. The actual address must not be copied into the published Markdown or screenshots.

**Why use `Test-NetConnection`:** It tests whether a TCP connection can be established to a specific host and port. It does not, by itself, prove that the HTTP application returns a successful response.

## 7. HTTP response verification with curl

The external HTTP response was checked from Windows:

```powershell
curl.exe -I http://<EC2_PUBLIC_IP>
```

The supplied terminal screenshot records:

```text
HTTP/1.1 200 OK
Server: nginx/1.24.0 (Ubuntu)
Content-Type: text/html
Content-Length: 607
Connection: keep-alive
```

This confirms that the HTTP request reached Nginx and received an HTTP 200 response at the time of the test.

**Why use `curl.exe -I`:** It sends an HTTP HEAD request and displays response headers. This verifies application-layer HTTP behavior beyond a successful TCP handshake.

## 8. Port 81 troubleshooting with Netcat

The initial external test to TCP port 81 failed. The practical then checked the port locally and started a temporary Netcat listener.

Listener command on the EC2 instance:

```bash
sudo nc -lv 81
```

The terminal showed that Netcat was listening on `0.0.0.0` port `81`.

Local connectivity test:

```bash
nc -vz 127.0.0.1 81
```

The local connection succeeded while the external port 81 test initially failed. This separated local listener availability from external network reachability.

**Why use Netcat:** Netcat provides a simple TCP listener/client for testing whether a port is accepting connections without involving Nginx or an HTTP application.

## 9. Temporary Security Group rule: add, test, remove

To isolate the external port 81 failure, the practical temporarily added an inbound Security Group rule:

- Type: Custom TCP
- Protocol: TCP
- Port: `81`
- Source: the operator's public IP as a `/32` (redacted in this document and screenshots)

After the temporary rule was added, the external test succeeded and the Netcat listener reported an incoming connection. The temporary port 81 rule was then removed. The original SSH/22 and HTTP/80 access was retained according to the classroom notes.

**Why this experiment matters:** The listener was reachable locally, but the external connection failed until the Security Group was changed. Allowing the specific source and port, then observing the external connection succeed, provided evidence that the Security Group rule was the relevant network control for this test.

**Safety note:** The port 81 rule was temporary and was removed after testing. Do not leave diagnostic access rules in place. Prefer a narrow source CIDR and the shortest practical test window.

## 10. Local versus external connectivity

The practical compared:

| Test | Result | What it established |
|---|---|---|
| Local TCP connection to `127.0.0.1:81` | Successful while Netcat listener was running | A process was listening and accepting local TCP connections. |
| External TCP connection to port 81 before the temporary rule | Failed | The port was not reachable from the external test client under the original rule set. |
| External TCP connection to port 81 after the temporary rule | Successful | The temporary Security Group allowance enabled the tested external connection. |
| External TCP connection to port 80 | Successful | TCP port 80 was reachable from the external client. |
| External HTTP request to port 80 | `HTTP/1.1 200 OK` | Nginx returned a successful HTTP response. |

A local test bypasses the VPC's external ingress path. Always test from the relevant client/network when validating public reachability.

## 11. Final configuration verification and cleanup

The temporary port 81 inbound rule was removed after the test. The final configuration should be checked in the Security Group console to confirm that the temporary rule is absent and only intended production rules remain. The screenshots include a before/added/removed sequence for the port 81 rule.

The evidence supplied supports that the temporary rule was removed. The final published screenshots must make the removed state readable while concealing account and network identifiers.

## Troubleshooting methodology

The practical followed a layered approach:

1. **Instance and interface:** Confirm the EC2 instance is running and attached to the expected ENI/subnet.
2. **Subnet controls:** Inspect the associated Network ACL and effective route table.
3. **VPC internet path:** Confirm the Internet Gateway is attached and the applicable route is correct.
4. **Instance-level access:** Inspect Security Group inbound/outbound rules.
5. **Transport layer:** Use `Test-NetConnection` or `nc` to test a specific TCP port.
6. **Application layer:** Use `curl.exe -I` to validate the HTTP response.
7. **Controlled isolation:** Compare local and external tests, make one narrow temporary rule change, retest, and remove the temporary rule.
8. **Cleanup:** Re-check the Security Group after removing the diagnostic rule.

This sequence avoids changing several controls at once and helps isolate the layer responsible for a connectivity failure.

## Interview questions and answers

**1. What is the difference between a Security Group and a Network ACL?**
A Security Group is stateful and is associated with network interfaces/instances. A Network ACL is stateless and is associated with subnets; inbound and outbound rules are evaluated separately.

**2. Why can a service work locally but fail externally?**
A local connection does not traverse the external VPC ingress path. External access can be blocked by the Security Group, Network ACL, route table, missing public addressing, Internet Gateway path, or upstream client network.

**3. What does `Test-NetConnection` prove?**
A successful result establishes TCP connectivity to the tested host and port. It does not prove that the HTTP application is healthy.

**4. Why did you use `curl.exe -I` after the TCP test?**
To verify the HTTP layer and inspect the server response. In this practical, the server returned `HTTP/1.1 200 OK` from Nginx.

**5. Why use Netcat for port 81?**
It creates a simple TCP listener and allows a client to test the port without depending on a web server. This helped distinguish listener availability from network access.

**6. What did the temporary Security Group rule demonstrate?**
The external port 81 test failed before the narrow inbound rule and succeeded after it was added while the Netcat listener was active. Removing the rule restored the intended configuration after the experiment.

**7. What is the significance of the main route table?**
Subnets without an explicit route-table association use the VPC's main route table. The effective route table, not merely a route table's existence, determines the subnet's routing behavior.

## Lessons learned

- A running EC2 instance does not guarantee external connectivity.
- ENI, subnet, route table, Network ACL, Security Group and Internet Gateway checks are complementary.
- Security Groups are stateful; Network ACLs are stateless.
- A TCP success and an HTTP success are different layers of evidence.
- Localhost testing cannot replace an external client test.
- Netcat is useful for isolating TCP listener and reachability issues.
- Temporary firewall changes should be narrow, documented, tested, and removed.
- Re-test the final configuration after cleanup.

## Screenshot evidence inventory

Place the publication-ready screenshots in:

`screenshots/AWS VPC and Security Group Troubleshooting/`

The ZIP supplied 33 images. The following descriptive filenames had a duplicated `.png` extension; normalize them to the names below when copying the reviewed/redacted publication versions:

- `p6-ec2-instance-subnet-identification.png`
- `p6-external-http-200-response.png`
- `p6-external-tcp-connectivity-test.png`
- `p6-external-tcp-port-81-blocked.png`
- `p6-main-route-table-subnet-associations-details.png`
- `p6-main-route-table-subnet-associations-overview.png`
- `p6-nacl-inbound-rules-allow-all.png`
- `p6-nacl-inbound-rules-default-allow.png`
- `p6-nacl-outbound-rules-allow-all.png`
- `p6-nacl-outbound-rules-default-allow.png`
- `p6-nacl-subnet-associations.png`
- `p6-security-group-before-port-81.png`
- `p6-security-group-port-81-rule-added.png`
- `p6-security-group-port-81-rule-configuration.png`
- `p6-security-group-temporary-port-81-rule-removed.png`
- `p6-vpc-internet-gateway-attached.png`
- `p6-vpc-internet-gateway-details.png`

The remaining 16 screenshots were supplied with their original numbered names: `Screenshot (796).png` through `Screenshot (808).png`, plus `Screenshot (820).png`, `Screenshot (821).png`, and `Screenshot (822).png`. Retain these originals during review. Rename them only after their individual contents have been mapped to a specific section; do not guess their subjects from sequence numbers.

## Publication redaction checklist

Before committing screenshots to a public repository, inspect and redact:

- AWS account ID and account alias/email if present.
- EC2 instance ID, ENI ID, VPC ID, subnet ID, route-table ID, Network ACL ID and Security Group ID.
- Public and private IPv4 addresses, IPv6 addresses, MAC addresses and DNS hostnames.
- Operator/client public IP address and the `/32` source CIDR used for the temporary rule.
- Browser profile/email, console URLs containing resource identifiers, and any unrelated personal information.

Keep protocol names, port numbers, rule actions, relevant route destinations/targets (with identifiers generalized where necessary), command output, and test outcomes readable. Preserve original screenshots privately and publish only reviewed redacted copies.

---

**Publication status:** Markdown draft prepared from the Practical 6 evidence and classroom notes. Screenshot copies still require individual redaction review and mapping before they are added to the public repository. No Git changes have been made, and nothing has been committed or pushed.
