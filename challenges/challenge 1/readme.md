Challenge 01: VLAN Troubleshooting

Difficulty: Beginner  
Category: Network Switching / VLANs  
Tool: Cisco Packet Tracer

Scenario
A staff workstation reported that it could not communicate with the company's file server.

Initial Symptoms
- Staff PC could ping its default gateway.
- Staff PC could ping the server VLAN gateway.
- Staff PC could not ping the server.

Investigation
Used the Cisco IOS command:

`show vlan brief`

Identified that switch port Fa0/3 was incorrectly assigned to VLAN 10 instead of VLAN 20.

Root Cause
The server was connected to a switch port assigned to the wrong VLAN.

Resolution
Reassigned Fa0/3 to VLAN 20 using:

`switchport access vlan 20`

Verification
Confirmed the correct VLAN assignment and successfully pinged the server from the staff workstation.

Skills Demonstrated
- VLAN segmentation
- Cisco IOS command-line interface
- Switchport configuration
- Network troubleshooting
- ICMP connectivity testing

Evidence
- Before: Incorrect VLAN assignment
- After: Corrected VLAN assignment
