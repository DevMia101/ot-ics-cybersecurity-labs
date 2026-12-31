# OT Lab 02: Modbus/TCP Packet Analysis in Wireshark

## Objective
Inspect real Industrial Control System (ICS) network traffic (`ModbusTCP.pcap`) using Wireshark to distinguish harmless monitoring (`Read`) traffic from high-risk physical state changes (`Write` commands) over unencrypted Modbus/TCP (Port 502).

## Display Filters Used
- `modbus` — Show all Modbus/TCP application traffic.
- `mbtcp && modbus.func_code >= 5` — Isolate **Write** commands (Function Codes 5, 6, 15, 16) by filtering out routine Read traffic (Function Codes 1–4).

## Key Findings (Packet 28 Analysis)
- **Master / HMI (Source):** `141.81.0.10` (Schneider Electric / HP Workstation)
- **Slave / PLC (Destination):** `141.81.0.26` (plus `.24`, `.44`, `.46`, `.64`, `.66`)
- **Transport:** TCP Destination Port `502` (cleartext, no authentication)
- **Command Identified:** `Func: 15: Write Multiple Coils` (bulk ON/OFF actuation command)

## Security Takeaway
Because Modbus/TCP lacks built-in encryption and authentication, any compromised device with a network path to TCP port 502 can issue unauthorized `Write` commands (like Function Code 15) directly to PLCs—making strict IT/OT segmentation (Purdue Level 3.5 IDMZ) and industrial firewalls essential.
