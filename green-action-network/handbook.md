# MGP Action Network handbook

Copy of the shared handbook doc as of 2026-12-13 (edit and comment there): https://claude.ai/artifact/54JCuwrDgzxFgWBfFrmfDz

How the Maryland Green Party runs its email and actions on Action Network. Phase 1 (by 12/28) covers the basics every admin needs. Each later phase adds the sections for what it introduces.

## Admins and access

MGP has a primary admin and a backup admin with full permissions. Everyone else gets only what their job needs.

| Role | Person | Permissions |
| --- | --- | --- |
| Primary admin | TBD | All, including Group Access and Settings |
| Backup admin | TBD | All, including Group Access and Settings |
| Sender | TBD | Launch Email, Reports |
| Data / import | TBD | Activists, Reports, Advanced Uploads |

Rules:

- Each admin uses their own Action Network login. No shared accounts.
- Every admin turns on 2-factor authentication, and the group requires it in Settings.
- Add or remove admins on the Administrators tab of the group's Manage page. Only the primary and backup admins can change permissions.
- When a role changes hands, the incoming person is added before the outgoing person is removed. Then review everyone's permissions.
- Use an MGP address for admin accounts where possible, so access doesn't leave with a personal inbox.

Sources: [UK Greens on admin permissions](https://support.greenparty.org.uk/portal/en-gb/kb/articles/which-permissions-should-i-enable-for-action-network-administrators), [Action Network new partner steps](https://help.actionnetwork.org/hc/en-us/articles/204518129-I-ve-joined-Action-Network-as-a-partner-Now-what)

## Sending an email

Only people with Launch Email permission send. Every send uses the MGP template and goes through the checklist below.

**Defaults (set once in the group's Email Settings):**

- Sender name: Maryland Green Party (TBD)
- Reply-to: an address on MGP's own domain, never Gmail. It must be added in Email Settings before it can be used.
- Footer: MGP's mailing address (required by CAN-SPAM) and the unsubscribe link
- No "via ActionNetwork.org" suffix on the from line

**How a send works:**

1. Start a new email from the MGP template (Start Organizing > Email).
2. Write the subject, preview text and body. Keep it short, with one clear ask.
3. Choose who gets it: the whole subscribed list, or a report or tag to include or exclude.
4. Send a test to yourself and one other admin. Check it on a phone.
5. Run the checklist, then schedule or send.
6. Two days later, note opens, clicks and unsubscribes in the send log.

**Send checklist:**

- [ ] Subject and preview text read well on a phone
- [ ] Every link works and goes where it should (no shortened links)
- [ ] Images 700px wide or less; email under about 100 KB
- [ ] Unsubscribe link and footer address present
- [ ] Right audience selected, with unsubscribes excluded automatically
- [ ] A second admin has read it

Source: [Action Network deliverability advice](https://help.actionnetwork.org/hc/en-us/articles/18939042392084-Strategies-for-Maintaining-Good-Deliverability)

## Domain and deliverability

MGP's domain carries three DNS records that prove our email is really from us: SPF, DKIM and DMARC. Gmail and Yahoo require all three.

- **Setup:** email support@actionnetwork.org with the reply-to address. They send back the records; whoever controls MGP's DNS adds them; then email support again to verify.
- **Who controls DNS:** TBD. Record their name here, since any change to the domain needs them.
- **After each send:** check the Deliverability Center for bounces and spam complaints. A spike means stop and look before the next send.
- **Inactive people:** don't keep mailing people who haven't opened in 12 months. Action Network suggests a report of non-openers and unsubscribing them on a schedule.

Sources: [Gmail and Yahoo requirements](https://help.actionnetwork.org/hc/en-us/articles/22453842139028-February-2024-Gmail-and-Yahoo-Authentication-Requirements), [deliverability advice](https://help.actionnetwork.org/hc/en-us/articles/18939042392084-Strategies-for-Maintaining-Good-Deliverability)

## The list

People join the list through Action Network forms and actions; we never add anyone who hasn't opted in, and never buy or borrow lists.

- **Signing up:** the website signup form is an Action Network form. New signups get the welcome email automatically.
- **Unsubscribes:** handled by the link in every email. Unsubscribed people stay in the database with their history but are never emailed. Never resubscribe someone by hand.
- **Uploads (bulk adds or changes):** only admins with Advanced Uploads. CSV with one unique email per row, states spelled out in full, names in separate first and last columns. Name the upload clearly. Leave the "BE CAREFUL" boxes unticked unless you mean them. When unsure, stop and ask.
- **Unsubscribe by upload:** tick "unsubscribe activists who match" to suppress a list of people. Never use the delete option: it erases records for good.
- **Tags in use:** TBD after the Mailchimp mapping. List each tag and what it means here, so everyone uses them the same way.

Sources: [uploads](https://help.actionnetwork.org/hc/en-us/articles/203112959), [unsubscribe via upload](https://help.actionnetwork.org/hc/en-us/articles/203113019-Unsubscribing-resubscribing-and-deleting-activists-via-upload), [UK Greens on tagging by upload](https://support.greenparty.org.uk/portal/en-gb/kb/articles/tagging-multiple-activists-using-uploads)

## Backups and records

- **Monthly export:** on the first of each month, an admin downloads the full activist list and saves it, dated, to MGP's shared drive (location TBD).
- **Mailchimp archive:** the full Mailchimp export from the migration is kept in the same place.
- **Logins:** kept in a password manager, never in a doc or email.
- **Send log:** one row per email: date, subject, audience size, opens, clicks, unsubscribes. It's the baseline for judging Phase 2.

## Sections added in later phases

| Phase | Deadline | Sections it adds |
| --- | --- | --- |
| 2a. Prove it works | 1/25 | Send rhythm; running a simple action (survey); basic tags |
| 2b. Build the habit | End of March | Email calendar and roles; segmenting with tags and reports; events and other actions; joint actions with candidates and locals; tracking numbers |
| 2c. Expand | Summer assembly | Onboarding locals and candidates; fundraising and texting, if adopted; handing over roles |

Plan: [MGP email: Mailchimp to Action Network migration plan](https://claude.ai/artifact/JAYkoMezJrnC25KSrnkhyy)
