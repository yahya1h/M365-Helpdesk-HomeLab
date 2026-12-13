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

   ![Active users list showing the lab users with Microsoft 365 Business Premium assigned](screenshots/t1-s1-users-created.png)

   *The lab users, each with a Business Premium license. The list also shows my admin account.*

2. Assigned Alex Carter the **Helpdesk Administrator** role and registered Microsoft Authenticator for him (security defaults force admin accounts to register). Then tested what the role allows: Alex could reset a standard user's password (T1 below), but was blocked from resetting the Global Admin's password and from creating a user.

3. Worked three tickets, each raised in ServiceNow as the user would describe it, investigated, fixed
