# Practical 4 — DNS Troubleshooting

## 1. Project Overview

This practical focused on understanding how the Domain Name System (DNS) translates domain names into IP addresses and how to investigate DNS resolution behaviour in a cloud environment.

Using Linux DNS utilities and different DNS resolvers, the lab explored A-record queries, DNS resolver responses, and Time to Live (TTL) values.

The practical also provided experience investigating how DNS resolution works within an AWS environment and comparing responses from different DNS resolvers.

## 2. Objectives

The objectives of this practical were to:

- Understand the role of DNS in network communication.
- Investigate common DNS record types.
- Perform DNS lookups using command-line utilities.
- Compare DNS responses from different resolvers.
- Examine A-record responses and TTL values.
- Understand DNS TTL values and caching behaviour.
- Explore DNS resolution using the AWS VPC DNS resolver.
- Develop a structured approach to DNS troubleshooting.

## 3. DNS Tools and Commands Used

The practical used the Linux `dig` utility to investigate DNS records and compare responses from different DNS resolvers.

### 3.1 Querying the Default DNS Resolver

```bash
dig github.com A +noall +answer

```

### 3.2 Querying the AWS VPC DNS Resolver

```bash
dig @<AWS_VPC_DNS_RESOLVER> github.com A +noall +answer

```
The command queried the AWS VPC DNS resolver directly.

### 3.3 Querying Google Public DNS

```bash
dig @8.8.8.8 github.com A +noall +answer

```
The command queried Google's public DNS resolver for comparison.

### 3.4 Understanding the Command Options

- `dig`: Performs DNS queries.
- `@server`: Specifies the DNS resolver.
- `A`: Requests an IPv4 address record.
- `+noall`: Suppresses most output sections.
- `+answer`: Displays only the answer section.


## 4. DNS Resolver Comparison and Results

### 4.1 Results Summary

The DNS queries successfully resolved `github.com` using all three DNS resolvers.

| DNS Resolver | DNS Server | Resolved IPv4 Address | TTL (Seconds) | Result |
|---|---|---|---:|---|
| Default DNS Resolver | System default | 140.82.114.3 | 54 | Successful |
| AWS VPC DNS Resolver | AWS VPC Resolver (VPC+2) | 140.82.112.4 | 14 | Successful |
| Google Public DNS | 8.8.8.8 | 140.82.114.4 | 60 | Successful |


### 4.2 Comparing DNS Responses

The queries returned different IPv4 addresses for `github.com`, even though all three DNS resolvers successfully resolved the domain.

This does not necessarily indicate a DNS problem. Large services such as GitHub use distributed infrastructure, and DNS responses can vary due to load balancing, geographic routing, and DNS caching.

### 4.3 Key Observations

- All three DNS resolvers successfully returned an IPv4 address for `github.com`.
- The returned IP addresses were different across the three queries.
- The AWS VPC DNS resolver responded successfully when queried directly.
- Google Public DNS also resolved the domain successfully.
- Different DNS responses do not automatically indicate a DNS failure.

## 5. DNS Troubleshooting Findings

### 5.1 What the Practical Demonstrated

This practical demonstrated how to use the Linux `dig` utility to investigate DNS resolution and compare responses from different DNS resolvers.

The tests confirmed that:

- The default DNS resolver successfully resolved `github.com`.
- The AWS VPC DNS resolver successfully resolved `github.com`.
- Google Public DNS successfully resolved `github.com`.
- Different DNS resolvers returned different IPv4 addresses for the same domain.

### 5.2 Understanding DNS Troubleshooting

When investigating DNS-related issues, it is important to establish whether a domain name can be resolved successfully.

The `dig` command helps troubleshoot DNS by allowing an engineer to:

- Check whether a domain resolves to an IP address.
- Query a specific DNS resolver.
- Compare DNS responses from different resolvers.
- Inspect DNS record information, including record type and TTL.

### 5.3 Distinguishing DNS Issues from Connectivity Issues

Successful DNS resolution does not automatically guarantee that an application or remote service is reachable.

DNS resolution and network connectivity are separate stages of communication.

For example, a domain may resolve successfully while an SSH connection to a remote server still fails.

Therefore, DNS results should be considered alongside other network troubleshooting checks.

## 6. Key Takeaways

This practical reinforced several important DNS troubleshooting concepts:

- DNS resolution translates domain names into IP addresses.
- Different DNS resolvers may return different IP addresses for the same domain.
- The `dig` command can query specific DNS servers and display DNS response details.
- The AWS VPC DNS resolver can be queried directly for comparison.
- Successful DNS resolution does not guarantee that an application or remote service is reachable.
- DNS troubleshooting should be considered alongside other network connectivity checks.

## 7. Technical Skills Demonstrated

- Linux command-line DNS troubleshooting.
- Using the `dig` utility to perform DNS queries.
- Querying different DNS resolvers.
- Inspecting IPv4 DNS records.
- Comparing DNS responses.
- Understanding the relationship between DNS resolution and network connectivity.
- Basic AWS VPC DNS troubleshooting.

## 8. Conclusion

This practical provided hands-on experience using the Linux `dig` utility to investigate DNS resolution and compare responses from different DNS resolvers.

The exercise reinforced the importance of checking DNS resolution as part of a structured network troubleshooting process. It also demonstrated that successful DNS resolution does not necessarily mean that the destination application or service is reachable.

## 9. AI-Assisted DNS Troubleshooting

AI can support DNS troubleshooting by helping engineers interpret DNS query results, identify unusual responses, and investigate possible resolution issues.

Potential applications include:

- Analyzing `dig` command output from different DNS resolvers.
- Comparing DNS responses and identifying differences in returned IP addresses and TTL values.
- Helping interpret DNS record types, including A and CNAME records.
- Identifying possible DNS resolution problems from command output and logs.
- Suggesting additional troubleshooting commands based on observed results.

### Example AI-Assisted Troubleshooting Workflow

1. Run DNS queries using `dig`.
2. Collect the responses from the default, AWS VPC, and Google Public DNS resolvers.
3. Provide the command output to an AI assistant for interpretation.
4. Review the AI-generated observations and suggested troubleshooting steps.
5. Verify all findings independently using DNS tools and network tests.

AI can help accelerate investigation and make DNS output easier to understand. However, engineers must validate AI-generated suggestions before taking action.
