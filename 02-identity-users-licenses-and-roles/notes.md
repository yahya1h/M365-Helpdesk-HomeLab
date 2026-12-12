# Identity: Users, Licenses and Roles

**Objective:** Create the lab users, give the service desk account a least-privilege admin role, and work three identity tickets (T1 to T3) in ServiceNow from report to resolution.

*Tickets are simulated and logged on behalf of fictional users on a ServiceNow personal developer instance. ServiceNow and Microsoft 365 are not connected, so every fix was done by hand in the Microsoft admin centers. To create the user-side symptoms and confirmations I used the test accounts myself; the work notes are written from the technician's side. Full ticket write-ups are in `06-servicenow-tickets-problem-and-knowledge/tickets.md`.*

## Steps

1. Created five users in the Microsoft 365 admin center and assigned each a Microsoft 365 Business Premium license directly.

   | User | Department | Job title |
   |---|---|---|
   | alex.carter | IT | Service Desk Technician |
   | sarah.mills | HR | HR Coordinator |
   | tom.reid | HR | HR Assistant |
   | david.owen | Finance | Finance Analyst |
   | mark.hughes | Sales | Sales Executive |

   ![Active users list showing the lab users with Microsoft 365 Business Premium assigned](screenshots/t1-s1-users-created.png)

   *The lab users, each with a Business Premium license. The list also shows my admin account.*

2. Assigned Alex Carter the **Helpdesk Administrator** role and registered Microsoft Authenticator for him (security defaults force admin accounts to register). Then tested what the role allows: Alex could reset a standard user's password (T1 below), but was blocked from resetting the Global Admin's password and from creating a user.

   <!-- TODO: add the role test screenshot (error text visible) and a screenshot of Alex's assigned roles, then delete this comment -->

3. **T1 (INC0010005): "I forgot my password and can't sign in."** Raised the ticket as Sarah would describe it, assigned it to Service Desk and moved it to In Progress. In the Entra sign-in log, Sarah's failed sign-ins show error 50126 (invalid username or password) with "Single-factor authentication" as the requirement. The account was not blocked, so the problem was the password.

   ![Entra sign-in log detail for Sarah Mills showing status Failure and error code 50126](screenshots/t1-s2-sarah-signin-error.png)

   *The problem: failure reason and error code 50126 in the sign-in log.*

4. Reset Sarah's password as Alex (Helpdesk Administrator) with a temporary password and a forced change at first sign-in. Signed in as Sarah, set a permanent password, posted a plain-English comment to her and resolved the ticket. Priority calculated as 4 - Low (impact 3, urgency 2).

   ![Resolved incident INC0010005 showing caller, priority and assignment](screenshots/t1-s3-resolved-ticket-1.png)

   ![INC0010005 notes tab showing the work notes, customer comment and resolution notes](screenshots/t1-s3-resolved-ticket-2.png)

   *The solution: the resolved ticket, with my check, finding, action and verification in the work notes.*

5. **T2 (INC0010008): request to remove the old MFA method after getting a new phone.** Under security defaults Sarah was never asked for MFA when she signed in, so I could not reproduce a lockout. I ran this as a request instead: Sarah could sign in the whole time and asked for her old method to be removed. Her Authentication methods page showed Microsoft Authenticator (iPhone 11) as her default method.

   ![Sarah Mills authentication methods page showing Microsoft Authenticator on an iPhone 11](screenshots/t2-s1-authmethod.png)

   *The old method still registered on Sarah's account.*

6. LabAdmin assigned Alex the **Authentication Administrator** role for this ticket, instead of using Global Admin. As Alex, I deleted Sarah's old Authenticator method. Sarah then registered Authenticator again as her "new phone" (in the lab, the same handset with a fresh registration) and a test approval succeeded. Priority calculated as 4 - Low (impact 3, urgency 3).

   ![Delete authentication method confirmation for Microsoft Authenticator (iPhone 11)](screenshots/t2-s2-authmethdeleted.png)

   *Removing the old method: the confirmation dialog.*

   ![Incident INC0010008 request to remove the old MFA method, resolved](screenshots/t2-s3-resolved-ticket-1.png)

   ![INC0010008 notes tab showing the resolution notes](screenshots/t2-s3-resolved-ticket-2.png)

   *The resolved request, with cause, fix and verification in the resolution notes.*

7. **T3 (INC0010010): "I can't open Outlook."** To create the fault I removed Sarah's Business Premium license as LabAdmin. Outlook on the web then showed "Something went wrong", and the error details name `OwaUserHasNoMailboxAndNoLicenseAssignedException`.

   ![Outlook on the web error page showing OwaUserHasNoMailboxAndNoLicenseAssignedException](screenshots/t3-s1-outlook-error.png)

   *The problem as the user sees it, with the cause named in the error details.*

8. Raised the ticket from what Sarah would see. From the admin side, the Active users list showed Sarah as Unlicensed, which matched the error. I restored the license as LabAdmin, Sarah confirmed her mailbox opened, and I resolved the ticket with a plain-English comment. Priority calculated as 3 - Moderate (impact 3, urgency 1).

   ![Microsoft 365 admin center active users list showing Sarah Mills as Unlicensed](screenshots/t3-s2-nolicence.png)

   *Confirming the cause: Sarah has no license.*

   ![Sarah Mills licenses and apps panel with Microsoft 365 Business Premium assigned and changes saved](screenshots/t3-s3-licence-fix.png)

   *The fix: Business Premium assigned again.*

   ![Incident INC0010010 showing the Outlook ticket for Sarah Mills, resolved](screenshots/t3-s4-resolved-ticket-1.png)

   ![INC0010010 notes tab showing the work notes, customer comment and resolution notes](screenshots/t3-s4-resolved-ticket-2.png)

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
