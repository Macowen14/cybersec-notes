# RADIUS and TACACS+

## Table of Contents
1. [AAA Overview](#aaa-overview)
2. [RADIUS](#radius)
3. [TACACS+](#tacacs)
4. [RADIUS vs TACACS+](#radius-vs-tacacs)
5. [Authentication Flows](#authentication-flows)
6. [Security Considerations](#security-considerations)
7. [Deployment and Configuration Concepts](#deployment-and-configuration-concepts)
8. [Troubleshooting](#troubleshooting)
9. [Exam and Interview Notes](#exam-and-interview-notes)

## AAA Overview

AAA stands for **Authentication, Authorization, and Accounting**. RADIUS and TACACS+ are AAA protocols used to control who can access network resources, what they are allowed to do, and what activity should be logged.

### Authentication

Authentication verifies identity.

Examples:
- Username and password
- One-time password
- Certificate
- Smart card
- Token-based MFA
- 802.1X supplicant credentials

In a network environment, authentication commonly answers:

```text
Is this user, device, VPN client, or administrator really who they claim to be?
```

### Authorization

Authorization determines permissions after identity is verified.

Examples:
- Assigning a user to a VLAN
- Applying a downloadable ACL
- Allowing SSH access to a router
- Permitting only specific administrative commands
- Granting VPN access to internal subnets
- Applying role-based access control

Authorization answers:

```text
What is this authenticated identity allowed to access or execute?
```

### Accounting

Accounting records activity.

Examples:
- Login time
- Logout time
- Device IP address
- Session duration
- Commands executed
- Data transferred
- Authentication success or failure

Accounting answers:

```text
What happened, when did it happen, and who did it?
```

### Common AAA Components

| Component | Description |
|---|---|
| Client/NAS | Network Access Server, such as a router, switch, VPN concentrator, firewall, or wireless controller |
| AAA Server | Central authentication server, such as Cisco ISE, FreeRADIUS, Microsoft NPS, Aruba ClearPass, or TACACS+ daemon |
| User/Endpoint | Person, device, supplicant, or administrator requesting access |
| Identity Store | Backend user database, such as Active Directory, LDAP, local users, SQL, or certificate authority |
| Shared Secret | Pre-shared key used between AAA client and AAA server |

The network device is usually called the **AAA client** or **NAS**, even though the human user is the one requesting access.

## RADIUS

RADIUS stands for **Remote Authentication Dial-In User Service**. It is a widely used AAA protocol for network access authentication.

RADIUS was originally designed for dial-up access, but today it is commonly used for:
- VPN authentication
- Wi-Fi enterprise authentication
- 802.1X wired access
- Network access control
- ISP broadband authentication
- Captive portals
- Firewall login authentication
- Centralized authentication for network devices

### RADIUS Protocol Basics

| Feature | Detail |
|---|---|
| Standard | Open standard |
| Transport | UDP |
| Authentication Port | UDP 1812 |
| Accounting Port | UDP 1813 |
| Legacy Authentication Port | UDP 1645 |
| Legacy Accounting Port | UDP 1646 |
| Main Use Case | Network access AAA |
| Encryption | Password field is protected; full packet is not encrypted |

RADIUS combines authentication and authorization in the same response. This makes it efficient for access control, but less granular for device administration compared with TACACS+.

### RADIUS Message Types

| Message | Direction | Purpose |
|---|---|---|
| Access-Request | NAS to server | User or device asks for authentication |
| Access-Accept | Server to NAS | Authentication succeeds and authorization attributes are returned |
| Access-Reject | Server to NAS | Authentication fails |
| Access-Challenge | Server to NAS | More information is required, often for MFA or EAP |
| Accounting-Request | NAS to server | Sends accounting start, interim, stop, or event records |
| Accounting-Response | Server to NAS | Acknowledges accounting record |

### RADIUS Packet Structure

A RADIUS packet contains:

```text
Code | Identifier | Length | Authenticator | Attributes
```

| Field | Purpose |
|---|---|
| Code | Defines packet type, such as Access-Request or Access-Accept |
| Identifier | Matches requests and responses |
| Length | Total packet length |
| Authenticator | Helps validate packets and protect password handling |
| Attributes | Carries username, NAS IP, VLAN, ACL, service type, session ID, and other data |

### RADIUS Attributes

RADIUS attributes are key-value pairs that carry authentication, authorization, and accounting information.

Common attributes:

| Attribute | Purpose |
|---|---|
| User-Name | Username being authenticated |
| User-Password | Password, protected using RADIUS password hiding |
| NAS-IP-Address | IP address of the network device sending the request |
| NAS-Identifier | Name or identifier of the NAS |
| Called-Station-Id | Identifier for the access point, switch port, or service being accessed |
| Calling-Station-Id | Client MAC address, phone number, or endpoint identifier |
| Framed-IP-Address | IP address assigned to user |
| Filter-Id | Filter or ACL policy name |
| Service-Type | Type of service requested |
| Class | Opaque attribute often used for session tracking |
| Tunnel-Type | Used for VLAN assignment |
| Tunnel-Medium-Type | Indicates tunnel medium, commonly IEEE 802 |
| Tunnel-Private-Group-ID | VLAN ID or group value |

### Vendor-Specific Attributes

RADIUS supports **Vendor-Specific Attributes**, often called VSAs. These allow vendors to add custom authorization features.

Examples:
- Cisco downloadable ACLs
- Cisco shell privilege level
- Aruba role assignment
- Fortinet group matching
- Juniper login class
- Palo Alto admin role

VSAs are powerful, but they can reduce portability because different vendors define different attribute names and formats.

### RADIUS and 802.1X

RADIUS is heavily used with **802.1X**, which provides port-based network access control.

Main components:

| Component | 802.1X Name | Role |
|---|---|---|
| Endpoint | Supplicant | Device requesting access |
| Switch or AP | Authenticator | Controls access to the network |
| RADIUS server | Authentication Server | Validates identity and returns policy |

Typical wired or wireless 802.1X flow:

```text
1. Endpoint connects to switch port or Wi-Fi SSID.
2. Switch/AP blocks normal traffic and allows only EAPOL.
3. Endpoint sends identity using EAP.
4. Switch/AP encapsulates EAP in RADIUS and sends it to AAA server.
5. AAA server validates credentials or certificate.
6. Server returns Access-Accept or Access-Reject.
7. Switch/AP applies VLAN, ACL, security group, or role.
```

### RADIUS and EAP

RADIUS often transports **Extensible Authentication Protocol** messages.

Common EAP methods:

| EAP Method | Description |
|---|---|
| EAP-TLS | Certificate-based mutual authentication; very strong when deployed correctly |
| PEAP | Creates a TLS tunnel, usually authenticates user inside with MSCHAPv2 |
| EAP-TTLS | TLS tunnel with flexible inner authentication |
| EAP-FAST | Cisco-developed method using protected access credentials |
| EAP-MSCHAPv2 | Often used inside PEAP; password-based |

EAP-TLS is generally preferred for strong enterprise 802.1X because it avoids password-based weaknesses and supports mutual certificate authentication.

### RADIUS Accounting

RADIUS accounting gives security and operations teams visibility into access events.

Accounting packet types:

| Type | Meaning |
|---|---|
| Start | Session began |
| Stop | Session ended |
| Interim-Update | Periodic session status update |
| Accounting-On | NAS restarted accounting service |
| Accounting-Off | NAS stopped accounting service |

Useful accounting fields:
- Username
- NAS IP address
- Session ID
- Session duration
- Input/output octets
- Client MAC address
- Assigned IP address
- Termination cause
- VLAN or policy applied

### RADIUS Strengths

- Open standard and broadly supported
- Excellent for Wi-Fi, VPN, 802.1X, and NAC
- Works with many identity stores
- Supports MFA workflows through Access-Challenge
- Mature ecosystem with many servers and clients
- Strong accounting support

### RADIUS Weaknesses

- Uses UDP, so reliability is handled by retries and timers
- Only the password field is protected in classic RADIUS
- Many attributes are visible unless protected by IPsec, RadSec, or another secure transport
- Shared secrets are often weak or reused
- Less granular for command authorization on network devices
- Vendor-specific behavior can be inconsistent

### RadSec

**RadSec** means RADIUS over TLS. It protects RADIUS traffic with TLS instead of sending classic RADIUS directly over UDP.

Benefits:
- Encrypts the RADIUS exchange
- Provides server authentication with certificates
- Can provide mutual authentication
- Better for untrusted networks or inter-organization AAA

Common use cases:
- Eduroam
- Cloud RADIUS services
- Managed service providers
- AAA across WAN or internet links

## TACACS+

TACACS+ stands for **Terminal Access Controller Access-Control System Plus**. It is mainly used for administrative access to network infrastructure.

Common use cases:
- Router administration
- Switch administration
- Firewall administration
- Wireless controller administration
- Network appliance CLI access
- Command authorization
- Detailed command accounting

### TACACS+ Protocol Basics

| Feature | Detail |
|---|---|
| Standardization | Originally Cisco-developed; documented in RFC 8907 |
| Transport | TCP |
| Port | TCP 49 |
| Main Use Case | Device administration AAA |
| Encryption | Encrypts most of the packet body |
| AAA Separation | Authentication, authorization, and accounting are separate |

TACACS+ is especially valuable when administrators need different permissions on the same device.

Example:

```text
Network operator: show commands only
Network engineer: configuration changes on access switches
Security engineer: firewall policy changes
Senior admin: full device control
```

### TACACS+ Packet Structure

TACACS+ has a header and encrypted body.

Header fields include:
- Version
- Type
- Sequence number
- Flags
- Session ID
- Length

The packet body carries authentication, authorization, or accounting data. The body is encrypted using a method derived from the shared secret and session details.

The header is not encrypted, but the body usually is. This is stronger than classic RADIUS, where most attributes are visible.

### TACACS+ AAA Separation

TACACS+ separates the three AAA functions:

| Function | TACACS+ Behavior |
|---|---|
| Authentication | Validates identity |
| Authorization | Checks what services or commands are allowed |
| Accounting | Logs commands and sessions |

This separation allows a device to authenticate an admin first, then ask the TACACS+ server for authorization decisions later.

### Command Authorization

Command authorization is one of the biggest reasons TACACS+ is used.

Example flow:

```text
1. Admin logs into router.
2. Router authenticates admin with TACACS+.
3. Admin enters: configure terminal
4. Router asks TACACS+ server whether this command is allowed.
5. Server permits or denies the command.
6. Router logs the command through TACACS+ accounting.
```

This helps enforce least privilege and creates an audit trail.

### TACACS+ Accounting

TACACS+ can log:
- Login attempts
- Logout events
- Privilege level changes
- Configuration mode entry
- Commands executed
- Command arguments
- Device name
- Source IP address
- Timestamp

Command accounting is extremely useful during incident response because it can show exactly what an administrator or compromised account did.

### TACACS+ Strengths

- Best suited for network device administration
- Uses TCP, making delivery more reliable than UDP-based RADIUS
- Encrypts most packet contents
- Separates authentication, authorization, and accounting
- Supports granular command authorization
- Produces strong command-level audit logs

### TACACS+ Weaknesses

- Less commonly used for endpoint network access
- Historically Cisco-centered, though supported by many vendors now
- Requires careful command-set design
- Misconfigured fallback can create security gaps
- Shared secrets still need strong management
- Not a replacement for 802.1X or Wi-Fi enterprise authentication

## RADIUS vs TACACS+

| Category | RADIUS | TACACS+ |
|---|---|---|
| Primary Use | Network access | Network device administration |
| Transport | UDP | TCP |
| Default Ports | UDP 1812, 1813 | TCP 49 |
| AAA Handling | Authentication and authorization combined | Authentication, authorization, and accounting separated |
| Encryption | Password protected; most attributes visible | Packet body encrypted |
| Command Authorization | Limited/vendor-dependent | Strong granular command authorization |
| Accounting | Strong session accounting | Strong command and session accounting |
| Standards | Open standard | RFC-documented, Cisco-originated |
| Common Environments | VPN, Wi-Fi, 802.1X, NAC | Routers, switches, firewalls, controllers |
| Best Fit | Users and endpoints accessing network services | Admins managing network infrastructure |

### Quick Rule

Use **RADIUS** when the question is:

```text
Should this user or endpoint be allowed onto the network?
```

Use **TACACS+** when the question is:

```text
What commands should this administrator be allowed to run on this device?
```

## Authentication Flows

### Basic RADIUS Login Flow

```text
User -> NAS: Provides credentials
NAS -> RADIUS Server: Access-Request
RADIUS Server -> Identity Store: Validate credentials
Identity Store -> RADIUS Server: Result
RADIUS Server -> NAS: Access-Accept or Access-Reject
NAS -> User: Permit or deny access
```

If accepted, the Access-Accept can include policy attributes:
- VLAN ID
- ACL name
- Session timeout
- Privilege level
- IP address
- User group

### RADIUS MFA Flow

```text
1. User submits username and password.
2. NAS sends Access-Request.
3. RADIUS server validates first factor.
4. Server sends Access-Challenge.
5. User provides OTP, push approval, or second factor.
6. NAS sends another Access-Request with challenge response.
7. Server returns Access-Accept or Access-Reject.
```

### TACACS+ Admin Login Flow

```text
Admin -> Device: SSH login
Device -> TACACS+ Server: Authentication request
TACACS+ Server -> Identity Store: Validate identity
TACACS+ Server -> Device: Authentication result
Device -> TACACS+ Server: Authorization request for shell/service
TACACS+ Server -> Device: Authorization result
Admin -> Device: Runs command
Device -> TACACS+ Server: Command authorization request
TACACS+ Server -> Device: Permit or deny
Device -> TACACS+ Server: Accounting log
```

## Security Considerations

### Shared Secret Management

AAA clients and servers rely on shared secrets. Weak shared secrets are a common problem.

Best practices:
- Use long random secrets
- Avoid dictionary words
- Do not reuse the same secret everywhere
- Rotate secrets when staff or systems change
- Store secrets securely
- Restrict who can view device configuration

Weak example:

```text
radius123
```

Stronger example:

```text
Random 32+ character secret generated by a password manager
```

### Network Placement

AAA traffic should be treated as sensitive management traffic.

Recommendations:
- Place AAA servers in protected management or security zones
- Restrict AAA server access with firewall rules
- Allow only known NAS/client IP addresses
- Use management VRFs where available
- Avoid sending classic RADIUS over untrusted networks
- Use RadSec, IPsec, or private links when crossing untrusted networks

### High Availability

AAA is critical infrastructure. If AAA fails, users may lose access or devices may fall back to local accounts.

Design practices:
- Configure at least two AAA servers
- Use server groups
- Tune timeout and retry values
- Test failover behavior
- Keep local emergency accounts
- Protect emergency accounts with strong passwords and logging

### Fallback Risks

Fallback is necessary, but dangerous when poorly designed.

Risky fallback:

```text
If TACACS+ fails, allow full local admin access with a shared password known by many people.
```

Better fallback:

```text
If TACACS+ fails, allow access only through a break-glass account stored in a vault and monitored.
```

### Logging and Monitoring

Monitor AAA logs for:
- Repeated failed logins
- Logins outside business hours
- Authentication from unusual locations
- Privilege escalation
- Denied commands
- New device administration attempts
- Accounting gaps
- RADIUS rejects after many accepts
- TACACS+ command bursts

Logs should be sent to a SIEM or log platform where possible.

### Protocol Protection

Classic RADIUS does not fully encrypt the packet. Sensitive deployments should use one or more of:
- RadSec
- IPsec
- Management VPN
- Private management network
- Network segmentation

TACACS+ encrypts most of the body, but still depends on strong shared secrets and trusted infrastructure.

## Deployment and Configuration Concepts

### Typical RADIUS Deployment

```text
Endpoint
   |
Switch/AP/VPN Gateway
   |
RADIUS Server
   |
Identity Store
```

Common policy decisions:
- User group to VLAN
- Device certificate to trusted device role
- Failed posture check to quarantine VLAN
- Contractor group to limited ACL
- Unknown MAC address to guest network

### Typical TACACS+ Deployment

```text
Admin Workstation
   |
Router/Switch/Firewall
   |
TACACS+ Server
   |
Identity Store
```

Common policy decisions:
- Helpdesk can run show commands
- Network operations can shut/no shut ports
- Engineers can configure routing
- Security admins can edit firewall policy
- Only senior admins can modify AAA configuration

### Example RADIUS Policy Ideas

| Condition | Result |
|---|---|
| Domain user in Employees group | Assign employee VLAN |
| Domain user in Contractors group | Assign restricted VLAN |
| Machine certificate valid | Permit corporate device access |
| User fails MFA | Reject VPN access |
| Unknown device | Assign guest VLAN |
| Noncompliant endpoint | Assign remediation VLAN |

### Example TACACS+ Command Sets

| Role | Allowed | Denied |
|---|---|---|
| Read-only | show, ping, traceroute | configure terminal, reload, write erase |
| Helpdesk | show, interface status, clear counters | routing changes, AAA changes |
| Network engineer | interface and routing configuration | user management, erase commands |
| Security admin | ACL/firewall policy changes | unrelated routing changes |
| Full admin | All approved administrative commands | Dangerous commands may still require change control |

### Hardening Checklist

- Use centralized AAA for admin access.
- Keep local accounts as break-glass only.
- Use unique admin accounts instead of shared accounts.
- Enforce MFA where supported.
- Use TACACS+ for command authorization on network devices.
- Use RADIUS for VPN, Wi-Fi, and 802.1X.
- Restrict AAA traffic to known clients and servers.
- Use strong shared secrets.
- Monitor accounting logs.
- Test failover.
- Back up AAA server configuration.
- Review authorization policies regularly.

## Troubleshooting

### Common RADIUS Problems

| Symptom | Possible Cause |
|---|---|
| No response from server | Firewall blocking UDP 1812/1813, wrong server IP, routing issue |
| Access-Reject | Bad password, user not in allowed group, expired account, failed MFA |
| Invalid authenticator | Shared secret mismatch |
| User authenticates but wrong VLAN | Missing or incorrect tunnel attributes |
| 802.1X timeout | EAP mismatch, certificate problem, supplicant issue |
| Accounting missing | UDP 1813 blocked, accounting not enabled, server policy issue |

### Common TACACS+ Problems

| Symptom | Possible Cause |
|---|---|
| Admin cannot log in | Server unreachable, wrong secret, identity store failure |
| Login works but commands fail | Command authorization policy too restrictive |
| Commands not logged | Accounting not enabled for command level |
| Slow login | AAA timeout too high, dead server not marked properly |
| Local fallback always used | Server group or method list misconfigured |
| Privilege level incorrect | Authorization attributes not returned or not interpreted by device |

### Useful Troubleshooting Questions

- Can the network device reach the AAA server?
- Are the correct ports allowed?
- Is the shared secret identical on both sides?
- Is the NAS/client IP defined correctly on the AAA server?
- Is the user in the expected identity group?
- Is the correct authentication method being used?
- Is the AAA policy matching the request?
- Are authorization attributes being returned?
- Is accounting enabled?
- Is time synchronized with NTP?

### Packet Capture Clues

RADIUS:
- Look for Access-Request and Access-Accept/Reject/Challenge.
- Verify source and destination UDP ports.
- Check whether retransmissions are occurring.
- Remember that attributes may be visible in classic RADIUS captures.

TACACS+:
- Look for TCP 49 session establishment.
- Verify TCP handshake succeeds.
- Packet body is normally encrypted, so server and device logs are usually more useful than packet contents.

## Exam and Interview Notes

### Must-Know Facts

- RADIUS uses UDP ports 1812 and 1813.
- TACACS+ uses TCP port 49.
- RADIUS is usually preferred for network access.
- TACACS+ is usually preferred for network device administration.
- RADIUS combines authentication and authorization.
- TACACS+ separates authentication, authorization, and accounting.
- RADIUS protects the password field but does not encrypt the entire packet.
- TACACS+ encrypts most of the packet body.
- RADIUS is common with 802.1X, VPN, and Wi-Fi.
- TACACS+ is strong for command authorization and command accounting.

### Scenario Questions

**Question:** A company wants to authenticate wireless users and dynamically assign VLANs. Which protocol is most appropriate?

**Answer:** RADIUS, because it integrates well with 802.1X and can return VLAN assignment attributes.

**Question:** A company wants to allow junior admins to run `show` commands but prevent them from entering configuration mode. Which protocol is most appropriate?

**Answer:** TACACS+, because it supports granular command authorization.

**Question:** Why is classic RADIUS risky across the internet?

**Answer:** Most of the packet is not encrypted, and UDP traffic can be spoofed or exposed. Use RadSec, IPsec, or a private management path.

**Question:** Why should AAA servers be highly available?

**Answer:** If AAA fails, users may lose access, administrators may be locked out, or devices may fall back to weaker local accounts.

### Memory Aid

```text
RADIUS = Remote access, Wi-Fi, VPN, 802.1X
TACACS+ = Terminal/admin access, command control, device management
```

## Summary

RADIUS and TACACS+ are both AAA protocols, but they solve different problems. RADIUS is the standard choice for authenticating users and endpoints to network services such as VPNs, Wi-Fi, and 802.1X. TACACS+ is the stronger choice for managing routers, switches, firewalls, and other infrastructure because it separates AAA functions and supports detailed command authorization and accounting.

In secure environments, both protocols should be protected with strong shared secrets, network segmentation, monitoring, high availability, and careful fallback controls.
