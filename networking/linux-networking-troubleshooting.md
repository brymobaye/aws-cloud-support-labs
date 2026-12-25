# Practical 5 – Linux Networking Troubleshooting

## Overview

This practical documents Linux network troubleshooting on an Ubuntu EC2 instance. The work followed a layered approach: inspect interface configuration, verify routes and reachability, test TCP and HTTP separately, inspect DNS and sockets, review host firewall state, check MTU/path MTU, verify Nginx, and inspect packets with `tcpdump`.

> **Evidence standard:** Findings below are limited to commands and results visible in the Practical 5 screenshots. A topic is not described as completed where the supplied evidence does not demonstrate it.

## Environment and network configuration

The screenshots show an Ubuntu Linux EC2 host using interface ens5.

Commands used:

```bash
ip -br addr
ip route
ip neigh
ip -s link
ip link show ens5
```

Observed configuration:

- Interface: `ens5`
- IPv4 address: Private IPv4 address assigned to the EC2 instance.
- Connected subnet: Private VPC subnet.
- Default gateway: VPC subnet gateway.
- Default route uses `ens5`.
- The neighbor table showed the VPC gateway on ens5 in REACHABLE state.
- `ens5` reported an interface MTU of `9001`.
- The interface statistics screenshot showed zero RX/TX errors and drops for the displayed interfaces. The counters shown for ens5 were 9,557 received packets and 8,488 transmitted packets at the time of capture. These are packet counts, not byte counts.

Evidence:
- `61-linux-network-interfaces-and-ip-addresses.png`
- `62-linux-routing-table-and-default-gateway.png`
- `p5-linux-arp-neighbor-table.png`
- `p5-linux-network-interface-statistics.png`

## Connectivity checks

### ICMP reachability

Commands shown:

```bash
# Replace GATEWAY_IP with your actual VPC gateway address
GATEWAY_IP="your-vpc-gateway-ip"
ping -c 4 "$GATEWAY_IP"
```

Observed results:

- The default gateway replied to all four probes: 0% packet loss; average RTT approximately 0.060 ms.
- `8.8.8.8` replied to all four probes: 0% packet loss; average RTT approximately `0.974 ms`.
- `google.com` resolved to an IPv4 address and replied to all four probes: 0% packet loss; average RTT approximately `1.884 ms`.

These results demonstrate successful ICMP reachability to the gateway, a public IP address, and a DNS hostname at the time of testing.

Evidence:
- `03-network-connectivity-ping-tests.png`
- `63-linux-default-gateway-connectivity-test.png`
- `65-linux-external-ip-connectivity-ping.png`

### Route-path inspection

Commands shown:

```bash
tracepath google.com
tracepath -m 8 8.8.8.8
```

The tracepath output identified the local path MTU as approximately `9001/9002` at the instance, then showed the first network hop as `VPC gateway` with a path MTU of `1500`. Some intermediate hops responded, while many later hops returned `no reply`. The limited-hop test stopped after eight hops.

A `no reply` result does not by itself prove that forwarding is broken; routers may not return the probe responses used by tracepath. The important path-MTU observation was that the path beyond the instance was constrained to `1500` bytes.

Evidence:
- `04-tracepath-availability-check.png`
- `05a-tracepath-google-network-hops.png`
- `05b-tracepath-google-no-reply-results.png`
- `06-tracepath-google-public-ip-limited-hops.png`
- `64-linux-external-destination-route-lookup.png`

## TCP connectivity versus HTTP response

Commands shown:

```bash
nc -vz -w 5 google.com 443
curl -I --connect-timeout 5 https://google.com
curl -IL --connect-timeout 5 https://google.com
```

Observed results:

- Netcat successfully established a TCP connection to `google.com` on port `443`.
- The initial HTTPS HEAD request returned `HTTP/2 301`, indicating a redirect response.
- Following the redirect with `curl -IL` produced a final `HTTP/2 200` response.

This illustrates the distinction between transport-layer reachability and application-layer behavior: a successful TCP connection to port 443 confirms that the TCP connection was established, while the HTTP response reveals the web server's application-level status and redirect behavior.

A separate negative test used a deliberately invalid hostname:

```bash
curl -v --connect-timeout 5 https://nonexistent-host-12345.example.invalid
```

The command returned `curl: (6) Could not resolve host`, demonstrating a DNS name-resolution failure before an HTTPS connection could be made.

