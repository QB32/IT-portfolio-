
# IT Support & Systems Administration Portfolio

Welcome to my IT portfolio.

This repository showcases hands-on projects completed in virtual lab environments and enterprise-style scenarios focused on technical support, Windows administration, Active Directory, networking, and security. Each project includes documentation, screenshots, configuration steps, validation testing, and lessons learned.

My goal is to build practical experience that mirrors real-world IT operations while developing skills used by Help Desk Technicians, Desktop Support Specialists, Systems Administrators, and Network Support professionals.

## Skills Demonstrated

- Help Desk & Ticket Management
- Windows Workstation Administration
- Active Directory User & Computer Management
- Group Policy Reporting
- PowerShell Administration
- Network Troubleshooting
- DHCP & DNS Management
- Wireless Network Administration
- Firewall Configuration
- NAT & Port Forwarding
- VPN Configuration
- Endpoint Security
- Security Group Administration
- Logon Script Deployment
- Documentation & Technical Reporting

## Projects

### Project 01 – Help Desk Ticket Resolution
Performed ticket triage, prioritization, assignment, troubleshooting, documentation, and incident closure using a simulated enterprise ticketing system.

### Project 02 – Windows Workstation Administration
Configured Windows systems, managed services, deployed endpoint security software, configured networking, implemented VPN connectivity, and performed workstation optimization.

### Project 03 – Active Directory User, Computer, and Group Administration
Created and managed user accounts, domain-joined systems, administered security groups, deployed logon scripts, managed organizational units, and generated Group Policy reports.

### Project 04 – SOHO Router Security & Network Administration
Configured DHCP reservations, wireless networks, WPA3 security, guest network segmentation, firewall policies, HTTPS administration, NAT settings, and port forwarding while validating connectivity and service availability.

## Career Focus

I am actively pursuing opportunities in:

- Help Desk Technician
- IT Support Specialist
- Desktop Support Technician
- Systems Support Technician
- Junior Systems Administrator
- Junior Network Support Technician

## Certifications & Experience

This portfolio complements my technical certifications, internship experience, and exposure to enterprise IT tools by providing documented, hands-on examples of administrative, troubleshooting, networking, and security tasks.
# Project 01 - Help Desk Ticket Resolution

## Objective

Demonstrate the complete lifecycle of a help desk ticket, including ticket review, prioritization, assignment, troubleshooting, resolution, documentation, and closure using a simulated enterprise ticketing system.

## Scenario

The objective of this project was to manage support tickets through a structured help desk process while applying troubleshooting techniques and documenting resolutions. Tasks included prioritizing incidents, assigning tickets to appropriate support personnel, researching solutions through a knowledge base, resolving user issues, and documenting corrective actions.

## Technologies Used

- osTicket
- Windows Administration Tools
- Help Desk Ticketing Systems
- Knowledge Base Documentation

## Skills Demonstrated

- Incident Management
- Ticket Prioritization
- Ticket Assignment
- Troubleshooting Methodology
- End User Support
- Knowledge Base Utilization
- Resolution Documentation
- Ticket Closure Procedures

## Project Workflow

### 1. Review Incoming Tickets
Support requests were reviewed and assessed based on urgency and business impact.

### 2. Prioritize and Route Incidents
Tickets were assigned priority levels and routed to appropriate support teams.

### 3. Research Solutions
Knowledge base documentation was utilized to identify appropriate remediation procedures.

### 4. Resolve User Issue
Administrative actions were performed to restore access and recover user data.

### 5. Validate Resolution
The issue was verified to ensure the corrective actions successfully resolved the problem.

### 6. Document and Close Ticket
Resolution notes were documented and the incident was formally closed.

## Outcome

Successfully managed and resolved support incidents while following structured help desk processes commonly used in enterprise IT environments.

<img width="774" height="449" alt="1" src="https://github.com/user-attachments/assets/e4d6f195-b7cd-4b64-a378-980273aac431" />


### Step 1: Open Ticket Queue
<img width="1706" height="952" alt="2" src="https://github.com/user-attachments/assets/df8f4d13-794d-4c76-b76f-82eab57a9ea8" />

### Step2: Review Ticket Priority

<img width="809" height="448" alt="3" src="https://github.com/user-attachments/assets/04291c8a-0ee4-4ac6-bb49-0178079943b7" />

### Step 3: Update Ticket Priority

