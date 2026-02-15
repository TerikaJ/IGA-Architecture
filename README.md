# Layered Identity Governance & Directory Enforcement Architecture


---
## Overview

This diagram represents a layered identity model that separates governance from enforcement.

Instead of one system doing everything, responsibility is distributed across layers:

- One layer decides who *should* have access  
- Another layer controls how access changes are made  
- A directory enforces access technically  
- Endpoints trust the directory for authentication and policy  

You’ll see this pattern show up in both traditional enterprise environments and modern cloud-first organizations.

---

## Architecture Diagram



                    ┌──────────────────────────────────────┐
                    │   Authoritative Identity Source      │
                    │   (HR System / Identity Registry)    │
                    │                                      │
                    │ - Unique Employee Identifier         │
                    │ - Organizational Assignment          │
                    │ - Role / Entitlement Eligibility     │
                    │ - Access Requests & Approvals        │
                    └───────────────────┬──────────────────┘
                                        │
                             (Validation / Governance)
                                        │
                                        ▼
                    ┌──────────────────────────────────────┐
                    │   Delegated Administration Layer     │
                    │   (Workflow / Change Control Engine) │
                    │                                      │
                    │ - Create / Manage Computer Objects   │
                    │ - Modify Group Membership            │
                    │ - Assign Privileged Access           │
                    │ - Link Policy Objects to OUs         │
                    └───────────────────┬──────────────────┘
                                        │
                               (Writes Changes To)
                                        │
                                        ▼
                    ┌──────────────────────────────────────┐
                    │        Directory Service Layer       │
                    │     (Authentication & Authorization) │
                    │                                      │
                    │ - User Objects                       │
                    │ - Computer Objects                   │
                    │ - Security Groups                    │
                    │ - OU Hierarchy                       │
                    │ - Policy Enforcement                 │
                    │ - Kerberos / Authentication Services │
                    └───────────────────┬──────────────────┘
                                        │
                             (Trust & Policy Application)
                                        │
                                        ▼
                    ┌──────────────────────────────────────┐
                    │        Managed Endpoints             │
                    │     (Workstations / Servers)         │
                    │                                      │
                    │ - Domain-Joined Systems              │
                    │ - Local Admin Group References       │
                    │   Directory Security Identifiers     │
                    │ - Policies Applied from Directory    │
                    └──────────────────────────────────────┘

---

## How the Layers Work Together

### 1. Authoritative Identity Source

This is the starting point for identity. It holds the core attributes about a person — who they are, where they sit in the organization, and what they’re eligible for.

It handles lifecycle events like joiners, role changes, transfers, and access requests. Importantly, it determines eligibility but does not enforce access.

In practice, this layer might be implemented with platforms such as **Workday**, **SAP SuccessFactors**, **Oracle HCM**, **ServiceNow HR**, or a custom identity registry. In more mature IAM programs, tools like **SailPoint** or **Saviynt** may sit close to this layer to formalize governance workflows.

---

### 2. Delegated Administration Layer

This layer governs how changes are actually made.

Instead of granting broad directory privileges directly to administrators, updates are funneled through a controlled interface or workflow engine. This includes creating or modifying computer objects, adjusting group membership, assigning elevated privileges, or linking policies to organizational units.

Depending on the environment, this layer might be implemented using **NetIQ DRA**, **Quest Active Roles**, **ServiceNow** access workflows, **SailPoint** provisioning policies, **Okta Workflows**, **Microsoft Entra ID Governance**, or structured **PowerShell** automation wrapped in approval processes.

The goal here isn’t just convenience — it’s controlled change management and separation of duties.

---

### 3. Directory Service Layer

The directory is where enforcement happens.

This is where user and computer objects live. It handles authentication, evaluates group membership, and applies policy during login.

Common implementations include **Microsoft Active Directory**, **Microsoft Entra ID**, **LDAP**, **OpenLDAP**, **AWS Directory Service**, or hybrid AD + cloud identity environments.

Once governance approves a change upstream, this layer reflects that state and enforces it in real time.

---

### 4. Managed Endpoints

Workstations and servers rely on the directory for trust.

They validate credentials against the directory, evaluate group membership, and apply policy. They don’t determine access rules on their own — they inherit decisions made upstream.

In traditional environments, this may involve Windows domain-joined systems using **Group Policy**. In cloud-first environments, devices may be Azure AD joined and managed through **Microsoft Intune**, **JAMF**, or similar endpoint management platforms. Linux systems might use **LDAP** or **SSSD** for centralized authentication.

Endpoints consume identity decisions — they don’t define them.

---

## Why This Model Matters

Separating identity authority from enforcement reduces risk and makes administrative control more intentional.

It limits direct domain-level access, reduces privilege sprawl, improves auditability, and makes the system easier to reason about.

Whether the tools are on-prem, hybrid, or fully cloud-based, this layered approach is a recurring pattern in mature IAM environments.

