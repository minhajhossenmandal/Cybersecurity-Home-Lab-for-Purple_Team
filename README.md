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
| `Splunk Enterprise` | `SIEM Dashboard` |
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

---

## Project Implementation

### Phase 1: Infrastructure Setup
- Install VirtualBox
  - Download VirtualBox from https://www.virtualbox.org/ and run the installer.
  - Keep the default options. And reboot if prompted.
  - The installation steps are shown below inside the YouTube videos when installing the virtual machines.
- Create a NAT Network
  - Open Network Manager: In the main VirtualBox window, go to File > Tools > Network Manager.
  - Switch tabs: Click on the NAT Networks tab at the top.
  - Add the network: Click the Create (green +) button. VirtualBox will generate a network named NatNetwork.
  - Configure settings: Select the new network and review its properties at the bottom. Enable DHCP by checked the box. Configure according to your requirement.
- Installing the Kali Machine, Windows 11 workstation, Windows & Linux Server inside the VirtualBox.
  - For being time convenience I will not show these machines setups, you can follow the below links to setup these machines indivudually.
  - Kali Machine: https://www.youtube.com/watch?v=3v1zsAMTz5Q
  - Windows 11 Workstation: https://www.youtube.com/watch?v=D6GE4Vu35IQ  (Disabling HyperV is optional)
  - Windows Server: https://www.youtube.com/watch?v=fhX6jC7DrF0
  - Linux Server: https://www.youtube.com/watch?v=V7Bc_YZhUUw

*Important Note: Allocate ram and cores as per your host machine configuration. We don't need to run all VMs simultaneously, only runs those VMs that are required at a time like kali + Metasploitable(which we will download later) for web pen testing. Also remember all the above VMs are the latest versions so they are well patched with almost zero vulnerabilities. If you want to do pen testing, you need to add vulnerabilities manually.*

- Setting up the NAT Network for all the machine
  - Click on a VM then click on the setting > Network > Adapter 1.
  - Click the dropdown menu beside the 'Attached to' and change NAT to NAT Network. (The Name below the 'attached to' will auto select if not click on it and select the network you created before)
  - And do this for every VM. (Remember to add all VMs to the same NAT Network so they can communicate properly)

*We need to setup static IPs for the servers. Because we will use windows server for AD and DNS also for Splunk enterprise we use the Linux server. We need to make sure the IPs will not change ever.*

*Before setting the static IP we need some important details. Open the kali VM go to terminal and run these commands - `ip a`, `ip route`, `resolvectl`. And note down the default gateway, subnet mask and DNS servers IP.*
- Setting static IPs for Linux and Windows servers
  - This videos shows how to set static IP for the Linux server - https://www.youtube.com/watch?v=2fN2Boxz14Q
  - For Windows server follow the steps bellow.
    - Open Control Panel > Network and Internet > Network and Sharing Center > Change adapter settings.
    - Right-click your Ethernet adapter and select Properties.
    - Select Internet Protocol Version 4 (TCP/IPv4) and click Properties.
    - Select 'Use the following IP' address and enter: IP address: 'put your selected IP', Subnet mask: 'add the subnet you note previously', Default gateway: 'add the gateway', Preferred DNS server: 'add the DNS server IP', Alternate DNS server: 8.8.8.8
    - Click ok to save. (to verify open cmd and enter `ipconfig` check the IP to your chosen IP and then enter `ping gateway_ip' see if it is able to ping the gateway)
  
### Phase 2: Vulnerable Environment
- Install Metasploitable
  - First download the compressed Metasploitable 2 archive (~800 MB) from https://sourceforge.net/projects/metasploitable/
  - Extract the ZIP file into its own folder. Inside, you will see files including Metasploitable.vmdk
  - Open VirtualBox and click New.
  - Name the VM (for example, Metasploitable 2).
  - Set Type to Linux and Version to Ubuntu (64-bit) (or Other Linux (64-bit))
  - Allocate memory—at least 1024 MB (1 GB) works fine for basic testing.
  - Under hard disk options, choose Use an existing virtual hard disk file, browse to the extracted Metasploitable.vmdk file, and finish creating the VM.
  - Open the VM's Settings > Network.
  - Set 'Attached to' to NAT Network and select the 'Name' below to your network name.
  - Run the VM.
  - Log in at the prompt using msfadmin for both the username and password.
  - Run ifconfig (or ip a) to check the assigned IP address for scanning and testing.
- DVWA setup
  - The Metasploitable2 comes with pre built DVWA. So we don't need to set up manually.
  - Type `ifconfig` command inside the terminal note the metasploitable2 IP then go to Kali VM browser and type the IP and enter. Below in the screen you will see DVWA option click it and login using username 'admin' and password 'password'.

### Phase 3: SIEM Deployment

### Phase 4: AD and DNS setup

### Phase 5: Basic Attack Simulation and Detection Scenarios

---

## Disclaimer
This project is designed strictly for educational purposes and authorized security testing within an isolated virtual lab environment. All penetration testing activities are performed against intentionally vulnerable systems or systems owned and controlled by the project author.



