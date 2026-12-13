# My First LAN Lab

A guided beginner lab in the NetCLI simulator: two PCs connected through one switch.

## Topology

PC1 ---- SW1 ---- PC2

## Addressing

- PC1: 192.168.10.10 / 255.255.255.0
- PC2: 192.168.10.20 / 255.255.255.0
- No default gateway (both PCs are on the same network)

## Steps

1. Added one switch and two PCs.
2. Cabled each PC to the switch.
3. Set the IP address and subnet mask on each PC.
4. Ran `ping 192.168.10.20` from PC1.

## Result

Sent = 4, Received = 4, Lost = 0 (0% loss)

## What I learned

- A switch connects devices within one network.
- A router connects different networks.
- `ping` tests whether two devices can reach each other.