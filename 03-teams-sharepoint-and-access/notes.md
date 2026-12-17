# Teams and SharePoint: Group-Based File Access

**Objective:** Build a private Finance team, reproduce an access denied error on its files, and fix it through a security group.

## Steps

1. Created a private team named **Finance** in Teams, with David Owen as owner and Sarah Mills as a member. LabAdmin is also an owner, because it created the team.

<img src="Screenshots%203%20-%20File%20Access/t7-s1-teams-created.png" width="700">

*The Finance team's Members tab: two owners (LabAdmin and David Owen) and Sarah Mills as a member.*

2. Opened the SharePoint admin center and found the site Teams created for Finance. It is listed as a private team site, created by the Finance owners from a Microsoft 365 group, with its own group mailbox address.

<img src="Screenshots%203%20-%20File%20Access/t7-s2-site-and-group.png" width="650">

*The Finance site's details panel, showing it is the team's site, backed by a Microsoft 365 group.*

3. Added a test file, `Q4 Finance Result.txt`, to the team's Shared tab, which is the site's document library.
4. Created a security group named **Finance Access** in the Entra admin center, with assigned membership and no members at first.

## INC0010014: Tom cannot open the Finance file

**What pointed to the cause**
Tom's error page was a permissions message, not a not-found or sign-in error, so the question was whether he had any route to the site.

<img src="Screenshots%203%20-%20File%20Access/t7-s3-tom-access-denied.png" width="550">

*Tom's view of the file link: "You need access. You don't have access to this item."*

He was not in the team's member list, and his group memberships in Entra showed only the tenant's general Yahya Lab group, not the Finance group and not Finance Access.

<img src="Screenshots%203%20-%20File%20Access/t7-s4-tom-groups.png" width="650">

*Tom's Groups page in Entra: only the general Yahya Lab group, with no Finance group and no Finance Access.*

The site's permissions showed that access came through the team's own groups, so nothing granted Tom access, and nothing granted Finance Access access either.

**Why this fix**
The site decides who it accepts, and a group is the list of people it accepts. So the fix has two halves. First, I added the Finance Access security group to the Finance Members group on the site, so the site recognises the list.

<img src="Screenshots%203%20-%20File%20Access/t7-s5-sharepoint-acess.png" width="650">

*The site's Finance Members group, now containing Finance Access alongside the team's own Finance Members.*

Second, I added Tom to Finance Access, which puts him on the list.

<img src="Screenshots%203%20-%20File%20Access/t7-s6-tom-finance-access-group.png" width="650">

*Finance Access with Tom Reid as its only member.*

A security group on its own grants nothing until a resource is told to trust it, which is why both halves were needed. After the change, Tom opened the file.

<img src="Screenshots%203%20-%20File%20Access/t7-s7-tom-access-fixed.png" width="600">

*The Q4 Finance Result file open in Tom's session after the change.*

I did both steps as LabAdmin because, as I understand it, changing site permissions and group membership needs rights beyond Helpdesk Administrator. I chose a security group instead of adding Tom to the team so he would not also receive the team's chat, channels, calendar and mailbox. As I understand it, adding the group to the site's Members group gives edit rights across the whole site, while the Visitors group gives read-only access. A technician would confirm with the file's owner whether the user needs to edit or only read, and pick the level to match. With a group, access for future people is also one change in one place: add a person to give it, remove a person to take it away.

**In a real helpdesk**
As I understand it, for a site that belongs to a team, the usual route is to manage access through the team's own membership, and placing a security group in the site's permissions works but is a workaround. Many helpdesks would add Tom to the team. I used the group here because "one group controls access and people are added to it" is the same pattern as group-based licensing. A technician would also confirm who owns the data before granting access to finance files, as the file's owner, here David, would normally approve it.

**The resolved ticket**

<img src="Screenshots%203%20-%20File%20Access/t7-s8-ticket-1.png" width="700">

*INC0010014 resolved, with caller, category and priority.*

<img src="Screenshots%203%20-%20File%20Access/t7-s8-ticket-2.png" width="700">

*Work notes, customer comment and resolution notes for INC0010014.*

## Tools / tech used

- Microsoft Teams (team creation, members and owners)
- SharePoint admin center and SharePoint site permissions
- Entra admin center (user group memberships, security groups)
- ServiceNow personal developer instance

## What I learned

- **A team is one object with several faces.** The team, its Microsoft 365 group and its SharePoint site are the same thing, so membership in the team is what normally decides who can open its files.
- **A site has its own permission groups.** The Finance site has Owners, Members and Visitors groups that line up with the team's roles, which is where I looked to see how access reaches the site.
- **A security group grants nothing by itself.** It only works once the resource is told to trust it, so the fix has two halves: tell the site to accept the group, then put the user in the group.
- **The permission level matters as much as the group.** Adding the group to the site's Members group gives edit rights, and Visitors gives read-only access, so the level should match what the person needs. The group also avoids giving someone the whole team's chat, calendar and mailbox, which joining the team would.
- **For "I can't open this file", check membership before the file.** The admin-side checks (team members, the user's groups, the site's permissions) show who has a route to the site without signing in as the user.
