Challenge 03 – DNS Troubleshooting

Scenario
A staff workstation reported that it could no longer access the company's file server using its hostname. The server was still reachable using its IP address.

The objective was to configure DNS services, intentionally introduce a DNS configuration error, identify the root cause, and restore hostname resolution.

Network Configuration

| Component | Configuration |
|---|---|
| DNS Server | 192.168.20.10 |
| DNS Service | Enabled |
| DNS Record | fileserver.company.local |
| Record Type | A Record |
| Destination IP | 192.168.20.10 |
| Staff PC 1 | 192.168.10.10 |
| Staff PC DNS | 192.168.20.10 |

Initial Setup

Enabled DNS services on the server located at `192.168.20.10`.

Created an A record mapping:

`fileserver.company.local` → `192.168.20.10`

Configured Staff PC 1 to use `192.168.20.10` as its DNS server.

Verified that the workstation could successfully communicate with the server using both its IP address and hostname.

Troubleshooting Scenario

The DNS server address on Staff PC 1 was intentionally changed to an incorrect address:

`192.168.20.99`

Symptoms

- Successful ping to `192.168.20.10`
- Failed hostname resolution for `fileserver.company.local`
- Basic network connectivity remained functional.

Investigation

Used the following commands to investigate the issue:

Test connectivity using the server IP:
```cmd
ping 192.168.20.10
```

Test connectivity using the hostname:
```cmd
ping fileserver.company.local
```

Inspect network configuration:
```cmd
ipconfig /all
```

The results indicated that the workstation could communicate with the server but was configured to use an incorrect DNS server address.

Root Cause

Staff PC 1 was configured to use `192.168.20.99` instead of the correct DNS server address, `192.168.20.10`.

Because DNS was unavailable at the configured address, the workstation could not translate the server's hostname into its corresponding IP address.

Resolution

Corrected the DNS server configuration on Staff PC 1:

- Incorrect DNS: `192.168.20.99`
- Correct DNS: `192.168.20.10`

Repeated the hostname connectivity test and confirmed that DNS resolution was working correctly.

Skills Demonstrated

- DNS configuration and troubleshooting
- IPv4 networking
- DNS A records and hostname resolution
- Windows command-line troubleshooting
- Identifying the difference between DNS failures and network connectivity failures
- Understanding business impact of DNS outages

Key Takeaway

DNS is a critical service in business networks. Even when servers and network infrastructure remain operational, an incorrectly configured or unavailable DNS server can prevent employees from accessing resources by hostname.

Being able to isolate DNS problems from general connectivity issues is an important troubleshooting skill for IT support and cybersecurity professionals.
