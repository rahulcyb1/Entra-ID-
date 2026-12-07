# Microsoft Entra ID Administration & Security Lab

**Project status:** In Progress  
**Platform:** Microsoft Entra ID Free  
**Focus:** Identity and Access Management (IAM), User Lifecycle, Group Management, Least Privilege, MFA and Authentication Troubleshooting

## 1. Project Overview

This project is a hands-on practical lab designed to understand and practise Microsoft Entra ID administration and cloud identity security using the Microsoft Entra ID Free tier.

## 2. Objectives

- Understand Microsoft Entra ID tenant architecture and identity management.
- Practise cloud user creation, modification, blocking and restoration.
- Configure assigned security groups and manage membership.
- Understand built-in directory roles and least-privilege principles.
- Review Security Defaults and MFA behaviour.
- Practise password operations.
- Investigate authentication events using sign-in logs.
- Understand Enterprise Applications and Single Sign-On (SSO).
- Study device identity and hybrid identity architecture.
- Document licensing limitations and security observations.

## 3. Lab Environment

| Component | Configuration |
|---|---|
| Identity platform | Microsoft Entra ID |
| Edition | Free |
| Tenant | Existing learning tenant |
| Administrative identity | Existing Global Administrator |
| Standard test users | Asha Nair, Kiran Kumar, Meera Das |
| Disposable identity | Test Disposable |
| IT security group | SG-IT-Support |
| HR security group | SG-HR-Users |
| Security Defaults | Enabled |
| Group membership | Assigned |

### Test identities

| User | Department | Job role | Purpose |
|---|---|---|---|
| Asha Nair | IT | Service Desk Analyst | IT support test identity |
| Kiran Kumar | General | Intern | Standard user and password operations |
| Meera Das | HR | HR test user | HR group membership |
| Test Disposable | Lab | Disposable | Account deletion and restoration practice |

All test identities are standard users unless otherwise explicitly documented.

## 4. Planned Identity Configuration

```text
Microsoft Entra ID Tenant
│
├── Administrative Identity
│   └── Global Administrator
│
├── Standard Users
│   ├── Asha Nair
│   │   └── Department: IT
│   │
│   ├── Kiran Kumar
│   │   └── Department: General
│   │
│   └── Meera Das
│       └── Department: HR
│
├── Security Groups
│   ├── SG-IT-Support
│   │   └── Asha Nair
│   │
│   └── SG-HR-Users
│       └── Meera Das
│
└── Security Controls
    ├── Security Defaults
    ├── MFA
    ├── Built-in Directory Roles
    └── Sign-in Monitoring
```

This represents the intended lab configuration, not a production architecture.

## 5. Implementation Progress

### Module 1 — User and Account Lifecycle

**Status: Completed**

Activities:
- Created standard cloud users.
- Updated user properties and job title.
- Disabled and re-enabled user sign-in.
- Practised disposable account deletion.
- Restored the deleted test account.
- Verified account state through the Entra portal.

Key learning:
- User lifecycle administration.
- Account status management.
- Deleted user recovery.
- Difference between cloud sign-in blocking and local workstation access.

### Module 2 — Groups and Access Assignment

**Status: Completed**

Activities:
- Created `SG-IT-Support`.
- Created `SG-HR-Users`.
- Configured Security group type.
- Used Assigned membership.
- Added Asha to the IT group.
- Added Meera to the HR group.
- Temporarily added and removed Kiran to practise membership management.

Key learning:
- Security groups.
- Assigned versus Dynamic membership.
- Group-based access management.
- Membership verification.

### Module 3 — Built-in Directory Roles and Least Privilege

**Status: Review Completed**

Activities:
- Reviewed User Administrator.
- Reviewed Groups Administrator.
- Reviewed Helpdesk Administrator.
- Examined the broad permissions of Global Administrator.
- Reviewed the principle of least privilege.

Implementation note:

No additional privileged account was assigned a directory role. Role assignment testing remains optional until a separate test administrative identity is available.

Key learning:
- Role-based access control (RBAC).
- Administrative privilege boundaries.
- Least-privilege administration.

### Module 4 — Security Defaults and MFA

**Status: Partially Completed**

