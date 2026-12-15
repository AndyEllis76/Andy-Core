# MGP email: Mailchimp to Action Network migration plan

Copy of the shared plan doc as of 2026-12-13 (edit and comment there): https://claude.ai/artifact/JAYkoMezJrnC25KSrnkhyy

## Why we're moving

MGP moves its email from Mailchimp to Action Network by December 28. The [Movement plan](https://actionnetwork.org/get-started/) starts at $15 a month for the first 12,000 emails, then $1.25 per 1,000. It gives MGP:

- Signup capture that feeds one list, with tags and action-based queries
- Actions (petitions, surveys, events, forms) that give people a way to get involved
- Shared actions with candidates, locals and allied groups
- Room to add fundraising and text messaging later (texting is a paid add-on)

The tool is only as good as our plan and the people running it. It is clunky, and it won't protect us from losing data. So every step has a named owner and a written record, and Mailchimp is fully backed up before anything changes.

## Phases at a glance

Each phase has a deadline and a clear test for when it's done.

| Phase | Deadline | Goal | Done when |
| --- | --- | --- | --- |
| 1. Mechanical move | Sun 12/28 | Everything in Mailchimp is in Action Network, nothing lost | First real email goes out from Action Network |
| 2a. Prove it works | Sun 1/25 | Regular sends work, signups flow in | Opens and clicks match or beat Mailchimp; website signups land in Action Network |
| 2b. Build the habit | End of March | A steady rhythm the team can keep up | Send schedule kept for 8 weeks; a survey, a letter campaign and events run |
| 2c. Expand | Summer assembly | Grow the list, bring others in | Locals and candidates using shared actions; fundraising and texting ready to launch |
| 3. Scale up | Starts at the summer assembly | Add fundraising and texting as new workstreams | Donation page live and first texts sent to people who opted in |

## Phase 1: mechanical move (by 12/28)

The account request goes in first, because activation can take up to two business days and [uploads only work on a paid plan](https://help.actionnetwork.org/hc/en-us/articles/203112949-How-can-I-access-uploads-to-upload-a-list-of-activists).

### Week of 12/14: set up and back up

- [ ] **Pick owners.** One admin for the Action Network account, and one backup admin with full permissions, including Settings. Each person signs up with their own account and turns on 2-factor authentication. Decide who can send email.
- [ ] **Open the account.** Request a Movement plan quote at [actionnetwork.org/partnerships](https://www.actionnetwork.org/partnerships).
- [ ] **Turn on partner tools.** Once the account is active, email partners@actionnetwork.org with the group's manage page link so uploads and other partner features are switched on.
- [ ] **Back up Mailchimp in full.** Audience > All contacts > Export Audience gives a zip with separate files for subscribed, unsubscribed and cleaned (bounced) contacts. Also save:
  - the list of tags and groups, and what each one means
  - merge fields (custom fields) in use
  - the last 6 to 12 months of campaign reports, as a baseline for Phase 2
  - copies of the email template and any automations, such as a welcome email
- [ ] **Basic setup in Action Network.**
  - Group name, logo, colors, sender name, and a reply-to address on MGP's own domain (not Gmail), added under Email Settings. Remove the "via ActionNetwork.org" from-suffix, and keep wrapper images 400px wide or less
  - Mailing address in the footer (required by CAN-SPAM)
  - Authenticate the sending domain with SPF, DKIM and a basic DMARC record on MGP's domain, so mail doesn't land in spam. Email support@actionnetwork.org with the reply-to address, add the DNS records they send back, then email them again to verify. Start early: it's a round trip with their support team, and Gmail and Yahoo require all three
  - Admin permissions: Advanced Upload for whoever does the import, and only what each role needs for everyone else. Require 2-factor authentication for all admins in Settings
  - An email template that matches current MGP branding
  - Group settings: turn on automatic merging when an activist changes email, and add a line about how MGP uses the data, linking its privacy policy, to signup forms
  - Mobile from the start: every signup form asks for an optional mobile number, with a separate, unchecked box to agree to texts from MGP. Texting itself starts in Phase 3, but collecting consent now means there is someone to text by then

### Week of 12/21: map, import, test

- [ ] **Map lists and tags** using the table below before uploading.
- [ ] **Prepare the CSV.** One unique email per row; split first and last name; spell states out in full (Maryland, not MD); use two-letter country codes (US). Decide whether to leave out contacts with no opens in the last 12 months, since Action Network advises not mailing long-inactive people.
- [ ] **Import.** Upload subscribed contacts first, adding tags during upload. Then upload unsubscribed and cleaned contacts as unsubscribes. Name each upload clearly, since the name shows in every record's history. Leave the "BE CAREFUL" boxes unticked unless you mean them, so nobody who opted out is resubscribed. Only people who opted in may be uploaded, and we should be able to show how each Mailchimp segment opted in.
- [ ] **Check the counts.** The subscribed count should match Mailchimp, give or take duplicates. Spot-check 10 records for tags and fields, and write the numbers down.
- [ ] **Replace signup points.** Swap Mailchimp forms on the website, social bios and link pages for an Action Network form with the mobile number and texting consent box. Test a signup end to end.
- [ ] **Rebuild the welcome email** as an Action Network ladder, set up after the import so existing subscribers don't get it.
- [ ] **Test send** to the team, on several email apps and phones. Check links, unsubscribe and footer.

| Mailchimp | Action Network |
| --- | --- |
| Subscribed contacts | Upload as subscribed |
| Unsubscribed contacts | Upload with "unsubscribe activists who match" checked ([how](https://help.actionnetwork.org/hc/en-us/articles/203113019-Unsubscribing-resubscribing-and-deleting-activists-via-upload)) |
| Cleaned (bounced) contacts | Upload as unsubscribed, or leave out |
| Each tag or group | An Action Network tag, kept or renamed; drop ones nobody uses |
| Merge fields (county, phone, etc.) | Core fields or custom fields |
| Phone numbers | Import into the mobile field, but not as agreeing to texts: a number given to Mailchimp is not consent to be texted |

### By 12/28: cut over

- [ ] **First real email from Action Network**, ideally a short note that we've moved, so people know the new sender. Send only after the domain is verified, then check the Deliverability Center.
- [ ] **Freeze Mailchimp.** No more sends. Keep the account for a few months as a fallback and a record, then close it after Phase 2a.
- [ ] **Write down what we did**: counts and settings here, logins in a password manager.
- [ ] Announce the move to the list.
- [ ] Put an Action Network signup form on the website, and check new signups get the welcome email.
- [ ] **Finish the handbook's Phase 1 sections** in the [MGP Action Network handbook](https://claude.ai/artifact/54JCuwrDgzxFgWBfFrmfDz): admins and access, sending an email, domain and deliverability, the list, and backups. Fill in every TBD before cutover.

## Phase 2a: prove it works (to 1/25)

- Pick a send rhythm, such as twice a month.
- Watch bounces and spam complaints in the first few sends.
- Run a short member survey as the first action: three to five questions, with topics open to suggestions from the membership committee. One question could ask which 2027 session issues members would write about.
- Set up basic tags.
- Start a monthly backup export.
- Make sure the survey and every new action form carry the mobile number and texting consent box.

**Handbook adds:** send rhythm, running a simple action, and basic tags.

## Phase 2b: build the habit (to end of March)

- Segment the list with tags, such as interest and region.
- Run at least one letter campaign to state legislators, timed to a committee hearing during the 2027 session (1/13 to mid-April), and some events, such as a member call, with RSVPs. Report results to the committee.
- Name a bill watcher who flags hearing dates a week ahead, so letters land before votes.
- Keep letters editable and prompt signers to add a personal sentence, since offices discount identical form letters.
- Do one joint action with a candidate or local party.
- Keep to the send rhythm, with a short monthly calendar and a named writer and sender for each send.
- Use a reusable template and a checklist for each send.
- Track a few numbers: list growth, action signups and mobile opt-ins.
- Train a second person, so the program doesn't depend on one volunteer.
- Review what is working.

**Handbook adds:** email calendar and roles, segmenting with tags and reports, events and other actions, joint actions, and tracking numbers.

## Phase 2c: expand (by summer assembly)

- Aim the assembly at a goal, such as RSVPs, signups or volunteers.
- Grow the list through events, tabling and shared actions.
- Bring in more local parties and candidates, for example locals running letter campaigns to their county councils with custom targets.
- Grow the list from other lists MGP has permission to use, such as event sign-in sheets, allied groups or candidates. This waits for 2c so it doesn't blur the deliverability baseline set in 2a.
    - Upload only people who agreed to hear from MGP, or agreed to have their details shared with MGP. Never a purchased list or the voter file.
    - Keep a permission log for each list: source, date, who granted it and what people agreed to. Action Network asks where an uploaded list came from.
    - Skip addresses older than about three years. Tag each upload by source.
    - Send each new group a welcome email that says why they're getting it, and unsubscribe people who never open or click.
    - Where a partner won't share a list, run a co-sponsored action instead, so their supporters opt in themselves.
    - Details, the permission log template and the welcome email draft are in [list-import-guide.md](list-import-guide.md).
- Review what worked.
- Get fundraising and texting ready to launch at the assembly:
    - The treasurer confirms which committee receives donations and how they are reported.
    - Open a Stripe account in MGP's name and connect it to Action Network, since donation pages now run on Stripe.
    - Price texting from the opt-in count, and start verifying a toll-free number.
    - Draft the fundraising and texting policies for the handbook.

**Handbook adds:** onboarding locals and candidates, draft fundraising and texting policies, and handing over roles.

## Phase 3: scale up (from the summer assembly)

Phase 3 starts at the summer assembly, which has no date yet. It adds two new workstreams, fundraising and texting, alongside the Phase 2 work, which keeps running.

### Fundraising

- **Donation page that follows Maryland law** ([State Board summary guide, chapter 8](https://elections.maryland.gov/campaign_finance/summaryguide/Summary_Guide_Chapter_8.pdf)):
    - Collect name and address on every gift, since anonymous gifts are not allowed.
    - Ask for employer and occupation, which are needed once a donor's gifts reach $500.
    - Monthly giving needs an unchecked opt-in box. Its receipt says how often, for how long, and how to cancel, and cancellations happen right away.
    - Gifts of $51 or more need a receipt. Action Network's thank-you email can serve as one.
- **First ask:** one small ask tied to a campaign or the assembly.
- **Then a monthly donor program** of small recurring gifts.
- **Treasurer export:** send donation records to the treasurer every month for reports.

### Texting

- **Turn it on** once a few hundred people have opted in (the exact number is still to set). On the Movement plan it costs at least $50 a month for the first 5,000 texts, plus carrier fees, so the monthly bill goes from about $15 to $65 or more ([pricing](https://actionnetwork.org/get-started-mobile)).
- **Text only people who ticked the texting box.** Every text says how to stop, and STOP replies are honored right away.
- **Use texts for** event reminders and urgent letter-campaign pushes, with a monthly cap. Donation asks by text stay rare.

### Phase 2 workstreams that carry on

The six Phase 2 workstreams keep running beside fundraising and texting:

- **Email program:** keep the email rhythm, calendar and checklist, and fit donation asks into the send calendar.
- **Actions and advocacy:** a repeatable letter-campaign playbook for future legislative sessions.
- **Events:** RSVP events continue, with reminders sent by text to people who opted in.
- **Partners and growth:** candidates and allies, through shared and co-sponsored actions so their supporters opt in themselves.
- **List and data:** keep mobile opt-ins and donor records clean. Separate groups for locals (the Network plan, $125 a month) stays an open question until three or more locals are sending on their own.
- **Governance and documentation:** fundraising and texting policies, consent and compliance, and the handbook sections for the new tools.

**Handbook adds:** fundraising (donation page rules, treasurer export) and texting (consent, STOP replies, quiet hours, monthly cap).

Open for Phase 3: how many opt-ins before texting starts, and whether the phase has an end date, such as the end of 2027.

## Open questions

- [ ] Who owns the account, and who can send?
- [ ] How big is the subscribed list, and how often do we send? This sets the monthly cost.
- [ ] Do any locals or candidates need their own groups? If so, compare the Network plan ($125 a month).
- [ ] Who can add SPF and DKIM records at MGP's domain registrar?
- [ ] When is the summer assembly, and what should it do for the list?
- [ ] Does MGP also have a federal committee? If so, federal rules apply to money raised for it as well as Maryland's.
- [x] What is the first action to run?
- [ ] Which outside lists could MGP use, and does each have clear permission? For a candidate committee's list, Maryland counts a free list as an in-kind contribution (COMAR 33.13.19.03), so both treasurers agree on value and reporting first. See [list-import-guide.md](list-import-guide.md).

## Background: original notes and decisions so far

This plan grew out of Andy's setup notes. The notes list what Action Network offers: customizable email templates; actions (petitions, surveys, events, forms); and people management (lists, tags, action-based queries).

**Benefits for MGP:** easily capture and manage signups; actions that get people engaged; collaborative actions with candidates, local parties and the wider ecosystem; room to expand into fundraising and texting.

**Opportunities:** grow the email list, develop an email program, develop an actions program, collaborate.

**Limits:** only as good as our ability to manage it, only as good as our plan, the tool is cumbersome, and it does not account for data loss.

Decisions made on 12/13:

- The plan lives in this doc for comments, with a copy in the Andy-Core repo.
- Phase 1 is split into weekly steps ending with a cutover by 12/28.
- Unsubscribed and bounced Mailchimp contacts are imported as unsubscribed, so they are never emailed again.
- Actions use surveys, letter campaigns and events, not petitions. Petitions bring in few new signups and can look like data harvesting; letters from constituents to their own legislators carry more weight.

The phase steps also draw on the [MGP Action Network Roadmap](https://claude.ai/artifact/GKLcguo2FSKDPiQrqbyyp6) whiteboard (12/6), which has the same phases drawn on a timeline.

## Sources

- [Action Network plans and pricing](https://actionnetwork.org/get-started/)
- [Uploading a list of activists](https://help.actionnetwork.org/hc/en-us/articles/203112949-How-can-I-access-uploads-to-upload-a-list-of-activists)
- [Unsubscribing activists via upload](https://help.actionnetwork.org/hc/en-us/articles/203113019-Unsubscribing-resubscribing-and-deleting-activists-via-upload)
