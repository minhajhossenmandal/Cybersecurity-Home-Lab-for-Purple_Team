# Cybersecurity-Home-Lab-for-Purple_Team
## Project Overview
A virtualized cybersecurity lab built with Oracle VirtualBox to practice offensive and defensive side of cybersecurity using multiple tools and methodologies. The primary objective is to simulate a small enterprise IT environment and practice offensive security, defensive security, security monitoring, and incident response.

---

## Objectives
- Build a small virtual enterprise network.
- Configure Windows Server and Active Directory.
- Perform controlled penetration testing using Kali Linux.
- Practice vulnerability assessment and web application security testing.
- Investigate security incidents from a SOC analyst perspective.
- Develop practical skills relevant to SOC L1 and penetration testing roles.

---

## Lab Architecture
| Component | Purpose |
| :-- | :-- |
| `Kali Linux` | `Attacking and penetration testing machine` |
| `Windows Server` | `Active Directory, DNS and Windows infrastructure` |
| `Windows 11` | `Enterprise workstation and endpoint monitoring` |
| `Linux Server` | `Splunk Enterprise SIEM` |
| `Metasploitable` | `Intentionally vulnerable testing environment` |
| `Splunk Universal Forwarder` | `Endpoint log collection` |
| `Sysmon` | `Detailed Windows system telemetry` |

---

## Technologies Used
- Virtualization: Oracle VirtualBox
- SIEM: Splunk Enterprise
- Operating Systems: Kali Linux, Windows Server, Windows 11, Linux Server
- Network Analysis: Wireshark
- Endpoint Telemetry: Sysmon
- Security Tools: Nmap, Burp Suite, Metasploit
- Vulnerable Environment: Metasploitable, DVWA
- Directory Services: Active Directory, DNS

---

## Network configuration
To ensure safety the lab uses isolated nat network
- Network Type: NAT Networks
- Network Name: NatNetwork
- Subnet Mask: 255.255.255.0
- Default Gateway: 10.0.2.1

---

## Prerequisites
- Host OS: Windows 10/11
- RAM: Minimum 16 GB
- Free Space: 200 GB

## Project Implementation

### Phase 1: Infrastructure Setup
- Install VirtualBox
  - Download VirtualBox from https://www.virtualbox.org/ and run the installer.
  - Keep the default options. And reboot if prompted.
  - This installation steps shown inside below YouTube videos when installing the virtual machines.
- Create a NAT Network
  - Open Network Manager: In the main VirtualBox window, go to File > Tools > Network Manager.
  - Switch tabs: Click on the NAT Networks tab at the top.
  - Add the network: Click the Create (green +) button. VirtualBox will generate a network named NatNetwork.
  - Configure settings: Select the new network and review its properties at the bottom. Enable DHCP by checked the box. Configure according to your requirement.
- Installing the Kali Machine, Windows 11 workstation, Windows & Linux Server inside the VirtualBox.
  - For being time convenience I will not show these machines setups, you can follow the below links to setup these machines indivudually.
  - Kali Machine: https://www.youtube.com/watch?v=3v1zsAMTz5Q
  - Windows 11 Workstation: https://www.youtube.com/watch?v=D6GE4Vu35IQ  (Disabling HyperV is optional)
  - Windows Server: 




