# CCNA Level 2 — DHCP and EtherChannel Lab

![Status](https://img.shields.io/badge/status-verified-brightgreen)
![Tested](https://img.shields.io/badge/tested-2026--12--01-brightgreen)
![Platform](https://img.shields.io/badge/platform-Cisco%20IOS-blue)

Cisco configuration files for a CCNA lab featuring DHCP, VLAN segmentation, Router-on-a-Stick routing, EtherChannel, Spanning Tree protections, and Switch Virtual Interfaces (SVIs).

## Topology

- Two Cisco switches
  - Layer 2 access switch
  - Multilayer switch
- One Cisco router
- Two VLANs
- Two-cable EtherChannel between switches

## Features

- Segmented VLANs
- VLAN management interfaces using SVIs
- Router-on-a-Stick inter-VLAN routing
- DHCPv4 pools for each VLAN
- EtherChannel with physical link redundancy
- Spanning Tree protection
- K9 cryptographic configuration support

## Tested Environment

Configurations are designed for Cisco network appliances running **K9 cryptography**.

Verify the IOS/K9 feature set before using the configuration:

```text
show version
```

Tested and verified on **December 1, 2026**.

## Requirements

- Cisco IOS K9-capable appliances
- Cisco CLI access
- Console or network access
- One of the following terminal programs:
  - PuTTY
  - Tera Term
  - MobaXTerm
- A serial console cable, if connecting through the console port

## Usage

1. Connect to the appliance through the console port or network.
2. Enter privileged EXEC mode:

```text
enable
```

3. Enter global configuration mode:

```text
configure terminal
```

4. Review the configuration files in this repository.
5. Apply the commands appropriate for the target appliance.
6. Save the configuration:

```text
copy running-config startup-config
```

## Validation

Useful verification commands include:

```text
show ip interface brief
show vlan brief
show interfaces trunk
show etherchannel summary
show spanning-tree
show ip dhcp pool
show ip route
```

## Security

Do not publish passwords, community strings, private keys, or other sensitive information. Replace example credentials before deploying configurations in a production environment.

## License

Licensed under the MIT License

## Acknowledgments

Created as a CCNA laboratory project for Fanshawe College.
