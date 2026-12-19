# Day 4: Group-based licensing, new starter and leaver

**Objective:** License a new starter through a security group, then complete a leaver request in an order that keeps the mailbox and files safe.

## INC0010016: New starter account for Lucy Bell

### Submitted ticket

Sarah (HR) asked for a Sales starter to have an account with email and file storage.

<img src="Screenshots%204%20-%20LifeCycle/t8-s4-ticket-1.png" width="700">

*INC0010016: caller, category, impact, urgency, priority and description. The State reads Closed because this screenshot was taken after the ticket was resolved.*

### Steps taken

1. I created a security group called `Sales Licensed` and assigned Business Premium to it in the Microsoft 365 admin center. I did this first so that a starter would be licensed by joining one group, instead of someone having to remember to tick a licence on each new user. As I understand it, this also means a licence change is made once for the whole group.

<img src="Screenshots%204%20-%20LifeCycle/t8-s1-group-license-config.png" width="650">

*The Sales Licensed security group in the Entra groups list. The licence it grants is shown in step 4.*

2. I searched Active users for Lucy to make sure no account already existed. I did this so I would not create a duplicate. There was none.

3. I created `lucy.bell` (job title Sales Executive, department Sales) as LabAdmin, with her location set to United Kingdom and no licence. I used LabAdmin because Alex, with the Helpdesk Administrator role, was blocked from creating users when I tested it on Day 1. I left the licence off so that any licence she received would have to come from the group. I set the location because, as I understand it, group licensing needs a location on the user.

<img src="Screenshots%204%20-%20LifeCycle/t8-s2-lucy-no-license.png" width="650">

*Lucy's Licenses and apps tab with the location set and Licenses (0), Business Premium unticked.*

4. I added Lucy to `Sales Licensed` and checked her licence in Entra. This one membership change was the only thing that licensed her, which is what shows the group is doing the work.

<img src="Screenshots%204%20-%20LifeCycle/t8-s3-lucy-inherited-license.png" width="700">

*Business Premium shown as Active, with the assignment path Inherited (Sales Licensed).*

5. I signed in as Lucy and checked that her mailbox and OneDrive opened, then signed in as Alex and sent her a welcome email, which arrived in her inbox. I tested from her side because an assigned licence only shows what was set. It does not prove the services work.

### Resolved ticket

I resolved it with the code Resolved by request, wrote a work note recording my checks, and added a plain-English comment for Sarah.

<img src="Screenshots%204%20-%20LifeCycle/t8-s5-ticket-2.png" width="700">

*INC0010016: work notes, customer comment and resolution.*

**In a real helpdesk:** As I understand it, the temporary password would go to HR or the manager by a secure route and would never be written in the ticket.

## INC0010017: Mark Hughes leaving today

### Submitted ticket

Sarah asked me to secure Mark's account and make sure Alex could access his mailbox and files. Alex stands in here for Mark's manager. As I understand it, in a real company access would go to the manager or whoever HR names, and the request would say so.

<img src="Screenshots%204%20-%20LifeCycle/t9-s8-ticket-1.png" width="700">

*INC0010017: caller, category, impact, urgency, priority and description. The State reads Closed because this screenshot was taken after the ticket was resolved.*

### Steps taken

1. Before raising the ticket, I signed in as Mark and uploaded a dummy file, `Sales Handover Notes.txt`, to his OneDrive. I did this because a OneDrive only exists once it has been used, and I needed data to hand over.

2. I blocked Mark's sign-in in the Microsoft 365 admin center. I did this first so that access stops before I touch anything else.

<img src="Screenshots%204%20-%20LifeCycle/t9-s1-block-signin.png" width="650">

*The Block sign-in panel confirming Mark is blocked and will be signed out within 60 minutes.*

3. I signed him out of all sessions, reset his password to an auto-generated one that I did not share, and deleted the Microsoft Authenticator method shown on his Authentication methods page in Entra. Blocking stops new sign-ins, signing out ends open sessions, and the reset and method removal take away his other ways back in. As I understand it, this matters if the block is ever lifted.

4. I converted his mailbox to a shared mailbox. I did this before removing his licence because the mail needs to be kept, and as I understand it, a mailbox without a licence is at risk of being lost, while a shared mailbox does not need one.

<img src="Screenshots%204%20-%20LifeCycle/t9-s2-convert-shared.png" width="700">

*Mark Hughes shown as a Shared mailbox in the Exchange admin center.*

5. In the Exchange admin center, under Delegation, I gave Alex Read and manage (Full Access) on the mailbox. This lets the person taking over reach the mail without ever knowing Mark's password.

<img src="Screenshots%204%20-%20LifeCycle/t9-s3-alex-mailbox-access.png" width="700">

*Manage mailbox delegation for Mark's mailbox (selected in the list behind), with Alex listed.*

6. In the SharePoint admin center under User profiles, I opened Mark's site collection owners. The dialog would not save with Mark's entries in it, so I replaced them with Alex. Alex is now the primary administrator and is listed as an administrator, and the lab admin account stayed listed. The mailbox and the files are separate permissions in separate admin centers, so the OneDrive needed its own step.

