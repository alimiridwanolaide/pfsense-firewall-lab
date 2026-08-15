# pfSense Firewall & Network Segmentation Lab

## Overview

This project demonstrates the configuration and testing of a pfSense firewall in a virtualized cybersecurity home lab.

The lab uses pfSense, Kali Linux, Windows 10, and VirtualBox to demonstrate network segmentation, IPv4 routing, firewall rule configuration, ICMP filtering, and firewall log analysis.

The main objective was to place Kali Linux and Windows 10 on separate networks and use pfSense to control traffic between them.

---

## Lab Objectives

* Configure pfSense as a virtual firewall
* Configure WAN, LAN, and OPT1 interfaces
* Create separate networks for Kali Linux and Windows 10
* Configure routing between the networks
* Configure pfSense firewall rules
* Allow and block ICMP traffic
* Verify firewall behavior using packet tests
* Analyze blocked traffic using pfSense firewall logs
* Troubleshoot network routing and connectivity

---

## Lab Environment

| Component                | Configuration    |
| ------------------------ | ---------------- |
| Hypervisor               | VirtualBox       |
| Firewall                 | pfSense          |
| Security Testing Machine | Kali Linux       |
| Client Machine           | Windows 10       |
| pfSense WAN              | NAT              |
| pfSense LAN              | 192.168.56.2/24  |
| pfSense OPT1             | 192.168.20.1/24  |
| Windows 10               | 192.168.56.10/24 |
| Kali Linux               | 192.168.20.10/24 |

---

## Network Topology

```text
                         Internet
                            |
                           NAT
                            |
                     +-------------+
                     |   pfSense   |
                     |  Firewall   |
                     +-------------+
                       /         \
                      /           \
             LAN 192.168.56.0/24  OPT1 192.168.20.0/24
                    |                    |
                    |                    |
             Windows 10               Kali Linux
             192.168.56.10            192.168.20.10
```

Traffic between Kali Linux and Windows 10 is routed through pfSense because they are located on different IP networks.

---

## 1. pfSense Configuration

The pfSense virtual machine was configured with three network interfaces:

* **WAN:** NAT
* **LAN:** VirtualBox Host-Only Adapter
* **OPT1:** VirtualBox Internal Network

### LAN

```text
IP Address: 192.168.56.2/24
```

### OPT1

```text
IP Address: 192.168.20.1/24
```

OPT1 was created as an isolated lab network for Kali Linux.

![pfSense Console](screenshots/01-pfsense-console.png)

![pfSense Dashboard](screenshots/02-pfsense-dashboard.png)

![OPT1 Lab Configuration](screenshots/03-opt1-lab-configuration.png)

---

## 2. Kali Linux Configuration

Kali Linux uses two network interfaces:

```text
eth0 → NAT → Internet
eth1 → Internal Network → pfSense OPT1
```

The lab interface was configured as:

```text
192.168.20.10/24
```

Traffic destined for the Windows network was routed through the pfSense OPT1 gateway:

```text
192.168.20.1
```

The routing path was verified with:

```bash
ip route get 192.168.56.10
```

Result:

```text
192.168.56.10 via 192.168.20.1 dev eth1 src 192.168.20.10
```

This confirmed that Windows-bound traffic was being sent through pfSense.

---

## 3. Connectivity Testing

The first test verified connectivity between Kali Linux and the pfSense OPT1 interface.

```bash
ping -c 4 192.168.20.1
```

The test was successful.

![Kali Ping to pfSense](screenshots/05-kali-ping-to-pfsense.png)

This confirmed that the Kali OPT1 interface and pfSense OPT1 interface were communicating correctly.

---

## 4. Firewall Rule Configuration

An initial **Pass** rule was created on OPT1 to allow lab traffic.

![OPT1 Firewall Rule](screenshots/04-opt1-firewall-rule.png)

After confirming connectivity, a firewall rule was created to block ICMP traffic from Kali Linux to Windows 10.

