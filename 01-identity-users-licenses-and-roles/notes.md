# Identity: Users, Licenses and Roles

**Objective:** Create the lab users, give the service desk account a least-privilege admin role, and work three identity tickets (T1 to T3) in ServiceNow from report to resolution.

*Tickets are simulated and logged on behalf of fictional users on a ServiceNow personal developer instance. ServiceNow and Microsoft 365 are not connected, so every fix was done by hand in the Microsoft admin centers. To create the user-side symptoms and confirmations I used the test accounts myself; the work notes are written from the technician's side. Each ticket is written up below.*

## Steps

1. Created five users in the Microsoft 365 admin center and assigned each a Microsoft 365 Business Premium license directly.

   | User | Department | Job title |
   |---|---|---|
   | alex.carter | IT | Service Desk Technician |
   | sarah.mills | HR | HR Coordinator |
   | tom.reid | HR | HR Assistant |
   | david.owen | Finance | Finance Analyst |
   | mark.hughes | Sales | Sales Executive |

   ![Active users list showing the lab users with Microsoft 365 Business Premium assigned](Screenshots%201%20-%20Identity/t1-s1-users-created.png)

   *The lab users, each with a Business Premium license. The list also shows my admin account.*

2. Assigned Alex Carter the **Helpdesk Administrator** role and registered Microsoft Authenticator for him (security defaults force admin accounts to register). Then tested what the role allows: Alex could reset a standard user's password (T1 below), but was blocked from resetting the Global Admin's password and from creating a user.

3. Worked three tickets, each raised in ServiceNow as the user would describe it, investigated, fixed in Microsoft 365, verified and resolved (T1 to T3 below).

## Tickets

### T1 (INC0010005): Sarah can't sign in, forgot password

| Field | Value |
|---|---|
| Short description | Account - Sarah Mills cannot sign in (forgot password) |
| Caller | Sarah Mills |
| Category | Inquiry / Help |
| Impact / Urgency | 3 - Low / 2 - Medium |
| Priority (calculated) | 4 - Low |
| Assignment | Service Desk, moved to In Progress |

**Check:** Entra sign-in log shows two failed sign-ins for sarah.mills with error 50126 (invalid username or password) and "Single-factor authentication" as the requirement.

**Finding:** Wrong password entered. The account was not blocked.

**Action:** Reset Sarah's password as Alex Carter (Helpdesk Administrator), with a temporary password and a forced change at first sign-in.

**Verification:** Signed in as Sarah with the new password and set a permanent one.

**Customer comment:** "Hi Sarah, I've reset your password. Please sign in with the temporary one and choose a new password. Let me know if it still doesn't work."

**Resolution notes:**
- Cause: user entered an incorrect password (Entra sign-in log, error 50126). Account not blocked.
- Fix: password reset by alex.carter (Helpdesk Administrator); temporary password given to user by phone, change required at first sign-in.
- Verification: signed in as the user with the new password and set a permanent one.

![Entra sign-in log detail for Sarah Mills showing status Failure and error code 50126](Screenshots%201%20-%20Identity/t1-s2-sarah-signin-error.png)

*The problem: failure reason and error code 50126 in the sign-in log.*

![Resolved incident INC0010005 showing caller, priority and assignment](Screenshots%201%20-%20Identity/t1-s3-resolved-ticket-1.png)

![INC0010005 notes tab showing the work notes, customer comment and resolution notes](Screenshots%201%20-%20Identity/t1-s3-resolved-ticket-2.png)

*The solution: the resolved ticket, with my check, finding, action and verification in the work notes.*

### T2 (INC0010008): request to remove the old MFA method after a new phone

Under security defaults Sarah was never asked for MFA when she signed in, so I could not reproduce a lockout. I ran this as a request instead: Sarah could sign in the whole time and asked for her old method to be removed.

| Field | Value |
|---|---|
| Short description | Request: Authentication - Remove old MFA method after getting new phone |
| Caller | Sarah Mills |
| Category | Inquiry / Help |
| Impact / Urgency | 3 - Low / 3 - Low |
| Priority (calculated) | 4 - Low |
| Assignment | Service Desk, moved to In Progress |

**Reported:** "I'm getting a new phone. Can you remove my authenticator from my old one so I can set it up on the new one?"

**Check:** Sarah's Authentication methods page shows Microsoft Authenticator (iPhone 11) registered and set as her default sign-in method.

**Action:** LabAdmin assigned Alex the **Authentication Administrator** role for this ticket, instead of using Global Admin. As Alex, I deleted Sarah's old Authenticator method. Sarah then registered Authenticator again as her "new phone" (in the lab, the same handset with a fresh registration).

**Verification:** The re-registered method is listed on Sarah's Authentication methods page and a test approval succeeded.

**Resolution notes:**
- Cause: Sarah's old MFA method (Microsoft Authenticator on previous phone) was still registered on her account after she got a new phone.
- Fix: removed the old Authenticator method as Alex Carter (Authentication Administrator, assigned by LabAdmin during this ticket); Sarah re-registered Authenticator on her new phone.
- Verification: re-registered Authenticator method listed on Sarah's Authentication methods page; test approval succeeded.

