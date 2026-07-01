# Project 3: Red Team Lab for Kerberos Attack Chain Simulation

## Overview

This project was developed for the **Project 3** class at **Hanoi University of Science and Technology (HUST)**.  
The project focuses on building a virtualized Red Team lab that simulates a realistic attack chain against an enterprise-style Windows Active Directory environment.

The main idea is to demonstrate how an attacker can start from a public-facing web service, gain an initial foothold, pivot into the internal network, abuse weak Active Directory configurations, and eventually escalate privileges within the domain.

## Project Context

Modern enterprise networks often expose services such as web servers, file servers, or internal applications to support business operations. If these services are vulnerable or poorly configured, they can become the initial entry point for attackers.

This project models that scenario in a controlled lab environment. The lab is fully virtualized and isolated, ensuring that all techniques are used only for academic, research, and training purposes.

## Lab Architecture

The environment is designed to resemble a simplified enterprise network with three main zones:

- **External Network**: contains the attacker machine.
- **DMZ**: hosts the public-facing web server.
- **Internal Network**: contains the Active Directory domain, Domain Controller, and user workstation.

Main components include:

- **Attacker Machine**: a Linux-based penetration testing machine.
- **Router/Gateway**: connects and routes traffic between network zones.
- **Web Server in DMZ**: provides a public HTTP file-sharing service and acts as the initial foothold.
- **Active Directory Domain**: provides centralized authentication and domain management.
- **User Workstation**: represents an internal domain user machine used in the lateral movement stage.

## Attack Chain Summary

The simulated attack chain follows a Red Team workflow:

1. **Initial Access**  
   The attacker scans the public web server and identifies a vulnerable HFS Rejetto 2.3m service affected by CVE-2024-23692.

2. **Foothold and Pivot**  
   After exploiting the web service, the attacker gains access to the DMZ server and uses it as a pivot point toward the internal network.

3. **Internal Phishing and Lateral Movement**  
   The attacker abuses an exposed SMB share and plants a malicious shortcut file, leading to code execution on an internal user workstation.

4. **Active Directory Enumeration**  
   Tools such as SharpHound and BloodHound are used to analyze domain relationships and identify privilege escalation paths.

5. **Privilege Escalation with RBCD**  
   The attacker abuses GenericWrite permissions and Resource-Based Constrained Delegation to impersonate a privileged user and gain higher access.

6. **Domain Compromise Demonstration**  
   The project demonstrates how weak segmentation, exposed internal resources, and misconfigured Active Directory permissions can lead to full domain compromise.

## Key Techniques Covered

- Network segmentation: External, DMZ, and Internal zones
- Remote Code Execution exploitation
- SMB share abuse
- Internal phishing through shortcut files
- Pivoting with proxy tools
- Active Directory enumeration
- BloodHound attack path analysis
- Kerberos ticket abuse
- Resource-Based Constrained Delegation
- Privilege escalation in a Windows domain

## Results

The project successfully demonstrates a complete attack path from an external-facing vulnerable web service to privilege escalation inside an Active Directory domain. It shows that a single weak public service, when combined with poor internal access control and AD misconfiguration, can become a path to domain-level compromise.

## Limitations

The lab is intentionally simplified for academic purposes. It does not fully include enterprise-grade defensive systems such as EDR, SIEM, advanced logging, or full Windows hardening policies. Some advanced Active Directory attack techniques, such as Golden Ticket, DCShadow, and long-term persistence, are outside the project scope.

## Future Improvements

Possible extensions include:

- Adding Blue Team monitoring and detection scenarios.
- Expanding the lab with more users, Organizational Units, and Group Policies.
- Implementing stronger logging and Kerberos auditing.
- Comparing attack success before and after Active Directory hardening.
- Adding more advanced post-compromise and persistence scenarios.

## Disclaimer

This project was created strictly for educational purposes in an isolated lab environment.  
The techniques described are intended only for authorized security research, defensive learning, and academic demonstration.
