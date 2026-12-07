Challenge 02 – Default Gateway Troubleshooting

Difficulty: Beginner  
Category: IP Addressing / Network Connectivity  
Tool: Cisco Packet Tracer

Scenario

An employee reported that their workstation could communicate with other computers in the office but could not access resources located on other network segments.

The workstation had been functioning normally before the connectivity issue occurred.

Network Configuration

| Setting | Configuration |
|---|---|
| IP Address | `192.168.10.10` |
| Subnet Mask | `255.255.255.0` |
| Correct Default Gateway | `192.168.10.1` |
| VLAN | 10 – Staff |

Initial Symptoms

Connectivity tests produced the following results:

| Test | Destination | Result |
|---|---|---|
| Staff PC 2 | `192.168.10.11` | Successful |
| Staff Gateway | `192.168.10.1` | Successful |
| Server | `192.168.20.10` | Failed |

Investigation

Used the following commands to investigate the connectivity issue:

- `ping` – Tested connectivity to local and remote network devices.
- `ipconfig /all` – Inspected the workstation's network configuration.

The `ipconfig /all` output revealed that the workstation had an incorrect default gateway configured:

Incorrect Gateway: `192.168.10.254`

Expected Gateway: `192.168.10.1`

Root Cause

The workstation was configured with an invalid default gateway.

Because the staff workstation and its intended gateway were on the same subnet, the workstation could still communicate with local devices and directly reach the router's LAN interface.

However, communication with devices on other subnets required a valid default gateway. The incorrect configuration prevented the workstation from properly forwarding traffic to remote networks.

Resolution

Corrected the default gateway on Staff PC 1 through the Packet Tracer Desktop IP Configuration utility.

Changed the gateway from:

`192.168.10.254`

To:

`192.168.10.1`

Verification

Repeated the connectivity tests after correcting the configuration.

- Successful communication with Staff PC 2.
- Successful communication with the default gateway.
- Successful communication with the server at `192.168.20.10`.

Connectivity to the remote server was restored.

Skills Demonstrated

- IP addressing and subnetting
- Default gateway configuration
- Local vs. remote network communication
- ICMP connectivity testing
- Windows command-line troubleshooting
- Network troubleshooting and problem isolation

Key Takeaway

Devices communicating within the same subnet can exchange traffic directly without routing through a gateway. Communication with devices on different subnets requires a properly configured default gateway.

Understanding this distinction is essential when diagnosing network connectivity problems.