<img src="Screenshots%204%20-%20LifeCycle/t9-s4-alex-onedrive-access.png" width="700">

*Alex Carter set as primary site collection administrator and listed as an administrator.*

7. Signed in as Alex, I opened Mark's OneDrive and found his file. I tested it because a permission setting only shows what was set, and opening the files shows it works.

<img src="Screenshots%204%20-%20LifeCycle/t9-s5-alex-opens-onedrive.png" width="700">

*Sales Handover Notes.txt, last modified by Mark Hughes, visible in Alex's session.*

8. Still as Alex, I added Mark's shared mailbox in Outlook on the web and opened its inbox, for the same reason.

<img src="Screenshots%204%20-%20LifeCycle/t9-s6-alex-opens-mailbox.png" width="700">

*Mark's shared mailbox open in Alex's Outlook, showing a test email sent from Alex to Mark.*

9. I checked Mark's Groups page in Entra. Only the Yahya Lab Microsoft 365 group was listed, and I removed him from it. I did this after the handover because group membership carries access, and cleanup should not get in the way of securing the data.

10. I removed his Business Premium licence. His mailbox was already shared by then, so the seat could be freed.

11. I deleted his user account last, because deleting removes the mailbox as well. As I understand it, the mailbox stays recoverable for about 30 days, and a real company would normally keep the blocked, unlicensed account for as long as the shared mailbox is needed. I deleted him here only to complete the checklist.

<img src="Screenshots%204%20-%20LifeCycle/t9-s7-deleted-users.png" width="650">

*Mark Hughes listed under Deleted users.*

### Resolved ticket

I resolved it with the code Resolved by request, wrote a work note, and added a plain-English comment for Sarah.

<img src="Screenshots%204%20-%20LifeCycle/t9-s9-ticket-2.png" width="700">

*INC0010017: work notes, customer comment and resolution.*

**Correction to the work note in this screenshot:** I submitted the work note without editing it to match what I actually saw, so some lines in it are wrong. Mark's Authentication methods page showed Microsoft Authenticator registered and I removed it, so Check 2 should not say none were registered. His Groups page showed only the Yahya Lab group and I removed him from it, so Check 3 should not say none were found. I deleted his account and did not restore it, so the "restored him from Deleted users" line and the Verification line about the restored account are not accurate. I also replaced Mark with Alex as primary site collection administrator of his OneDrive, which is more than "made Alex a site collection owner". The steps above are the accurate record. Alex opening the OneDrive file and the shared mailbox did happen.

**In a real helpdesk:** As I understand it, a real company would also retire or wipe his device in Intune and collect the hardware, and handle email forwarding, ownership of any team or site he owned, and other systems.

## New starter checklist

1. Search Active users for the person. This avoids creating a duplicate account.
2. Create the account with the location set and no licence. The licence should come only from the group.
3. Add the user to the group for their department. One membership change licenses them.
4. Check the licence shows as inherited from the group. An assigned licence is not proof the services work, so the next step tests them.
5. Sign in as the new starter and confirm the mailbox and OneDrive open. This proves the account works from their side.
6. Send a welcome email to confirm mail delivery to the new address.

## Leaver checklist

1. Block sign-in and sign out of all sessions first. This stops access before anything else is touched, and the block panel says open sessions end within 60 minutes.
2. Reset the password to a random one and remove the MFA methods. As I understand it, this closes the ways back in if the block is ever lifted.
3. Convert the mailbox to a shared mailbox before removing the licence. As I understand it, a mailbox without a licence is at risk of being lost, while a shared mailbox does not need one.
4. Give the manager access to the mailbox, so they reach the mail without ever having the leaver's password.
5. Give the manager access to the OneDrive. The mailbox and the files are separate permissions in separate admin centers, so each needs its own step.
6. Remove the user from groups and teams. As I understand it, group membership carries access, and this follows the handover so cleanup cannot get in the way of it.
7. Remove the licence. The mailbox is already shared, so the seat can be freed.
8. In a real company, the device would be retired or wiped in Intune and the hardware collected.
9. Delete the user last. As I understand it, deletion also removes the mailbox, so it comes after the handover is confirmed.

## Tools / tech used

- Microsoft Entra admin center
- Microsoft 365 admin center
- Exchange admin center
- SharePoint admin center
- Outlook on the web and OneDrive
- ServiceNow personal developer instance

## What I learned

- A licence given through a group shows in Entra as Inherited with the group's name, so a missing or unexpected licence can be traced by checking whether it was assigned directly or came from a group. Entra's own page said assignments are changed in the Microsoft 365 admin center.
- Blocking sign-in does not touch the data. The panel said it would not stop the account receiving mail and does not delete anything, so the mailbox and files need their own steps.
- Mailbox and OneDrive access are separate permissions in separate admin centers (Full Access in Exchange, site collection administrator in SharePoint), so a manager can have one and not the other.
- Opening the files and the mailbox as Alex proved the handover worked. A permission screen on its own only shows what was set, not that it works.
- The order is the point of a leaver. The mailbox is converted before the licence goes and the account is deleted last, because those two steps are the ones that put the mail at risk.
