<img width="4032" height="3024" alt="image" src="https://github.com/user-attachments/assets/16ba69d8-0671-42dc-b747-22ad1b893de7" /># Active Directory Core Administration & Identity Lifecycle Lab

## Overview
Executed hands-on enterprise Tier-1 Help Desk and Identity & Access Management (IAM) administration on a Windows Server Domain Controller (`https://serveracademy.com`) using Active Directory Users and Computers (ADUC). Completed end-to-end Joiner–Mover–Leaver (JML) provisioning, Role-Based Access Control (RBAC), credential remediation, and Organizational Unit (OU) governance independently from ticket requirements.

* **Domain Controller:** `SADC01` (`https://serveracademy.com`)
* **Primary Tool:** Active Directory Users and Computers (ADUC)

---

## 1. Identity Provisioning & Onboarding (Joiner)

Provisioned new hire accounts for **Maria Garcia** (`mgarcia`), **David Chen** (`dchen`), and **Aisha Patel** (`apatel`) directly into their designated departmental Organizational Units (`Sales` and `Marketing`) using standardized enterprise logon naming conventions.

![Provisioned Sales Users](screenshots<img width="2409" height="1916" alt="image" src="https://github.com/user-attachments/assets/4829a7b2-022a-47e1-a8c3-65737826f528" />


Configured account security policies for each incoming user by enabling **User must change password at next logon**, ensuring temporary credentials are rotated immediately upon initial authentication.

![Maria Garcia Account Policy](<img width="4032" height="3024" alt="image" src="https://github.com/user-attachments/assets/8fa93166-4075-4014-b5d7-3f6aefeaf597" />


Populated directory profile attributes under the **General** tab—including full name, display name, job role (`Sales Representative`), and email address—to maintain accurate identity metadata across the domain.

![Maria Garcia General Attributes](<img width="4032" height="3024" alt="image" src="https://github.com/user-attachments/assets/f3812894-e170-4acc-9ff4-ff4b3dbc3c15" />


---

## 2. Credential Management & Lockout Remediation

Investigated **James Wilson's** (`jwilson`) account in the `Sales` OU following repeated failed authentication attempts, verifying the domain lockout state and clearing the lockout flag under the **Account** tab to restore access.
![James Wilson Account Unlock](<img width="4032" height="3024" alt="image" src="https://github.com/user-attachments/assets/51bd5fe1-c788-4494-bb15-d90bebfe33fe" />


Executed help desk password resets for **Emily Davis** (`edavis`) in `Marketing` and **Robert Johnson** in `Accounting`, issuing temporary credentials, clearing lockout flags, and enforcing mandatory password resets at next logon.

![Emily Davis Password Reset](<img width="4032" height="3024" alt="image" src="https://github.com/user-attachments/assets/6478bbb8-fb8f-4da9-ae60-b7983e8197bd" />


---

## 3. Offboarding, Leave Management & Audit Compliance (Ticket #4521)

Processed an HR termination request for **Kevin Martinez** (`kmartinez`) in the `Sales` OU by immediately revoking domain authentication via **Account is disabled** under the **Account** tab.

![Kevin Martinez Account Disabled]<img width="4032" height="3024" alt="image" src="https://github.com/user-attachments/assets/4520d017-34ab-4d24-8686-5b7df19e1b66" />



Logged the offboarding audit trail (`Disabled per HR ticket 4521`) inside the **Description** attribute under the **General** tab to maintain compliance traceability for security audits.

![Kevin Martinez Audit Description]<img width="4032" height="3024" alt="image" src="https://github.com/user-attachments/assets/a6ce952e-5262-4a43-8fc9-cfb52a527b07" />


Restored domain access for **Sarah Thompson** (`Marketing`) upon return from parental leave by re-enabling her existing account, and permanently deprovisioned **Brian Lee's** stale account from the `Disabled Users` OU to reduce attack surface.

---

## 4. Security Groups & Role-Based Access Control (RBAC)

Created and configured Global Security Groups (`Sales Team` and `Marketing Team`) within the `Groups` OU to enforce Role-Based Access Control (RBAC) and centralize permission management across departments.

![Sales Team Security Group]<img width="4032" height="3024" alt="image" src="https://github.com/user-attachments/assets/eb42615e-7bb8-402f-9954-51874cea32d9" />


Administered group memberships across lifecycle events: provisioned **Aisha Patel** and **Emily Davis** into `Marketing Team`, added **Maria Garcia** to `Sales Team`, and revoked **Tom Baker's** `Sales Team` membership following his internal transfer to prevent privilege creep.

---

## 5. Organizational Unit (OU) Governance & Directory Hygiene (Mover)

* **Department Transfer (Mover):** Migrated **Tom Baker** from the `Sales` OU to the `Marketing` OU using ADUC's `Move` operation to align his account with updated departmental Group Policy Objects (GPOs).
* **Stale Object Quarantine:** Relocated **Nina Rossi's** disabled account out of the active `Accounting` OU and into the `Disabled Users` OU.
* **Endpoint Classification:** Reassigned domain-joined workstation **`WS-SALES-07`** from the default `New Computers` container into its proper production OU.
* **OU Architecture:** Created a new top-level **`Interns`** OU under `Server Academy` and migrated intern **Liam Nguyen** into it to establish clean administrative boundaries.