### Block Rule

```text
Action:      Block
Protocol:    ICMP
ICMP Type:   Any
Source:      192.168.20.10/32
Destination: 192.168.56.10/32
```

The rule was designed to block ICMP traffic specifically between the Kali and Windows hosts.

![Firewall Block Rule](screenshots/06-firewall-block-rule.png)

---

## 5. ICMP Blocking Test

Before enabling the block rule, Kali successfully communicated with Windows.

After enabling the firewall rule, Kali attempted:

```bash
ping -c 4 192.168.56.10
```

The traffic was blocked.

![Blocked ICMP Request](screenshots/07-blocked-icmp-request.png)

The ping resulted in:

```text
4 packets transmitted, 0 received, 100% packet loss
```

This confirmed that the pfSense firewall rule was successfully preventing the ICMP traffic.

---

## 6. Allow vs Block Verification

The firewall rule was temporarily disabled to verify that the underlying network connectivity was still functional.

The ICMP test succeeded:

```text
4 packets transmitted, 4 received, 0% packet loss
```

![Allowed ICMP Test](screenshots/08-allowed-icmp-test.png)

The block rule was then re-enabled and the ICMP test failed again.

![Block Confirmation](screenshots/10-block-confirmation.png)

This demonstrated that the connectivity problem was caused by the firewall policy rather than the network configuration.

---

## 7. Firewall Log Analysis

The pfSense firewall logs were inspected after the block rule was triggered.

The log showed traffic from:

```text
Source:      192.168.20.10
Destination: 192.168.56.10
Protocol:    ICMP
Action:      Block
```

![Firewall Log](screenshots/09-firewall-log.png)

This provided additional evidence that pfSense was actively inspecting and blocking the traffic.

---

## 8. Troubleshooting Performed

During the lab, several networking issues were identified and resolved.

### Same-subnet communication

Initially, Kali and Windows were both configured on the `192.168.56.0/24` network.

Because they were on the same subnet, traffic between them could travel directly without passing through pfSense.

The solution was to separate the systems into different networks.

### Kali routing

Kali initially retained the old `192.168.56.11/24` address on its lab interface.

This caused Kali to treat the Windows network as directly connected.

The old address was removed and a route was configured through pfSense:

```text
192.168.56.0/24 via 192.168.20.1
```

### Windows return route

Windows initially had no default gateway.

The gateway was configured as:

```text
192.168.56.2
```

This allowed Windows to return traffic to the Kali network through pfSense.

---

## Skills Demonstrated

* pfSense administration
* Firewall configuration
* Network segmentation
* IPv4 addressing
* Static routing
* VirtualBox networking
* ICMP analysis
* Firewall rule creation
* Firewall troubleshooting
* Firewall log analysis
* Linux networking
* Windows networking
* Network connectivity testing

---

## Key Takeaways

This lab demonstrated an important firewall concept:

> A firewall can only filter traffic that actually passes through it.

Placing Kali and Windows on the same subnet initially allowed their traffic to bypass pfSense.

By separating the systems into different networks, traffic was forced through pfSense, allowing firewall rules to inspect and control the communication.

The lab also demonstrated the importance of **return routing**. Windows required pfSense as its gateway so responses could travel back to the Kali network.

---

## Future Improvements

Planned improvements for this lab include:

* DHCP configuration on the lab network
* NAT configuration
* DNS filtering
* VLAN segmentation
* Multiple firewall policies
* Web traffic filtering
* IDS/IPS integration
* Network monitoring
* Security event analysis
* Additional Windows and Linux clients

---

## Conclusion

This project successfully demonstrates a basic enterprise-style firewall architecture using pfSense in a virtualized cybersecurity lab.

The project covers network segmentation, routing, firewall policy enforcement, ICMP filtering, troubleshooting, and log verification.

It provides a practical foundation for future projects involving enterprise firewalls, IDS/IPS, SOC monitoring, vulnerability assessment, and network security.
