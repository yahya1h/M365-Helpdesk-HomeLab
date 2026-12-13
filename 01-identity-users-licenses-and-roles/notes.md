# Identity: Users, Licenses and Roles

**Objective:** Create the lab users, give the service desk account a least-privilege admin role, and work three identity tickets (T1 to T3) in ServiceNow from report to resolution.

*Tickets are simulated and logged on behalf of fictional users on a ServiceNow personal developer instance. ServiceNow and Microsoft 365 are not connected, so every fix was done by hand in the Microsoft admin centers. To create the user-side symptoms and confirmations I used the test accounts myself; the work notes are written from the technician's side. The screenshots show each ticket record, and the sections below explain the reasoning behind it.*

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

3. Worked three tickets, each raised in ServiceNow as the user would describe it, investigated, fixed in Microsoft 365, verified and resolved.

## Tickets

### T1 (INC0010005): Sarah can't sign in, forgot password

"I can't sign in" could mean several things: a wrong password, an expired password, a blocked account, a failed MFA prompt or a missing license. The sign-in log narrows it down in one look. Error 50126 is Entra saying the username or password didn't validate, and the authentication requirement of single-factor shows Sarah never got as far as MFA. That rules out a blocked account and an MFA problem, so the account itself was fine and only the password needed fixing.

**Why this fix:** I reset the password to a temporary one with a forced change at first sign-in, so the only person who ever knows the permanent password is Sarah. Alex could do this because Helpdesk Administrator covers password resets for standard users, which is the least privilege the task needs. He couldn't do the same for the Global Admin (step 2).

**In a real helpdesk:** I'd confirm the caller's identity first, for example with a callback to a number on file, because password resets are exactly what attackers ask helpdesks for. The temporary password should reach the user through a channel an attacker wouldn't control, not by email to the account being reset. Many companies also let users reset their own passwords through self-service password reset, which removes most of these tickets. I didn't set that up in this lab.

![Entra sign-in log detail for Sarah Mills showing status Failure and error code 50126](Screenshots%201%20-%20Identity/t1-s2-sarah-signin-error.png)

*The problem: failure reason and error code 50126 in the sign-in log.*

![Resolved incident INC0010005 showing caller, priority and assignment](Screenshots%201%20-%20Identity/t1-s3-resolved-ticket-1.png)

![INC0010005 notes tab showing the work notes, customer comment and resolution notes](Screenshots%201%20-%20Identity/t1-s3-resolved-ticket-2.png)

*The solution: the resolved ticket.*

### T2 (INC0010008): request to remove the old MFA method after a new phone

Under security defaults Sarah was never asked for MFA when she signed in, so I could not reproduce a lockout. I ran this as a request instead: Sarah could sign in the whole time and asked for her old method to be removed.

**What I checked:** Sarah's Authentication methods page lists each registered method with its device and last-used date. That is how you confirm which registration is the old one, which matters when a user has more than one method and you must remove the right one.

**Why this fix:** I deleted the single old method, not the broader "Require re-register" option, because it removes exactly what the ticket asks for and the result is visible straight away. Sarah then registered Authenticator again as her "new phone" (in the lab, the same handset with a fresh registration).

**Why Authentication Administrator:** LabAdmin gave Alex that role for this ticket instead of making him a Global Admin. That keeps to least privilege: one extra role for one task. In a real company the role would normally already be assigned by an admin.

**In a real helpdesk:** Removing someone's second factor is one of the riskier things a helpdesk does, because it is exactly what an attacker would want, so identity verification matters even more here than for a password reset. In a tenant that enforces MFA for everyone, a real lost-phone ticket would also be urgent, because the user is locked out until a new method is registered. As I understand it, a Temporary Access Pass is the usual way to let them in to register one. I didn't set that up or test it.

![Sarah Mills authentication methods page showing Microsoft Authenticator on an iPhone 11](Screenshots%201%20-%20Identity/t2-s1-authmethod.png)

*The old method still registered on Sarah's account.*

![Delete authentication method confirmation for Microsoft Authenticator (iPhone 11)](Screenshots%201%20-%20Identity/t2-s2-authmethdeleted.png)

*Removing the old method: the confirmation dialog.*

![Incident INC0010008 request to remove the old MFA method, resolved](Screenshots%201%20-%20Identity/t2-s3-resolved-ticket-1.png)

![INC0010008 notes tab showing the resolution notes](Screenshots%201%20-%20Identity/t2-s3-resolved-ticket-2.png)

*The resolved request.*

### T3 (INC0010010): Sarah can't open Outlook

To create the fault I removed Sarah's Business Premium license as LabAdmin.

**What pointed to the cause:** The message Sarah sees, "Something went wrong", says nothing useful, but the details underneath name `OwaUserHasNoMailboxAndNoLicenseAssignedException`. It also shows where the failure happened: the error comes from Outlook on the web itself, so Sarah had already signed in. That ruled out the password and MFA causes from T1 and T2 and left licensing. The Active users list showing Sarah as Unlicensed confirmed it.

**Why this fix:** A license is what gives a user a mailbox and the Office apps, so restoring the license restores them. Nothing about her account, password or roles needed to change.

**In a real helpdesk:** I'd check Service health before touching the account, because "Outlook won't open" can also be an outage affecting many users. License changes usually belong to an admin role with licensing permissions, so the ticket might need escalating. Changes can also take a few minutes to apply, so I'd ask the user to retry before assuming the fix failed. Here I confirmed the result myself with the test account, where a real user would confirm it.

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

- **The same complaint can fail at different layers.** "Sarah can't get in" was a wrong password in T1, a stale MFA method in T2 and a missing license in T3. Each leaves different evidence, so I read the evidence before choosing a fix.
- **A license and a role are different things.** A license gives a user a product, like a mailbox. A role gives administrative power. T3 was a missing license, and Alex's limits in step 2 were about his role.
- **Tenant defaults decide what you can test.** My tenant didn't prompt standard users for MFA at sign-in. As I understand it, security defaults only prompt standard users when a sign-in looks unusual or risky. That is why I couldn't reproduce a lost-phone lockout and ran T2 as a request. In a tenant that enforces MFA for everyone, the same situation would lock the user out. I didn't test that.
- **Work notes are internal and comments go to the user.** I kept the technical detail in the work notes and wrote the customer comments in plain English.
