# MGP email: Mailchimp to Action Network migration plan

Draft, 2026-12-13. Built from Andy's setup notes. The working copy for comments is the shared doc: https://claude.ai/artifact/JAYkoMezJrnC25KSrnkhyy

## Why we're moving

Action Network (Movement plan, from $15/month for the first 12,000 emails, then $1.25 per 1,000) gives MGP:

- Signup capture that feeds one list, with tags and action-based queries
- Actions (petitions, surveys, events, forms) that give people a way to get involved
- Shared actions with candidates, locals and allied groups
- Room to add fundraising and text messaging later (mobile is a paid add-on)

The limits from the notes still apply. The tool is only as good as our plan and the people running it, it's clunky, and it won't protect us from losing data. This plan is built around those limits: a named owner for every step, a written record of what we did, and a full backup of Mailchimp before anything changes.

## Phases at a glance

| Phase | Deadline | Goal | Done when |
|---|---|---|---|
| 1. Mechanical move | Sun 12/28 | Everything in Mailchimp is in Action Network, nothing lost | First real email goes out from Action Network |
| 2a. Prove it works | Sun 1/25 | Regular sends work, signups flow in | Open and click rates match or beat Mailchimp; website signups land in AN |
| 2b. Build the habit | End of March | A steady rhythm the team can keep up | Fixed send schedule kept for 8 weeks; at least 2 actions run |
| 2c. Expand | Summer assembly | Grow the list, bring others in | Locals and candidates using shared actions; decision made on fundraising and texting |

## Phase 1: mechanical move (by 12/28)

### Week of 12/14: set up and back up

1. **Pick owners.** One admin for the Action Network account, one backup admin. Decide who can send email.
2. **Open the account.** Request a Movement plan quote at actionnetwork.org/partnerships. Activation can take up to two business days, so do this first. Uploads only work on a paid plan.
3. **Back up Mailchimp in full.** Audience > All contacts > Export Audience. The export is a zip with separate files for subscribed, unsubscribed and cleaned (bounced) contacts. Also save:
   - the list of tags and groups, and what each one means
   - merge fields (custom fields) in use
   - the last 6 to 12 months of campaign reports (opens, clicks), as a baseline for Phase 2
   - copies of the email template and any automations (such as a welcome email)
   Store the backup somewhere the whole team can find it, with a date in the name.
4. **Basic setup in Action Network.**
   - Group name, logo, colors, sender name and reply-to address
   - Mailing address in the footer (required by CAN-SPAM)
   - Authenticate the sending domain (SPF and DKIM records on MGP's domain) so mail doesn't land in spam
   - Admin permissions, including "Advanced Upload" for the person doing the import
   - An email template that matches current MGP branding

### Week of 12/21: map, import, test

5. **Map lists and tags.** Fill in a table like this before uploading:

   | Mailchimp | Action Network |
   |---|---|
   | Subscribed contacts | Upload as subscribed |
   | Unsubscribed contacts | Upload with "unsubscribe activists who match" checked, so they're never emailed |
   | Cleaned (bounced) contacts | Upload as unsubscribed, or leave out |
   | Each tag or group | An AN tag, kept or renamed (drop ones nobody uses) |
   | Merge fields (county, phone, etc.) | AN core fields or custom fields |

6. **Import.** Upload subscribed contacts first, adding tags during upload. Then upload unsubscribed and cleaned contacts as unsubscribes. Only people who opted in may be uploaded.
7. **Check the counts.** Subscribed count in AN should match Mailchimp's, give or take duplicates. Spot-check 10 records for tags and fields. Write down the numbers.
8. **Replace signup points.** Swap Mailchimp signup forms on the website and anywhere else (social bios, link pages) for an Action Network form. Test a signup end to end.
9. **Rebuild the welcome email** as an Action Network autoresponse or ladder.
10. **Test send** to the team, on several email apps and phones. Check links, unsubscribe and footer.

### By 12/28: cut over

11. **First real email from Action Network**, ideally a short note that we've moved, so people know the new sender.
12. **Freeze Mailchimp.** No more sends. Keep the account (free tier, if possible) for a few months as a fallback and a record, then close it once Phase 2a is done.
13. **Write down what we did**, including counts, settings and logins (in a password manager, not in a doc).

## Phase 2a: prove it works (to 1/25)

- Send on a fixed schedule (for example, every other week) and compare opens and clicks with the Mailchimp baseline.
- Watch bounces and spam complaints in the first few sends.
- Run one simple action, such as a petition or a survey, to learn the tool.
- Check that new website signups arrive and get the welcome email.

## Phase 2b: build the habit (to end of March)

- A short monthly email calendar and a named writer and sender for each send.
- A reusable template and a checklist for each send.
- At least two actions run, with results reported to the committee.
- Train a second person so the program doesn't depend on one volunteer.

## Phase 2c: expand (by summer assembly)

- Grow the list: signups at events, tabling, and shared actions.
- Collaborate: co-sponsored actions with locals, candidates and allied groups.
- Decide on fundraising and text messaging, with costs.
- Report results at the summer assembly.

## Open questions

- Who owns the account and who can send?
- How big is the current subscribed list, and how often do we send? (This sets the monthly cost.)
- Do any locals or candidates need their own groups? If so, compare the Network plan ($125/month).
- Does MGP's domain registrar give someone access to add the SPF and DKIM records?