![Sarah Mills authentication methods page showing Microsoft Authenticator on an iPhone 11](Screenshots%201%20-%20Identity/t2-s1-authmethod.png)

*The old method still registered on Sarah's account.*

![Delete authentication method confirmation for Microsoft Authenticator (iPhone 11)](Screenshots%201%20-%20Identity/t2-s2-authmethdeleted.png)

*Removing the old method: the confirmation dialog.*

![Incident INC0010008 request to remove the old MFA method, resolved](Screenshots%201%20-%20Identity/t2-s3-resolved-ticket-1.png)

![INC0010008 notes tab showing the resolution notes](Screenshots%201%20-%20Identity/t2-s3-resolved-ticket-2.png)

*The resolved request, with cause, fix and verification in the resolution notes.*

### T3 (INC0010010): Sarah can't open Outlook

To create the fault I removed Sarah's Business Premium license as LabAdmin.

| Field | Value |
|---|---|
| Short description | Outlook - Sarah Mills - cannot open Outlook |
| Caller | Sarah Mills |
| Category | Software (Email) |
| Impact / Urgency | 3 - Low / 1 - High |
| Priority (calculated) | 3 - Moderate |

**Reported:** "Hi, I'm unable to open outlook, I tried refreshing the page and signing-in again but I'm just met with an error page"

**Checks:**
- Outlook on the web shows "Something went wrong", and the error details name `OwaUserHasNoMailboxAndNoLicenseAssignedException`.
- In the Microsoft 365 admin center, Sarah has no license assigned: the Active users list shows her as Unlicensed.

**Finding:** Sarah's Microsoft 365 Business Premium license had been removed, so she had no mailbox access.

**Action:** Assigned Microsoft 365 Business Premium to Sarah as LabAdmin.

**Verification:** Her account shows Business Premium assigned, and Sarah confirmed Outlook on the web opens her mailbox.

**Customer comment:** "Hi Sarah, your Microsoft 365 license had been removed, which stopped Outlook opening. I have restored it. It can take up to 15 minutes to take effect. Please close and reopen Outlook and let me know if it still does not work."

**Resolution notes:**
- Cause: Sarah's Microsoft 365 Business Premium license had been removed, so she had no mailbox access.
- Fix: reassigned the license as LabAdmin.
- Verification: Sarah confirmed her mailbox opens after the license was restored.

![Outlook on the web error page showing OwaUserHasNoMailboxAndNoLicenseAssignedException](Screenshots%201%20-%20Identity/t3-s1-outlook-error.png)

*The problem as the user sees it, with the cause named in the error details.*

![Microsoft 365 admin center active users list showing Sarah Mills as Unlicensed](Screenshots%201%20-%20Identity/t3-s2-nolicence.png)

*Confirming the cause: Sarah has no license.*

![Sarah Mills licenses and apps panel with Microsoft 365 Business Premium assigned and changes saved](Screenshots%201%20-%20Identity/t3-s3-licence-fix.png)

*The fix: Business Premium assigned again.*

![Incident INC0010010 showing the Outlook ticket for Sarah Mills, resolved](Screenshots%201%20-%20Identity/t3-s4-resolved-ticket-1.png)

![INC0010010 notes tab showing the work notes, customer comment and resolution notes](Screenshots%201%20-%20Identity/t3-s4-resolved-ticket-2.png)

*The resolved ticket.*

## Tools / tech used

- Microsoft 365 admin center
- Microsoft Entra admin center (sign-in logs, authentication methods, roles)
- Microsoft 365 Business Premium (30-day trial tenant)
- Microsoft Authenticator
- Outlook on the web
- ServiceNow personal developer instance (incidents, work notes, customer comments, resolution notes)

## What I learned

- **A license and a role are different things.** A license gives a user a product, like a mailbox. A role gives administrative power. T3 was a missing license, and Alex's limits in step 2 were about his role.
- **Least privilege.** Helpdesk Administrator can reset a standard user's password, but not the Global Admin's, and it can't create users. A service desk account therefore can't be used to take over the tenant. For T2 I gave Alex one extra role instead of making him Global Admin.
- **The sign-in log says why a sign-in failed.** Error 50126 means the credentials were wrong, not that the account was blocked or that MFA failed, so the right fix was a password reset, not unblocking anything.
- **An MFA reset means removing the old method** so the user can register a new one. A password reset would not have fixed it.
- **My tenant didn't prompt standard users for MFA at sign-in.** As I understand it, security defaults only prompt standard users when a sign-in looks unusual or risky. That is why I couldn't reproduce a lost-phone lockout and ran T2 as a request. In a tenant that enforces MFA for everyone, the same situation would lock the user out. I didn't test that.
- **Users see very little; admins can read more.** In T3 the user only sees "Something went wrong", but the error details and the admin center together show the cause.
- **Work notes are internal and comments go to the user.** I kept the technical detail in the work notes and wrote the customer comments in plain English.
