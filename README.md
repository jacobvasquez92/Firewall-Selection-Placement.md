# Part 2: Firewall Selection and Placement  
By Jacob Vasquez  

The Next Generation Firewall (NGFW) is a response to the need for deeper visibility into network traffic where perimeter security just was not enough.  As applications started behaving differently, the use of non-traditional ports, threats becoming more evasive, and malware hiding in encrypted traffic, it became difficult for traditional firewalls to tell good traffic from bad.  With NGFWs, the full packet is inspected to look at the application, user, and content.  NGFWs centralize control, strengthen edge security, and simplify management of WAN, LAN, and DMZ.  

**Modern NGFWs combine many of the following features:**
- Layer 3 routing and Network Address Translation (NAT)awareness
- Layer 7 inspection
- Stateful inspection and application-level filtering
- Deep packet inspection (DPI)
- Intrusion Prevention System (IPS)
- User and identity 
- TLS/SSL decryption
- Segmentation and zone-based policies
  
## Decision Matrix: Factors in Driving Firewall Selection  

**Security Efficacy:** NGFW capabilities are essential, specifically deep packet inspection, application control, and IPS to actively stop lateral threats, while detecting malware spread and zero-day attacks.  Important is TLS throughput as a factor in preventing bottlenecks and friction for legitimate users during high volumes of encrypted traffic, whether internet or internal.

Furthermore, the quality of threat feed and threat intelligence is key for proactive defense against advanced persistent threats (APT).  Devices must provide Layer 7 protection against OWASP Top 10 attacks against application servers and facilitate migration towards a full Zero Trust Model.  

**Performance:** Maximum throughput was considered when all device security features were enabled.  Devices should reduce user friction and perform at higher speeds than required in each segment.  To accommodate scalability and a high volume of users on the network, the number of concurrent sessions, new connections, and port density and speed were considered.  

**Operational Decisions:** Considered was a balance between single vendor vs. vendor diversity.  The ease of unified vendor management (cost and simplicity) was weighed against the security benefits of defense in diversity.  High Availability (HA) support is a non-negotiable feature: supporting active/active and active/passive modes to eliminate total network outage due to a single point of failure.

## Primary Perimeter Firewall  

### Recommended Model: Fortinet: FortiGate 100F Series 

**Placement:** Replaces original Gateway device and connects the WAN to border of internal network.  

**Reasoning for Choice:** FortiGate was chosen for its proprietary Security Processing Unit (SPU) that delivers industry leading throughput.  The high rate of threat protection throughput means critical security functions run continuously at wire speed with very little performance degradation.  Other important features are support for High Availability, dual power supplies, and large-scale work force, and support for a Zero Trust Model.  

### Key Features: 

*1.* Powered by proprietary SOC4 Security Processing Unit (SPU) delivering industry leading throughput
- 20 Gbps of firewall throughput
- 11.5 Gbps pf IPSec VPN throughput
- Able to scale with future growth
- Reduces bottlenecks  

*2.* Threat protection throughput of 1 Gbps (combined)
- Firewall
- IPS
- Application control
- Malware protection  

*3.* Remote access VPN capacity
- Supports large-scale remote workforce
- Capacity up to 16,000 client-to-gateway IPSec VPN tunnels
- Supports 500 concurrent SSL-VPN users  

*4.* Reduced Complexity
- Integrates multiple security functions such as Firewall, IPS, Application Control, Secure Web Gateway (SWG) into single appliances
- Integrated secure SD-WAN
- Zero-day threat protection through AI-powered inline malware prevention, delivers sub-second protection across all NGFWs  

*5.* Deep SSL inspection with performance  
*6.* Dual built-in AC power supplies to ensure high availability and resilience  
*7.* Unified Threat Management (UTM)  
*8.* High Availability capable    

**Other Devices Considered:** Palo Alto Networks PA-850, Cisco Secure Firewall 1120, SonicWall NSa 2700

## Internal Border Firewall  

### Recommended Model: Palo Alto Networks PA-440  

**Placement:** Between the DMZ and the internal LAN  

**Reasoning for Choice:** Palo Alto App-ID technology identifies and classifies over 4000 applications regardless of port, protocol, or encryption allowing for true Least Privilege enforcement and facilitate migration to Zero Trust micro-segmentation.  

Identity-based segmentation integrates directly with Active Directory (AD), a key segmentation feature that can block a user from traversing the network or between networks regardless of their workstation IP.
  
### Key Features:  