<img width="1593" height="895" alt="4" src="https://github.com/user-attachments/assets/b44e0261-aa40-4bff-8007-5dcd2534061c" />
### Step 4: Assign Ticket to Level 1 Support

<img width="1594" height="897" alt="5" src="https://github.com/user-attachments/assets/743c75f0-64f9-439c-91b5-adb4232f9ba1" />

### Step 5: Assign Ticket to Agent

<img width="812" height="457" alt="6" src="https://github.com/user-attachments/assets/cea9df2c-e4ba-435d-ba02-3d12efbb8605" />

### Step 6: Knowledge Base Research

<img width="810" height="454" alt="9" src="https://github.com/user-attachments/assets/fb6368f0-b62b-4b97-ad27-918585ae7f54" />

### Step 7: Restore Deleted File
<img width="804" height="451" alt="8" src="https://github.com/user-attachments/assets/6676a3bf-bdaa-448d-aa55-06caceb6f06f" />

### Step 8: Resolve and Close Ticket

# Project 02 – Windows Workstation Administration

## Objective

Configure, secure, and optimize a Windows workstation while performing administrative tasks commonly assigned to Desktop Support Technicians and Junior System Administrators.

---

# Technologies Used

- Windows Server 2022
- Windows PowerShell
- Device Manager
- Services Console
- Local Security Policy
- Wazuh Endpoint Security
- Windows VPN Client
- TCP/IP Networking

---

# Skills Demonstrated

- Windows Administration
- Workstation Provisioning
- Network Configuration
- DNS Administration
- PowerShell
- Device Management
- Service Management
- Security Policy Configuration
- Endpoint Security Deployment
- VPN Configuration
- Certificate Management
- Workstation Optimization
- Troubleshooting and Validation

---

# Project Walkthrough

## Step 1: Review System Information

Reviewed workstation specifications including operating system, processor, memory, and architecture before beginning administrative tasks.

<img width="852" height="471" alt="system information" src="https://github.com/user-attachments/assets/8a0ac223-94ff-43ab-82ee-03eb7ef5778a" />


---

## Step 2: Review Workstation Configuration Request

Reviewed business requirements to determine workstation naming conventions, network settings, and configuration objectives.

<img width="857" height="467" alt="hr work order" src="https://github.com/user-attachments/assets/a6f7e12f-e30c-4b7e-96b4-72e68e0ddcd3" />


---

## Step 3: Rename Workstation

Renamed the workstation according to organizational naming standards.

<img width="834" height="476" alt="rename PC" src="https://github.com/user-attachments/assets/48079937-cd9d-4105-915a-820148f84639" />


---

## Step 4: Configure Static Network Settings

Configured:
- Static IPv4 Address
- Subnet Mask
- Default Gateway
- DNS Server

<img width="836" height="470" alt="Static IP   DNS" src="https://github.com/user-attachments/assets/953b7b51-5b53-4624-a089-b3f6149a5204" />


---

## Step 5: Verify Network Configuration

Validated IP configuration using PowerShell to confirm proper network settings.

<img width="840" height="468" alt="Powrshell verification" src="https://github.com/user-attachments/assets/a47ee98f-8e47-4886-8ce2-e1262b050336" />


---

## Step 6: Verify Device Drivers

Reviewed Device Manager to verify network adapter functionality and driver configuration.

<img width="823" height="477" alt="Device Manager" src="https://github.com/user-attachments/assets/08d8cece-cf9b-4ae3-8c8e-bf690fa1e896" />


---

## Step 7: Manage Windows Services

Reviewed and managed critical Windows services to confirm system functionality.

<img width="836" height="475" alt="windows update service" src="https://github.com/user-attachments/assets/d813c2b4-489d-4c90-a70d-e117f238d1a0" />


---

## Step 8: Configure Local Security Policies

Modified workstation security settings using Local Security Policy.

<img width="825" height="471" alt="Local security policy" src="https://github.com/user-attachments/assets/6ea51f07-2ec8-4797-94bf-23088a84e00f" />


---

## Step 9: Deploy Endpoint Security

Installed and verified the Wazuh security agent to improve endpoint monitoring and protection.

<img width="819" height="466" alt="wazuh agent installation" src="https://github.com/user-attachments/assets/17a4df5c-12af-41cb-a03e-0afd63d54396" />


---

## Step 10: Review VPN Configuration Requirements

Reviewed support ticket requirements for secure remote access configuration.

