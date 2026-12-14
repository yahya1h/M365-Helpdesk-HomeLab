# Exchange Online: Shared Mailbox, Message Trace and Quarantine

**Objective:** Set up and verify a shared mailbox for HR, and diagnose a missing supplier email using message trace and quarantine.

## Steps

1. Created a shared mailbox named **HR Inquiries** with the alias `hrinquiries`, on the tenant's onmicrosoft.com domain.

![HR Inquiries shared mailbox created](Screenshots%202%20-%20Email/t4-s1-shared-mailbox-created.png)
*The HR Inquiries shared mailbox in the mailbox list, with its Delegation tab open.*

2. Added Sarah Mills and Tom Reid as members, then checked the Delegation tab. Both **Send as** and **Read and manage (Full Access)** list two delegates.

![Mailbox delegation settings](Screenshots%202%20-%20Email/t4-s2-mailbox-delegate.png)
*Delegation tab showing two delegates under both Send as and Read and manage.*

3. Created a mail flow rule named **Test hold rule** that sends messages with `QUARANTINE TEST` in the subject to quarantine, so I could reproduce a held email.

## INC0010011: Shared mailbox for HR enquiries

**What pointed to the right setup**
HR wanted one inbox that Sarah and Tom could both read and reply from, with replies coming from a single HR identity instead of from one person. That rules out a distribution list, which only forwards copies to members and has no inbox of its own, and a Microsoft 365 group, which adds files and a team the request never asked for.

**Why this fix**
A shared mailbox is the smallest thing that meets the request. I created it and added the members as LabAdmin because, as I understand it, creating mailboxes needs an Exchange admin role beyond Helpdesk Administrator. Adding members gave them Read and manage and Send as, which are separate permissions: the first lets them open the mailbox, and the second lets them send as it. Only a send test proves the second one, so Sarah sent a test message from HR Inquiries to Alex, and Alex's inbox showed HR Inquiries as the sender. That is how Send as looks. Send on behalf would have shown Sarah sending on behalf of the mailbox. The mailbox had not appeared in Sarah's folder list automatically, so she added it with **Add shared folder or mailbox**.

**In a real helpdesk**
As I understand it, a technician would check the delegation settings from the admin side and let the user confirm it works on her end, rather than signing in as her. Larger companies usually add a security group as the member instead of named people, so access follows group membership. Confusion between Send as and Send on behalf is a common source of tickets, because recipients see a different sender depending on which one was granted.

![Test message from HR Inquiries received by Alex](Screenshots%202%20-%20Email/t4-s3-hr-inquiries-email-sentproof.png)
*Alex's inbox showing the test message with HR Inquiries as the sender.*

![INC0010011 resolved, top section](Screenshots%202%20-%20Email/t4-s4-ticket-1.png)
*INC0010011 resolved, with caller, category and priority.*

![INC0010011 resolved, notes](Screenshots%202%20-%20Email/t4-s4-ticket-2.png)
*Work notes, customer comment and resolution notes for INC0010011.*

## INC0010012: Supplier email not arriving

**What pointed to the cause**
Tom had no bounce, and the message was in neither his inbox nor his junk folder, so there was nothing on the sender's or recipient's side to go on. Message trace gave the answer: the supplier message showed **Quarantined**, while a normal internal message to Tom in the same trace showed **Delivered**. That ruled out a delivery failure. The message had arrived and been held. The quarantine entry confirmed it, showing the reason as a transport rule.

**Why this fix**
Because the message was sitting in quarantine, releasing it to Tom delivered it, and the supplier did not need to resend. I released it as LabAdmin because, as I understand it, quarantine and mail flow sit in Exchange and Defender roles beyond Helpdesk Administrator. A new trace afterwards showed the status change from Quarantined to Delivered, which confirmed the release worked.

**In a real helpdesk**
As I understand it, the quarantine reason decides whether releasing is safe. A message held by a mail flow rule is a policy decision, but one held as spam, phishing or malware should be checked with whoever owns security before it goes to the user. Messages held by a mail flow rule are, as I understand it, visible to admins only, so the user cannot release them and the ticket has to come to someone with the right role.

![Message trace showing the quarantined message](Screenshots%202%20-%20Email/t5_6-messagetrace-problem.png)
*Trace results: the supplier message is Quarantined, the internal message is Delivered.*

![Quarantine details for the supplier message](Screenshots%202%20-%20Email/t5_6-defender-error.png)
*Quarantine details showing the reason as a transport rule and the policy name.*

![Message trace after release](Screenshots%202%20-%20Email/t5_6-messagetrace-fix.png)
*Trace after release: both messages show Delivered.*

![INC0010012 resolved, top section](Screenshots%202%20-%20Email/t5_6-ticket-1.png)
*INC0010012 resolved, with caller, category and priority.*

![INC0010012 resolved, notes](Screenshots%202%20-%20Email/t5_6-ticket-2.png)
*Work notes, customer comment and resolution notes for INC0010012.*

## Tools / tech used

- Exchange admin center (mailboxes, delegation, mail flow rules, message trace)
- Microsoft Defender portal (quarantine)
- Outlook on the web
- ServiceNow personal developer instance

## What I learned

- **Read and manage and Send as are separate permissions.** Opening a mailbox does not mean you can send as it, which is why I tested sending and checked the sender from the recipient's side.
- **A shared mailbox, a distribution list and a Microsoft 365 group solve different problems.** A shared mailbox is one inbox with one outgoing identity. A distribution list only forwards copies. A group adds files and a team. Choosing the smallest one that fits the request avoids over-building.
- **"Missing email" is not always a delivery failure.** The trace status separates mail that failed from mail that arrived and was held, and that decides whether the fix is a resend or a release.
- **The quarantine reason matters before releasing.** A policy hold and a threat detection look the same in the list but call for different decisions.
- **New shared mailboxes do not always map into a user's folder list straight away.** Adding the mailbox manually with its address is the quick fix and avoids waiting on propagation.
