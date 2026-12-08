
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


### Open Ticket Queue
<img width="1706" height="952" alt="2" src="https://github.com/user-attachments/assets/df8f4d13-794d-4c76-b76f-82eab57a9ea8" />

### Review Ticket Priority

<img width="809" height="448" alt="3" src="https://github.com/user-attachments/assets/04291c8a-0ee4-4ac6-bb49-0178079943b7" />

### Update Ticket Priority

<img width="1593" height="895" alt="4" src="https://github.com/user-attachments/assets/b44e0261-aa40-4bff-8007-5dcd2534061c" />
### Assign Ticket to Level 1 Support

<img width="1594" height="897" alt="5" src="https://github.com/user-attachments/assets/743c75f0-64f9-439c-91b5-adb4232f9ba1" />

### Assign Ticket to Agent

<img width="812" height="457" alt="6" src="https://github.com/user-attachments/assets/cea9df2c-e4ba-435d-ba02-3d12efbb8605" />

### Knowledge Base Research

<img width="810" height="454" alt="9" src="https://github.com/user-attachments/assets/fb6368f0-b62b-4b97-ad27-918585ae7f54" />

### Restore Deleted File
<img width="804" height="451" alt="8" src="https://github.com/user-attachments/assets/6676a3bf-bdaa-448d-aa55-06caceb6f06f" />

### Resolve and Close Ticket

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

- 
- **Email:** booneqadir@gmail.com  
- **Phone:** 206-305-6114  
- **LinkedIn:** www.linkedin.com/in/qadir-boone-5719542b9