<img width="833" height="475" alt="VPN TICKET" src="https://github.com/user-attachments/assets/a8bb74ae-1b20-47f5-9512-c06c7a9baf7e" />


---

## Step 11: Configure Trusted Certificate Authority

Installed and verified the required Root Certificate Authority to establish trust for VPN connectivity.

<img width="838" height="474" alt="certificate import success" src="https://github.com/user-attachments/assets/b1463fbf-7f92-4a23-be3a-c434247da5c6" />


---

## Step 12: Configure VPN Connection

Configured an IKEv2 VPN connection for secure enterprise connectivity.

<img width="842" height="472" alt="vpn configuration" src="https://github.com/user-attachments/assets/27ba0159-9f9a-47e5-94fc-3ac7beaf736a" />


---

## Step 13: Verify Remote Connectivity

Verified successful VPN connectivity to the enterprise environment.

<img width="841" height="472" alt="vpn connected" src="https://github.com/user-attachments/assets/2fa71f49-e3e0-48c3-ad91-c5e937fab340" />


---

## Step 14: Create Custom Power Plan

Created a custom Home Server power profile based on the High Performance plan.

<img width="845" height="468" alt="home serrver plan active" src="https://github.com/user-attachments/assets/ffb94129-1810-4a79-82d2-183bf10ddcd7" />


---

## Step 15: Verify Power Plan Configuration

Confirmed that the custom power configuration was successfully applied.

<img width="845" height="468" alt="home serrver plan active" src="https://github.com/user-attachments/assets/618dfa97-7686-4ab9-9b21-946d0731e094" />


---

# Outcome

Successfully provisioned and secured a Windows workstation while configuring networking, security, remote access, endpoint protection, and power management settings.

This project demonstrates practical experience performing workstation administration tasks commonly assigned to Desktop Support Technicians, Systems Support Technicians, IT Support Specialists, and Junior System Administrators.

# Project 03 – Active Directory User, Computer, and Group Administration

## Objective

Perform common Active Directory administration tasks including computer account management, domain joining, user provisioning, security group administration, logon script deployment, and Group Policy reporting.

---

# Technologies Used

- Windows Server 2022
- Active Directory Users and Computers
- Group Policy Reporting
- GPResult
- Organizational Units (OUs)
- Security Groups
- Windows Domain Services

---

# Skills Demonstrated

- Active Directory Administration
- Domain Join Operations
- User Provisioning
- Computer Account Management
- Organizational Unit Management
- Security Group Administration
- Password Policy Configuration
- Logon Script Deployment
- Group Policy Reporting
- Enterprise Identity Management

---

# Project Walkthrough

## Step 1: Review Active Directory Environment

Reviewed the Active Directory structure including organizational units, users, computers, and security groups.

<img width="846" height="469" alt="Active-Directory-Users-And-Computers png" src="https://github.com/user-attachments/assets/1006d913-198d-416d-a729-34b54990443a" />


---

## Step 2: Review Security Group Configuration

Reviewed existing security groups and access control structures.

<img width="850" height="470" alt="Security-Group-Administration png" src="https://github.com/user-attachments/assets/6a2aecf0-ab5b-4b28-a2a2-baffe9eccc92" />


---

## Step 3: Review Domain Join Request

Reviewed requirements to join a workstation to the Active Directory environment.

<img width="846" height="469" alt="Domain-Join-Request png" src="https://github.com/user-attachments/assets/22784990-35e1-49b9-a631-2ef55fc92a6c" />


---

## Step 4: Join Workstation to Domain

Configured workstation settings to join the system to the Active Directory domain.

<img width="846" height="470" alt="Configure-Domain-Join png" src="https://github.com/user-attachments/assets/fe2756f0-28f8-430e-81d8-9a5077f1a60e" />


---

## Step 5: Verify Domain Join Success

Confirmed successful workstation enrollment into the domain.

<img width="850" height="469" alt="Domain-Join-Success png" src="https://github.com/user-attachments/assets/5927c42a-d811-4adb-af70-0de7b23d51e5" />


---

## Step 6: Move Computer to Correct Organizational Unit

Moved the workstation object into the appropriate Organizational Unit.

<img width="836" height="468" alt="Move-Computer-To-Clients-OU png" src="https://github.com/user-attachments/assets/ab18bf3f-c323-48c5-9fa5-95e9b043eeb2" />


