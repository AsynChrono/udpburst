# udpburst

An educational Python tool for studying UDP traffic and its effects on network performance in an isolated lab.

## What it is

`udpburst` is a rate-controlled UDP traffic generator built with Scapy. It helps demonstrate how high packet rates and traffic volume can affect network resources.

## What you can study

- **Bandwidth:** Data transferred per second (Mbps).
- **Packet rate:** Packets processed per second (PPS).
- **System load:** CPU and network-processing activity.
- **Packet loss:** Packets that fail to reach their destination.
- **ICMP responses:** How systems report unreachable UDP ports.
- **Defenses:** How filtering and rate limiting affect traffic.

## Safety

Use only in isolated lab environments with systems you own or have explicit authorization to test. Never direct traffic at public, school, or third-party networks.