Evidence:
- `09-tcp-connectivity-google-443.png`
- `10-https-connectivity-google-http-301.png`
- `11-https-redirect-followed-http-200-part1.png`
- `11-https-redirect-followed-http-200-part2.png`
- `41-curl-dns-resolution-error.png`

## DNS resolver troubleshooting

Commands shown:

```bash
resolvectl status
resolvectl query google.com
sudo resolvectl statistics
```

Observed results:

- The host used `systemd-resolved` with the local stub resolver.
- The configured upstream DNS resolver was an AWS-provided VPC DNS resolver.
- The host used an internal EC2 DNS search domain.
- `resolvectl query google.com` returned IPv4 and IPv6 address records.
- The resolver statistics screenshot showed 112 total transactions, 6 cache hits, and 106 cache misses. The displayed timeout and failure counters were zero.

The invalid-hostname `curl` test above provided a negative DNS-resolution example. The screenshots support successful normal hostname resolution as well as a failed lookup for a deliberately nonexistent name.

Evidence:
- `p5-linux-dns-resolver-configuration.png`
- `p5-linux-dns-hostname-resolution.png`
- `p5-linux-dns-resolver-statistics.png`
- `41-curl-dns-resolution-error.png`

## Listening ports and network sockets

Command shown:

```bash
sudo ss -tulnp
```

The captured socket listing showed, among other entries:

- Nginx listening on `0.0.0.0:80` and `[::]:80`.
- SSH listening on port `22` on IPv4 and IPv6.
- `systemd-resolved` listening on local DNS stub addresses `127.0.0.53:53` and `127.0.0.54:53`.
- DHCP client traffic on UDP port `68`.
- `chronyd` using UDP port `323` on loopback and IPv6 loopback.

`ss -tulnp` is useful for checking whether a service has a listening socket and identifying the owning process. A listening socket alone does not establish that the service is reachable through cloud security controls or from an external client.

Evidence:
- `p5-linux-listening-network-sockets.png`

## Host firewall inspection

Commands shown:

```bash
sudo ufw status verbose
sudo iptables -L -n -v
sudo nft list ruleset
sysctl net.ipv4.ip_forward
```

Observed results:

- UFW was inactive.
- The displayed iptables `INPUT`, `FORWARD`, and `OUTPUT` policies were `ACCEPT`; no filtering rules were shown in the captured listing, and the displayed counters were zero.
- The nftables ruleset output showed no rules.
- IPv4 forwarding was disabled (`net.ipv4.ip_forward = 0`).

These are observations of the host firewall configuration at capture time. They do not describe AWS security groups or network ACLs, which are separate network-control layers.

Evidence:
- `p5-linux-ufw-firewall-status.png`
- `p5-ubuntu-ufw-firewall-status.png`
- `p5-linux-iptables-firewall-rules.png`
- `p5-linux-nftables-firewall-rules.png`

## MTU and Path MTU testing

Commands shown:

```bash
ip link show ens5
ping -c 4 -M do -s 1472 8.8.8.8
ping -c 4 -M do -s 1473 8.8.8.8
```

Observed results:

- The `ens5` interface MTU was `9001`.
- A DF (do-not-fragment) ping with a payload size of `1472` succeeded for all four probes. With the IPv4 header, this corresponds to a 1500-byte IP packet.
- Increasing the payload to `1473` produced an ICMP “Frag needed and DF set” response from `VPC gateway`, reporting MTU `1500`; the local ping output also reported that the message was too long for MTU 1500.
- The tracepath test independently showed the path MTU dropping from the instance's jumbo-frame MTU to `1500` at the first hop.

This demonstrates why the interface MTU and the usable end-to-end Path MTU can differ. The instance interface supported jumbo frames, but the tested external path was constrained to 1500 bytes.

Evidence:
- `p5-mtu-path-size-testing.png`
- `05a-tracepath-google-network-hops.png`
- `06-tracepath-google-public-ip-limited-hops.png`

## Nginx service verification

Command shown:

```bash
sudo systemctl status nginx --no-pager
```

Observed result:

- `nginx.service` was `active (running)`.
- The service was enabled.
- The service status showed the Nginx master process and worker processes.
- The socket listing also showed Nginx listening on port 80 for IPv4 and IPv6.

This verifies the service state and local listening sockets at the time of capture. The separate HTTPS checks to Google were outbound tests and should not be confused with a test of the EC2 instance's own Nginx website.

Evidence:
- `p5-nginx-service-status-running.png`
- `p5-linux-listening-network-sockets.png`