---

## Step 7: Verify Organizational Unit Placement

Confirmed workstation placement within the correct OU.

<img width="855" height="471" alt="Verify-Computer-In-Clients-OU png" src="https://github.com/user-attachments/assets/7352fc21-80e1-45d9-a30b-eab357fc4119" />


---

## Step 8: Review User Provisioning Request

Reviewed account creation requirements for a new domain user.

<img width="838" height="469" alt="User-Account-Creation-Request png" src="https://github.com/user-attachments/assets/3c589ce0-79a5-40d7-a413-d720f3cd5153" />


---

## Step 9: Create Domain User Account

Created a new Active Directory user account.

<img width="839" height="469" alt="Create-Domain-User-Account png" src="https://github.com/user-attachments/assets/7d3250e6-e32a-438b-8bb7-7eba28a70c7c" />


---

## Step 10: Configure Account Settings

Configured account policies and password settings.

<img width="849" height="471" alt="Configure-Password-Policy png" src="https://github.com/user-attachments/assets/5bbfefec-757b-46de-8a36-5428f3d476ae" />


---

## Step 11: Assign User to Security Group

Added the new user to the required security group.

<img width="833" height="466" alt="Assign-HR-Security-Group png" src="https://github.com/user-attachments/assets/eb230ad8-306d-419e-9d93-5fa413c5ab11" />


---

## Step 12: Verify Group Membership

Confirmed successful security group membership.

<img width="855" height="471" alt="Verify-Security-Group-Membership png" src="https://github.com/user-attachments/assets/ead97b83-1bc8-43b1-a965-de1a2dbda4e1" />


---

## Step 13: Deploy Logon Script

Assigned a logon script to users within the Active Directory environment.

<img width="825" height="470" alt="Assign-Logon-Script-To-Users png" src="https://github.com/user-attachments/assets/128d0e96-65eb-48e4-a770-c5fe9315c803" />


---

## Step 14: Verify Logon Script Execution

Verified successful deployment of the user environment shortcut.

<img width="857" height="467" alt="Verify-Help-Desk-Shortcut-Deployment png (" src="https://github.com/user-attachments/assets/e6b5812a-2427-419d-9a21-0b3a1816f7ae" />


---

## Step 15: Generate Group Policy Report

Generated a Group Policy Results report using GPResult for administrative analysis.

<img width="851" height="469" alt="Generate-Group-Policy-Report png" src="https://github.com/user-attachments/assets/5b45663f-362b-458b-85ec-621edec9fe3a" />


---

# Outcome

Successfully performed end-to-end Active Directory administration tasks including workstation domain integration, computer account management, user provisioning, security group assignment, logon script deployment, and Group Policy reporting.

This project demonstrates practical experience performing common responsibilities assigned to Desktop Support Technicians, Systems Support Technicians, IT Administrators, and Junior System Administrators.

# Project 04 – SOHO Router Security and Network Administration

## Objective

Configure and secure a Small Office/Home Office (SOHO) network by implementing network security controls, wireless networking, DHCP services, guest network segmentation, and service publishing through port forwarding.

---

# Technologies Used

- OpenWrt
- Windows PowerShell
- Linux Command Line
- DHCP
- DNS
- TCP/IP
- NAT
- Firewall Services
- WPA3 Wireless Security

---

# Skills Demonstrated

- Network Administration
- Router Configuration
- DHCP Management
- Wireless Networking
- WPA3 Security
- Firewall Administration
- NAT Configuration
- Network Segmentation
- Port Forwarding
- Network Troubleshooting
- Service Validation
- Linux Networking

---

# Project Walkthrough

## Step 1: Renew DHCP Lease

Renewed the workstation network configuration using DHCP.

<img width="859" height="478" alt="Renew-DHCP-Lease png" src="https://github.com/user-attachments/assets/98184282-ccab-4f25-a4be-430a86d055f0" />


---

## Step 2: Verify IP Configuration

Validated IP configuration and confirmed successful network connectivity.

<img width="857" height="475" alt="Verify-IP-Configuration png" src="https://github.com/user-attachments/assets/7dbb0be9-e1a8-40a6-8bfc-7ab0369de12e" />


---

## Step 3: Secure Router Administration

Configured administrative credentials to protect router management access.

<img width="849" height="472" alt="Configure-Router-Administrator-Password png" src="https://github.com/user-attachments/assets/194073e0-c529-4081-a256-5bc858f839eb" />


