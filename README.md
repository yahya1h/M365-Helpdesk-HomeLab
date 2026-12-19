# M365-Helpdesk-HomeLab

A cloud-only Microsoft 365 helpdesk lab built in a Business Premium trial tenant, with every scenario raised and resolved as a ticket in a ServiceNow personal developer instance. No virtual machine, no local software: everything was done in the browser.

The lab follows the day-to-day work of an entry-level Microsoft 365 service desk: managing identities and licenses, fixing access and mail problems, and running joiner and leaver procedures. Each topic has its own folder with step-by-step notes, screenshots and the tickets that were worked in that area.

## Lab environment

| Component | Detail |
|---|---|
| Microsoft 365 | Business Premium trial tenant (Entra ID, Exchange Online, Teams, SharePoint, OneDrive, Defender) |
| Ticketing | ServiceNow Personal Developer Instance |
| Users | Six fictional users across IT, HR, Finance and Sales |
| Admin model | Global Administrator for tenant setup; a service desk technician account holding only the roles needed for the job (least privilege) |

## Skills demonstrated

| Area | What was done |
|---|---|
| Users and licenses | Created users with job title and department, assigned and removed licenses, diagnosed a missing-license fault |
| Admin roles | Delegated Helpdesk Administrator and Authentication Administrator to a technician account and tested what each role can and cannot do |
| Sign-in troubleshooting | Read Entra sign-in logs to find the reason and error code behind failed sign-ins |
| MFA | Removed an old authentication method and re-registered a new one after a phone change |
| Password resets | Reset a user's password as a delegated technician |
| Exchange Online | Created a shared mailbox, granted Full Access and Send As, used message trace, released a message from quarantine |
| Teams and SharePoint | Built a private team, traced the connected SharePoint site and group, tested access denied, granted access through a security group |
| Group-based licensing | Assigned licenses through a security group so a new starter is licensed by group membership |
| Joiner and leaver | Ran an ordered new-starter checklist and an ordered leaver checklist, including mailbox conversion, manager access and account deletion |
| ServiceNow | Logged, prioritised, worked and resolved incidents and service requests with work notes, customer updates and resolution notes |

## Contents

| Folder | Topic |
|---|---|
| [01-identity-users-licenses-and-roles](./01-identity-users-licenses-and-roles) | Tenant setup, users, licenses, admin roles, password reset, MFA reset, sign-in logs |
| [02-exchange-shared-mailbox-and-quarantine](./02-exchange-shared-mailbox-and-quarantine) | Shared mailbox, message trace, quarantine release |
| [03-teams-sharepoint-and-access](./03-teams-sharepoint-and-access) | Teams, SharePoint permissions, access through a security group |
| [04-group-licensing-joiner-and-leaver](./04-group-licensing-joiner-and-leaver) | Group-based licensing, new starter and leaver procedures |

Each folder contains a `notes.md` (objective, steps with screenshots, tools used, what I learned) and a screenshots folder.

## Ticket index

Tickets were raised in ServiceNow before being fixed, and written up in the `notes.md` of the topic folder where they were completed. Requests were logged as incidents with the category Inquiry / Help and a `REQUEST:` prefix.

| Ticket | ServiceNow no. | Type | Summary | Folder |
|---|---|---|---|---|
| T1 | INC0010005 | Incident | User forgot password and cannot sign in | 01 |
| T2 | INC0010008 | Request | Remove old MFA method after a new phone | 01 |
| T3 | INC0010010 | Incident | User cannot open Outlook (license removed) | 01 |
| T4 | INC0010011 | Request | Shared mailbox for HR | 02 |
| T5/T6 | INC0010012 | Incident | Supplier email missing (held in quarantine, traced and released) | 02 |
| T7 | INC0010014 | Incident | User cannot open the Finance file | 03 |
| T8 | INC0010016 | Request | New starter setup | 04 |
| T9 | INC0010017 | Request | Leaver processing | 04 |

## How tickets were handled

Every ticket followed the same routine: log it as the user would describe it, set impact and urgency, assign it to the Service Desk group, record the useful checks in the work notes, fix the issue in the Microsoft 365 admin centers, verify the fix, update the user in plain English and resolve it with a resolution note. Screenshots are paired as problem, solution and the resolved ticket, so each one shows the symptom, the fix and the record.

## Limitations

- Trial tenant: it expires after the trial period and is not a production environment.
- Cloud only: no hybrid identity or on-premises Active Directory sync.
- No device management: Intune, Windows device and desktop client troubleshooting are not covered.
- Simulated tickets: users and scenarios are fictional, and test sign-ins were used in the lab to create symptoms.
- ServiceNow and Microsoft 365 are not integrated. Tickets were worked by hand, as a service desk technician would when the two systems are separate.