Activities:
- Reviewed the Security Defaults configuration.
- Confirmed Security Defaults is enabled.
- Previously enrolled Asha in Microsoft Authenticator.
- Examined Asha's sign-in logs.
- Tested session revocation and subsequent sign-in behaviour.

Observation:

A sign-in record showed `Single-factor authentication` with successful status, while additional details displayed `MFA completed in Azure AD`.

A subsequent test did not produce a visible MFA challenge.

The exact MFA enforcement behaviour remains inconclusive and requires further investigation. No claim is made that MFA was enforced during every test sign-in.

Key learning:
- Security Defaults baseline.
- MFA registration versus MFA challenge.
- Authentication requirements.
- Sign-in session revocation.
- Authentication log interpretation.

### Module 5 — Authentication Methods and Password Operations

**Status: In Progress**

Planned activities:
- Practise a password change using a non-administrative test user.
- Verify the new password through a subsequent sign-in.
- Understand password change versus forgotten-password reset.
- Review Self-Service Password Reset (SSPR) licensing boundaries.

### Module 6 — Sign-in Logs and Troubleshooting

**Status: Planned**

Planned activities:
- Inspect interactive sign-in logs.
- Identify successful and failed authentication attempts.
- Review authentication details and error codes.
- Investigate MFA-related sign-in issues.
- Document findings using evidence-based troubleshooting notes.

### Module 7 — Enterprise Applications and SSO

**Status: Planned**

Planned activities:
- Explore Enterprise Applications.
- Understand application registrations and service principals.
- Study SAML, OpenID Connect (OIDC) and OAuth 2.0.
- Understand user and group assignment to applications.
- Study the identity provider and service provider relationship.

### Module 8 — Device Identity and Hybrid Identity

**Status: Planned**

Planned activities:
- Understand Microsoft Entra registered devices.
- Understand Microsoft Entra joined devices.
- Understand Microsoft Entra hybrid joined devices.
- Study on-premises Active Directory Domain Services (AD DS).
- Review Microsoft Entra Connect Sync and Cloud Sync.
- Understand Password Hash Synchronization (PHS) and Pass-through Authentication (PTA).

## 6. Security and Licensing Boundaries

This lab uses the Microsoft Entra ID Free tier.

The following premium capabilities are outside the current hands-on scope:

| Feature | Licensing boundary |
|---|---|
| Conditional Access | Entra ID P1 or higher |
| Dynamic group membership | Premium licensing |
| Identity Protection | Entra ID P2 |
| Privileged Identity Management | Premium licensing |
| Cloud-only forgotten-password reset | Not included in Entra ID Free |
| Intune device management | Separate licensing |

Security practices:
- Do not use the Global Administrator identity for routine user testing.
- Do not delete the only administrative identity.
- Do not remove the only usable authentication method from the administrator.
- Use test identities for experiments.
- Redact usernames, IP addresses and other sensitive information from published evidence.
- Do not create billable Azure resources for this Entra-only lab.

## 7. Evidence and Documentation

Screenshots and notes will be maintained as implementation evidence.

Planned evidence structure:

```text
entra-id-administration-lab/
│
├── README.md
│
├── 01-user-lifecycle/
│   └── user-lifecycle-notes.md
│
├── 02-groups-and-access/
│   └── group-management.md
│
├── 03-roles-and-privileges/
│   └── least-privilege.md
│
├── 04-security-defaults-mfa/
│   └── mfa-lab-notes.md
│
├── 05-password-operations/
│   └── password-management.md
│
├── 06-sign-in-troubleshooting/
│   └── sign-in-investigation.md
│
├── 07-enterprise-applications/
│   └── sso-concepts.md
│
├── 08-hybrid-identity/
│   └── hybrid-identity-architecture.md
│
└── evidence/
    └── redacted-screenshots/
```

## 8. Expected Learning Outcomes

By completing this lab, I aim to demonstrate practical understanding of:

- Microsoft Entra ID user and group administration.
- Cloud identity lifecycle management.
- Role-based access control and least privilege.
- Security Defaults and MFA fundamentals.
- Password management concepts.
- Authentication troubleshooting using sign-in logs.
- Enterprise application and SSO fundamentals.
- Device identity and hybrid identity concepts.


 Premium features are documented conceptually unless an eligible licensed environment is available.

**Project principle:** Configure, test, verify, document. Never claim an implementation was successful without evidence.