## Packet analysis with tcpdump

Command shown:

```bash
sudo tcpdump -i lo -nn -c 6 'tcp port 80'
```

The screenshot captured a local TCP exchange over the loopback interface (`lo`) between `127.0.0.1` and `127.0.0.1:80`. The visible packet sequence included:

1. TCP SYN from the local client to port 80.
2. SYN-ACK from the local server.
3. ACK completing the TCP three-way handshake.
4. An HTTP `GET /` request.
5. An HTTP `200 OK` response in the captured exchange.

This is evidence of a local HTTP packet capture on loopback. The supplied screenshot set does **not** show separate tcpdump captures for DNS traffic or HTTPS/TLS traffic, so those are not claimed as completed packet-capture exercises here.

Evidence:
- `p5-tcpdump-local-http-packet-capture.png`

## TCP retransmission investigation

The supplied Practical 5 screenshots do not show a TCP retransmission capture or a retransmission counter/result. Therefore, this practical does not claim that a retransmission investigation was completed or that retransmissions were observed.

For a future repeatable investigation, a capture could be examined for repeated TCP sequence ranges and retransmission annotations, but that is a suggested follow-up—not a recorded result from this practical.

## Troubleshooting methodology

The practical reinforces a layered workflow:

1. **Interface:** Confirm the interface is up and has the expected IP address and MTU (`ip -br addr`, `ip link`).
2. **Local routing:** Inspect routes and the default gateway (`ip route`).
3. **Neighbor resolution:** Check the gateway's link-layer neighbor entry (`ip neigh`).
4. **Reachability:** Test the gateway and external destinations by IP (`ping`).
5. **Path:** Inspect route hops and path MTU (`tracepath`).
6. **DNS:** Check resolver configuration and hostname lookup (`resolvectl`).
7. **Transport:** Test a target TCP port (`nc`).
8. **Application:** Inspect HTTP response codes and redirects (`curl`).
9. **Sockets and service:** Identify listening processes (`ss`) and verify service state (`systemctl`).
10. **Host filtering:** Inspect UFW, iptables, and nftables, while remembering that cloud firewalls are separate.
11. **Packets:** Capture traffic at the relevant interface (`tcpdump`) and correlate the handshake and application exchange.

The key diagnostic lesson is to isolate the layer where the failure occurs rather than treating every connection problem as a generic “network issue.”

## Interview takeaways

- **How do you troubleshoot a Linux host with no internet access?** Start with interface state and IP configuration, then routes and gateway reachability, followed by public-IP reachability, DNS, TCP port connectivity, and application response.
- **What is the difference between `ping`, `nc`, and `curl`?** `ping` tests ICMP reachability, `nc` can test TCP port connectivity, and `curl` tests the application protocol and response.
- **Why can `nc` succeed while `curl` returns an error?** TCP connectivity may be available while the application protocol, TLS negotiation, HTTP request, or name resolution still fails.
- **What does a `301` response mean?** The server is redirecting the client; following the redirect can reveal the final response, as in the observed `301` followed by `200`.
- **Why can an EC2 interface MTU of 9001 still have a path MTU of 1500?** The end-to-end path is limited by the smallest MTU along the route.
- **What does a `no reply` hop in `tracepath` mean?** The hop did not return a response to that probe; it does not alone prove that the route is broken.
- **What does `ss -tulnp` tell you?** Which sockets are listening and which processes own them; it does not prove external reachability.
- **Why inspect both Linux firewalls and AWS network controls?** Host firewall rules and AWS security groups/network ACLs operate at different layers.

## Evidence inventory

The screenshots included in `screenshots/Linux Network Troubleshooting images/` are the evidence set supplied for this practical. They cover interface addressing, routes, gateway and external reachability, tracepath, TCP/HTTPS checks, DNS, sockets, firewall state, MTU/PMTU, Nginx, and a local HTTP packet capture.

### Evidence gaps retained explicitly

- No screenshot in this evidence set demonstrates a TCP retransmission investigation.
- No separate tcpdump screenshot demonstrates DNS packet capture.
- No separate tcpdump screenshot demonstrates HTTPS/TLS packet capture.
- No separate screenshot establishes the exact output of every command listed in the broader original topic outline; only the outputs described above are treated as verified.

---

**Practical 5 status:** Documented from the supplied screenshots and previously recovered session findings. Review this file and the evidence folder before committing it to the GitHub repository.