*1.* Zero-trust Segmentation with App-ID  
- Identifies and categorizes all applications, on all ports, all the time, with full Layer 7 inspection
- Identifies the application traversing the network irrespective of port, protocol, evasive techniques or encryption (TLS/SSL) 

*2.* Machine Learning (ML) powered security stops lateral movement
- Inline signatureless attack prevention for file-based attacks through ML embedded in the core
- Identifies and immediately stops never-before-seen malware and phishing attacks moving laterally  

*3.* Uses behavioral analysis to detect IoT devices and make policy recommendations
- Automates policy recommendations, saving time and reducing chance of human error
- Enforces security for user devices anywhere while adapting policies based on user activity
- Consistently authenticated and authorizes users, regardless of location and where user identity stores live  

*4.* Firewall links security policies and logs directly to users and user groups, not just IP addresses
- Provides superior visibility to internal incidents
- Quickly isolate compromised users regardless of their device or location  

*5.* Supports High Availability with active/active and active/passive modes  

**Other Devices Considered:** Quantum Spark 1590, Sophos XGS 116, Cisco Secure Firewall 1010 

## Web Application Firewall  

### Recommended Model: Fortinet FortiWeb 

**Available as:** Appliance, Virtual, SaaS, Cloud, or Container  

**Placement:** Directly in front of Linux/Apache server in DMZ  

**Reasoning for Choice:** Seamless integration with the FortiGate perimeter firewall through the Fortinet Security Fabric.  This will maximize operational efficiency and threat response capabilities.  Minimizing false-positives with AI-based machine learning for WAF tuning.  

### Key Features:  

*1.* Web Application and API Protection
- Using ML, defends applications from known vulnerabilities and from zero-day threats  
- Can scale for future growth
- ML algorithms automatically discover APIs by continuously evaluating application traffic
- Can combine out of the box policies with automatically generated positive security model policy based on organization’s schema specifications to protect against API exploits  

*2.* Bot Mitigation
- Protects against automated bots, web scrapers, crawlers, data harvesting, credential stuffing and other automated attacks
- Blocks malicious bot attacks while reducing legitimate user friction
- FortiWeb’s graphical analysis dashboard quickly identifies attacks and differentiates from good bots and legitimate users  

*3.* PCI DSS 4.0 Compliance
- Designed to support PCI DSS 4.0 compliance, client-side protection addresses key requirements by inventorying, authorizing and monitoring all scripts on payment pages
- In line with 6.4.3 and 11.6.1 mandates
- Client-side protection continuously detects and blocks malicious and unauthorized JavaScript in users’ browsers without impacting performance  

*4.* Fortinet Security Fabric
- FortiWeb integrates with FortiGate and FortiSandbox to extend WAF protections through synchronization and sharing of threat information
- Integrates with leading third-party vulnerability scanners including Acunetix, HP WebInspect, IBM AppScan, ImmuniWeb, and WhiteHat.  

*5.* False Threat Detections
- AI-based ML addresses false positive and negative threat detections without the need to tediously manage whitelist and threat detection policies
- Dual layer ML engines get to near 100% accuracy when combined with other tools, including user tracking, session tracking, and threat weighting.  

**Other Devices Considered:** Imperva Application Security Platform, Cloudflare Application Security and Performance, AWS WAF  

## Internal LAN and Segmentation Firewall  

### Recommended Model: Cisco Secure Firewall 1230 

**Placement:** Between the main LAN switch and server segment  

**Reasoning for Choice:** Crucial for internal segmentation and support for high-speed internal traffic are four 10GE SFO+ ports.  The 1230 can inspect traffic on these high-speed ports without bottlenecking.  There is support for 10 virtual router instances and High Availability.  Since a significant amount of internal traffic can be encrypted, 1230 delivers 2.5 Gbps of TLS/SSL decryption throughput to inspect threats without CPU degradation.  

### Key Features:  

*1.* Throughput Specifications
- Firewall 13 Gbps
- Threat defense 9.0 Gbps
- IPS 13 Gbps
- TLS inspection 2.5 Gbps  

*2.* High Speed 10 Gigabit Segmentation
- Support for high-speed internal traffic
- Includes four 10GE SFP+ ports for segmentation  

*3.* Cisco Application Visibility and Control (AVC) Solution
- Recognizes, analyzes, and controls over 1000 applications, including voice, video, email, file sharing, gaming, peer to peer, and cloud-based applications
- Uses Layer 3 and Layer 7 data to identify applications
- Collects metrics for export to management tool
- Provision the network, collect data, and reports on application performance
- Report generation and policy management
- Control application use to maximize network performance
- Application prioritization and bandwidth enforcement  