---

## Step 4: Configure Firewall Policies

Reviewed and configured firewall settings to improve network security.

<img width="858" height="475" alt="Configure-Firewall-Zones png" src="https://github.com/user-attachments/assets/fa9e523f-4e08-4f79-9452-799b88a3a32a" />


---

## Step 5: Configure NAT and Network Zones

Configured network segmentation between LAN, WAN, and Guest networks.

**Screenshot:** `05-Configure-NAT-And-Network-Zones.png`<img width="843" height="471" alt="Configure-NAT-And-Network-Zones png" src="https://github.com/user-attachments/assets/05d4de2b-a317-4d77-99ed-393930669002" />


---

## Step 6: Secure Router Management with HTTPS

Configured encrypted management access for secure administration.

**Screenshot:** `06-Secure-Router-With-HTTPS.png`<img width="860" height="471" alt="Secure-Router-With-HTTPS png" src="https://github.com/user-attachments/assets/1dd94eb1-e5c4-4d77-aff3-f6c0be441558" />


---

## Step 7: Create Home Wireless Network

Configured a primary wireless network for internal users.

<img width="858" height="471" alt="Create-Home-Wireless-Network png" src="https://github.com/user-attachments/assets/0a101853-a00b-4bc8-8279-bb1886211b34" />


---

## Step 8: Assign Wireless Network to LAN

Mapped the wireless network to the internal LAN infrastructure.

<img width="875" height="475" alt="Assign-Wireless-Network-To-LAN png" src="https://github.com/user-attachments/assets/bd5656cc-8929-4f5d-bd00-81bfb2f438c6" />


---

## Step 9: Configure WPA3 Wireless Security

Implemented WPA3 wireless encryption to secure network access.

**Screenshot:** `09-Configure-WPA3-Wireless-Security.png`<img width="855" height="474" alt="Configure-WPA3-Wireless-Security png" src="https://github.com/user-attachments/assets/96ae0c55-b694-409e-a606-aff4cb131b42" />


---

## Step 10: Validate Wireless Authentication

Verified secure wireless authentication using configured credentials.

<img width="849" height="473" alt="Validate-WPA3-Wireless-Authentication png" src="https://github.com/user-attachments/assets/c5ef96c4-a3db-4162-a99a-d03b24150a28" />


---

## Step 11: Create Guest Wireless Network

Configured a dedicated guest wireless network.

<img width="857" height="471" alt="Create-Guest-Wireless-Network png" src="https://github.com/user-attachments/assets/6a4d34e7-5d60-4d54-9dd3-5bfb5c5b2837" />


---

## Step 12: Configure Guest Network Segmentation

Assigned the guest wireless network to its own isolated security zone.

<img width="852" height="470" alt="Assign-Guest-Network-Zone png" src="https://github.com/user-attachments/assets/5b37503f-f0df-43f2-b449-28fba0394a6e" />


---

## Step 13: Configure Static DHCP Reservation

Created a permanent IP reservation for a network device.

<img width="842" height="474" alt="Configure-Static-DHCP-Reservation png" src="https://github.com/user-attachments/assets/c1884810-0947-4190-ba5f-e959dda8b072" />


---

## Step 14: Publish Internal Service

Configured a port forwarding rule to provide controlled external access to an internal web service.

<img width="864" height="467" alt="Create-Port-Forward-Rule png" src="https://github.com/user-attachments/assets/29322e95-fa8e-47f2-8e91-9480647a64a3" />


---

## Step 15: Verify Service Availability

Validated successful access to the published service through the configured port forwarding rule.

**Screenshot:** `15-Verify-Published-Web-Service.png`<img width="856" height="469" alt="Verify-Published-Web-Service png" src="https://github.com/user-attachments/assets/55c55891-701c-4be2-8015-a150550514f8" />


---

# Outcome

Successfully deployed and secured a SOHO network environment while configuring wireless networking, network segmentation, DHCP reservations, firewall policies, NAT services, and public service publishing.

This project demonstrates practical networking and security skills commonly used by Network Support Technicians, Desktop Support Technicians, Systems Support Technicians, and Junior System Administrators.
- 
## Thank You For Taking Time To View!
- **Email:** booneqadir@gmail.com  
- **Phone:** 206-305-6114  
- **LinkedIn:** www.linkedin.com/in/qadir-boone-5719542b9




