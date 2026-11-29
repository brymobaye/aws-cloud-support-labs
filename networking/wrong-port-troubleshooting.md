# Practical 3 — Nginx Wrong-Port Troubleshooting

## 1. Project Overview

This practical demonstrates how to troubleshoot a web server connectivity problem caused by a port mismatch.

Nginx was initially configured to listen on TCP port 80. During the exercise, the listening port was changed to 8080 to simulate a common configuration issue.

The exercise involved identifying the port mismatch, testing connectivity, verifying the correct listening port, and restoring the original configuration.

## 2. Lab Environment

| Component | Description |
|---|---|
| Cloud Provider | Amazon Web Services (AWS) |
| Compute Service | Amazon EC2 |
| Operating System | Ubuntu 24.04 LTS |
| Web Server | Nginx |
| Client | Windows PowerShell |
| Original Port | TCP 80 |
| Alternate Port | TCP 8080 |
| Testing Tools | curl, ss, grep, systemctl |

## 3. Objective

The objectives of this exercise were to:

- Inspect the Nginx listening-port configuration.
- Identify the ports currently used by Nginx.
- Simulate a wrong-port configuration.
- Troubleshoot failed connections on port 80.
- Verify successful HTTP communication on port 8080.
- Restore the original port 80 configuration.
- Confirm that the web server was accessible again.

## 4. Initial Nginx Configuration

Before making changes, the existing Nginx configuration was inspected.

**Command:**

```bash
sudo grep -nE '^\s*listen' /etc/nginx/sites-enabled/default
```

**Purpose:**

Displays the Nginx listening directives and their line numbers.

The initial configuration showed:

- `listen 80 default_server;`
- `listen [::]:80 default_server;`

This confirmed that Nginx was configured to listen on port 80 for IPv4 and IPv6.

![Initial Nginx port configuration](screenshots/15-nginx-port-configuration.png)

## 5. Checking Nginx Service and Listening Ports

The Nginx service and active listening ports were inspected.

**Commands:**

```bash
sudo systemctl status nginx
```

Checks whether the Nginx service is running.

```bash
sudo ss -tulnp
```

Displays listening TCP and UDP ports and associated processes.


```bash
sudo ss -lntp | grep nginx
```

Filters the listening TCP ports to show Nginx processes.

These checks helped establish the initial server status and listening-port configuration.

## 6. Simulating the Wrong-Port Configuration

Nginx was reconfigured to use TCP port 8080 instead of port 80.

The Nginx site configuration was edited to change the listening directives from port 80 to port 8080. This simulated a port mismatch between the server configuration and the client's expected destination port.

The configuration was tested before restarting the service.

**Configuration test:**

```bash
sudo nginx -t
```

Checks the Nginx configuration for syntax errors.

After the configuration was validated, Nginx was restarted and its service status checked.

```bash
sudo systemctl restart nginx
```

Restarts the Nginx service so the configuration changes take effect.

```bash
sudo systemctl status nginx
```

Confirms whether Nginx is running.

The listening-port checks were then repeated to verify that Nginx was using port 8080.

![Nginx listening on alternate port](screenshots/18-nginx-listening-on-8080.png)

## 7. Testing Connectivity on the Original Port

A connection test was performed against port 80.

The connection failed because Nginx was no longer listening on that port.

This demonstrated how a service can be running while a client connection still fails because the expected port is not being used.

![Port 80 connection refused](screenshots/19-nginx-port-80-connection-refused.png)

## 8. Verifying HTTP on Port 8080

The web server was tested using the alternate port.

**Command:**

```bash
curl -I http://localhost:8080
```

**Purpose:**

Sends an HTTP request to the local Nginx server on port 8080 and displays the response headers.

The server returned:

```text
HTTP/1.1 200 OK
```

This confirmed that Nginx was responding successfully on port 8080.

![HTTP 200 response on port 8080](screenshots/20-nginx-http-200-on-port-8080.png)

## 9. Restoring the Original Port Configuration

After confirming the port mismatch, the Nginx configuration was restored to TCP port 80.

The configuration was tested again:

```bash
sudo nginx -t
```

Nginx was restarted:

```bash
sudo systemctl restart nginx
```

The listening ports were checked again:

```bash
sudo ss -lntp | grep nginx
```

The output confirmed that Nginx was listening on port 80 again.

![Restored Nginx port configuration](screenshots/22-nginx-restored-port-configuration.png)

![Nginx listening on restored port 80](screenshots/23-nginx-restored-listening-on-port-80.png)

## 10. Final Verification

The local web server was tested after restoring the original configuration.

**Command:**

```bash
curl -I http://localhost
```

The server returned:

```text
HTTP/1.1 200 OK
```

An external HTTP test was also performed from the Windows client to confirm that the EC2 web server was accessible again.

The final Nginx service status and listening-port configuration were checked to confirm successful recovery.

![Local HTTP 200 after restoration](screenshots/24-nginx-local-http-200-after-restoration.png)

![External HTTP 200 after restoration](screenshots/25-nginx-external-http-200-after-port-restore.png)

## 11. Troubleshooting Results

| Test | Result |
|---|---|
| Initial Nginx configuration | Listening on port 80 |
| Alternate configuration | Listening on port 8080 |
| Connection test on port 80 | Connection refused |
| HTTP test on port 8080 | HTTP 200 OK |
| Original configuration restored | Port 80 |
| Final local HTTP test | HTTP 200 OK |
| Final external HTTP test | Successful |

## 12. Technical Skills Demonstrated

- Linux service management using systemctl.
- Nginx configuration inspection and modification.
- TCP listening-port verification using ss.
- Configuration validation using nginx -t.
- HTTP connectivity testing using curl.
- Troubleshooting port mismatches.
- Identifying the difference between service status and network accessibility.
- Validating service recovery after configuration changes.

## 13. Key Takeaways

1. A running service does not automatically mean it is accessible on the expected port.
2. The client and server must use matching port configurations.
3. The `ss` command helps identify which ports applications are listening on.
4. The `curl` command helps verify HTTP connectivity and application responses.
5. Configuration changes should be tested before restarting services.
6. Final verification should confirm both service status and network accessibility.

**Conclusion:** The wrong-port configuration was successfully identified and corrected. Nginx was restored to port 80, and both local and external HTTP tests confirmed successful connectivity.