*4.* Virtual Router Instances (VRF)
- Support up to 10 VRFs to logically segment the routing tables and control planes on the appliance itself.
- Allows strict isolation of highly sensitive segments as separate networks  

*5.* Supports High Availability (HA) for active/active and active/standby  
*6.* Maximum new connections per second is 50,000 and max VPN peers is 500
Other Devices Considered: Juniper Networks SRX300, Cisco Meraki MX85, Cisco Firepower 1010  

## Workstation Firewall  

### Recommended Device: Microsoft Defender  

**Placement:** Host-based firewall on individual workstations  

**Reasoning for Choice:** All workstations are Windows based; therefore, Microsoft Defender will be utilized for all workstations.  Centralized control of firewall policies can be achieved through Active Directory by creating an Organizational Unit (OU) containing the workstations and linking a Group Policy Object (GPO) that configures the firewall settings.  Internal traffic rules can be set within the GPO along with least-privilege security policies.  

*1.* Combines with Microsoft Defender for Endpoint (MDE)
- Provides advances Endpoint Detection and Response (EDR) capabilities
- Optimized for Windows performance
- Firewall configurations are tamper-proof by local users  

*2.* Zero Trust
- Works with recommended network firewalls to enforce Zero Trust, specifically at the host level
- MDE includes Attack Surface Reduction (ASR) rules that can block malicious behaviors and Controlled Folder Access to prevent ransomware from encrypting user data
- MDE blocks access to specific malicious IP addresses and domains the perimeter firewall may have missed  

*3.* Supports integration with third-party solutions  

## High-level Plan for Secure Authentication to Internal Network Resources  

It is recommended to move towards a Zero Trust Model that requires strict identity verification for every user and device attempting to access resources, regardless of the user or machine being inside or outside the network.  

**Guiding principles of Zero Trust:**  
- By default, all entities are untrusted
- Enforce Principle of Least Privilege
- Continuous verification
- Assume breaches are inevitable  

**Implementation:** The network infrastructure will benefit from an Active Directory Domain Server to manage user identities, group memberships, and access permissions through centralized Identity and Access Management (IAM).  Cisco Identity Service Engine (ISE) will be integral in managing network devices using the TACACS+ security protocol, controlling and auditing the configuration of network devices. ISE integrates with Microsoft Active Directory (On-prem or Azure AD), LDAP, RADIUS, OTP, certificate authorities for both authentication and authorization, ODBC, and SAML providers.  

ISE will be the primary TACACS+ network access control solution that receives authentication requests and returns policy attributes.  ISE will use AD as the central source of truth for validating user credentials and retrieving security group memberships.  On all network access switches, 802.1x protocol will be implemented to forward user/machine credentials for validation via ISE.  

Defining Role Based Access Control (RBAC) policies connecting specific AD security groups is essential.  RBAC policies and AD groups enforce Principle of Least Privilege.  Additionally, strong password policies and multi-factor authentication will be enforced.  Password policies include complex passwords, password history, and password reuse.  MFA across user groups, administrative, and VPN access, at minimum, will be enforced.  User education of relevant security practices is priority to overcome implementation challenges.  

The Cisco Secure Firewall 1230 is configured to enforce policies using security group tags defined in ISE to limit lateral movement.  It uses RADIUS protocol for Authentication, Authorization, and Accounting and offers an easy-to-deploy internal certificate authority.  ISE will check the security posture of connecting devices (e.g., firewall status, AV running, latest patch level) and access can be denied or redirected to a quarantine VLAN if the device is non-compliant.  

**Security Token Authentication:** To move away from password authentication, Security Token authentication is a viable approach.  Software or hardware-based solutions can generate authentication codes or one-time passwords (OTPs) that are sent by SMS or email.  Security Tokens can integrate with existing IAM system, and most applications can be updated to accept token-based authentication.  Some benefits of token authentication are lower IT costs related to security breaches, user convenience through a simplified login process, and enhanced security.    

Items to consider during implementation:
- Registering and training users on token authentication
- Legacy system compatibility 
- Deciding on token implementation: software or hardware  

## Implementing A Demilitarized Zone (DMZ)  

A DMZ is an isolated network segment designed to protect the internal network by isolating public-facing services from the internal network.  The goal is to reduce the potential of external threats reaching the internal network.  Outgoing traffic from the DMZ to the internal network is denied by default.  

Public-facing services hosted inside DMZs are web servers, email servers, and DNS servers.  Typically, two firewalls are used in DMZ design: one between the internet and the DMZ and one between the DMZ and the internal network. Another design option is to fork a separate segment from the multi-homed primary perimeter firewall.  

**DMZ Design:** Proposed design places the Fortinet FortiGate perimeter firewall between the WAN and the DMZ.  The Linux/Apache web server will be hosted inside the DMZ providing public access to the web server while maintaining internal LAN security. The Fortinet FortiWeb Web Application Firewall (WAF) will be placed directly in front of the web server to protect against web application attacks.  A Layer 3 switch sits in between FortiGate and the web server/WAF to route traffic between different VLANs, allowing for efficient communication between devices.  The Palo Alto Networks PA-440 firewall sits between the DMZ and the internal LAN.  The PA-440 will allow all internal traffic into the DMZ and deny all traffic from the DMZ to the LAN, unless specific application traffic is necessary.  

## References  

Amazon Web Services. (n.d.). Why AWS network firewall? Amazon. https://aws.amazon.com/network-firewall/  

Chandrashekar, N. (2024, December 2).   Say ‘Goodbye’ to Passwords: New Authentication Technologies. CloudTweaks. https://cloudtweaks.com/2024/12/say-goodbye-passwords-new-authentication-technologies/  

Cisco. (2015, March 6). Cisco Application Visibility and Control User Guide. Cisco. https://www.cisco.com/c/en/us/td/docs/ios/solutions_docs/avc/guide/avc-user-guide/avc_tech_overview.html?dtid=osscdc000283&linkclickid=srch  

Cisco. (n.d.). Cisco Identity Services Engine Data Sheet. Cisco. https://www.cisco.com/c/en/us/products/security/identity-services-engine/ise-ds.html  

Cisco. (2025). Cisco Secure Firewall 1200 Series. Cisco. https://secure.cisco.com/secure-firewall/docs/secure-firewall-1200-series  

Cisco. (2025, July 9). Cisco Secure Firewall 1200 Series Datasheet. Cisco. https://www.cisco.com/c/en/us/products/collateral/security/firewalls/secure-firewall-1200-series-ds.html  

Cisco. (2025). Proven Firewall and Network Security Platform. Cisco. https://www.cisco.com/site/us/en/products/security/firewalls/adaptive-security-appliance-asa-software/index.html  

Cloudflare. (n.d.). Cloudflare WAF. Cloudflare. https://www.cloudflare.com/en-gb/application-services/products/waf/  

Cybersecurity Advisory. (2025, September 18). Top 10 Best Next-Generation Firewall (NGFW) Providers In 2025. Cyber Security News. https://cybersecuritynews.com/best-next%E2%80%91generation-firewall-ngfw-providers/  

Fortinet. (2025). What is 802.1X authentication? Fortinet. https://www.fortinet.com/resources/cyberglossary/802-1x-authentication  

Fortinet. (2025). What is A DMZ? Fortinet. https://www.fortinet.com/resources/cyberglossary/what-is-dmz  

Fortinet. (2025). Web application firewall (WAF) & API protection. Fortinet. https://www.fortinet.com/products/web-application-firewall/fortiweb  

Fortinet. (2025). [General website content]. Fortinet. https://www.fortinet.com/  

Microsoft. (2025). Configure Microsoft Defender Firewall with Advanced Security. Microsoft.  https://learn.microsoft.com/en-us/windows/security/operating-system-security/network-security/windows-firewall/configure  

Palo Alto Networks. (2025). What is a Next-Generation Firewall (NGFW)? A Complete Guide. paloalto networks. https://www.paloaltonetworks.com/cyberpedia/what-is-a-next-generation-firewall-ngfw  

Palo Alto Networks. (2025). [General website content]. paloalto networks. https://www.paloaltonetworks.com/  

Rozenfeld, B. (2024, December 1). Best WAF solutions in 2024–2025: Real-World Comparison. open-appsec. https://www.openappsec.io/post/best-waf-solutions-in-2024-2025-real-world-comparison  

SecureW2. (2025). What is 802.1x? How it Works for Secure Network Access. SecureW2. https://www.securew2.com/protocols/802-1x-authentication-configuration  

Smilowitz, C. (2025, October 9). Active Directory and IAM. Lepide. https://www.lepide.com/blog/active-directory-and-iam/  

Sophos. (2025). [General website content]. Sophos. https://www.sophos.com/en-us  

Zero Trust. (2025). What is Zero Trust? Akamai. https://www.akamai.com/glossary/what-is-zero-trust



 








