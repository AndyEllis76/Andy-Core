# MGP list import guide

Shareable copy: [MGP list import guide](https://claude.ai/artifact/8MB7FeJE9qmfbjHdvvs1aw) (Claude Doc, for comments). As of 2026-12-13.

In Phase 2c, MGP grows its Action Network list by importing people who already agreed to hear from MGP or to have their details shared with it. This guide says which lists qualify, what to log, and how to upload.

## Which lists qualify

A list qualifies only when each person on it agreed to hear from MGP, or agreed that their details could be shared with MGP. Action Network checks that uploads are opt-in and will ask where a list came from.

| Source | Verdict | Why |
| --- | --- | --- |
| MGP event sign-in sheets and tabling forms with an email box | Yes | People gave their email to MGP directly. Log the event and date. |
| Local Green Party chapter lists (county locals) | Yes, with the local's written OK | Same party, and people joined to hear from Greens. Confirm the local's signup said Green Party or MGP. |
| Green Party of the United States contacts in Maryland | Check first | Depends on what GPUS signups promised. Ask GPUS in writing what people agreed to. |
| A Green candidate's campaign list | Check first | People agreed to hear from the campaign, not the party, and Maryland treats a free list as a contribution (next section). |
| Allied groups (unions, tenant groups, climate groups) | Check first, usually co-sponsor instead | Their supporters rarely agreed to party email. A 501(c)(3) must not share its list with a party at all. |
| Ballot-access petition signers | No, unless they ticked an email box | Signing a petition is consent to put a candidate on the ballot, not to get email. |
| Members' personal contacts or phone address books | No | No consent. Ask members to forward an invite instead. |
| Voter file, purchased or rented lists, scraped addresses | No | Action Network forbids them, and they wreck deliverability. |

Skip any address whose last sign of consent is older than about three years, even on a list that qualifies.

## MGP's first four lists

MGP will import these four, in this order, from easiest to clear to hardest. Old MGP lists means ones outside the Mailchimp list, which moves in Phase 1.

| List | What to check | First step | Owner |
| --- | --- | --- | --- |
| 1. Old MGP lists (past spreadsheets, sign-in sheets, earlier email tools) | MGP collected them itself, so only age matters: drop anyone last active more than about three years ago, and anyone who unsubscribed in Mailchimp | Gather the files in one place and note where and when each was collected | Open |
| 2. County locals' lists | The local's written OK, and that its signup named the Green Party | Email each local chair asking to share, with the welcome email draft attached | Open |
| 3. GPUS lists (Maryland contacts) | What GPUS signups promised, and whether GPUS shares contacts with state parties | Ask GPUS in writing for Maryland contacts and the signup wording | Open |
| 4. Candidate lists | Both treasurers agree on a value and how it is reported, since a free list is an in-kind contribution in Maryland | Ask MGP's treasurer to set the approach, then ask each candidate's treasurer | Open |

Each list gets its own row in the permission log before it is uploaded.

## Campaign finance check

In Maryland, a political committee that accepts a mailing or email list without paying fair market value has received an in-kind contribution ([COMAR 33.13.19.03](https://d1tvxue8o4w0fl.cloudfront.net/regulation/maryland-administrative-code/title-33-state-board-of-elections/subtitle-13-campaign-financing/chapter-331319-expenditures-and-disbursements/section-33131903-mailing-list)). Fair market value is what list brokers charge at the time.

- An in-kind contribution counts against the giver's contribution limit, and both committees report it ([SBE Summary Guide, Chapter 8](https://elections.maryland.gov/campaign_finance/summaryguide/Summary_Guide_Chapter_8.pdf)).
- Transfers between party central committees of the same party are unlimited, but the guide says non-money gifts count as in-kind contributions, not transfers.
- So before MGP takes a candidate committee's list, both treasurers agree on a value and how each side reports it. The other routes are for MGP to pay that value, or to run a co-sponsored action so people opt in themselves.
- A federal candidate's list falls under FEC rules instead. Ask that campaign's treasurer.

This is a reading of the rules, not legal advice. MGP's treasurer makes the call for each list and notes it in the permission log.

## Permission log

One row per list, filled in before upload and kept for as long as the people stay on MGP's list. This answers Action Network if it asks where a list came from. A blank template is in [permission-log-template.csv](permission-log-template.csv).

| Field | What to write | Example |
| --- | --- | --- |
| List name | Short name, also used as the upload tag | import-2027-03-frederick-tabling |
| Source | Who collected it and how | Frederick local, farmers market table |
| Date collected | Range of dates people signed up | Apr to Oct 2026 |
| What people agreed to | The exact wording of the signup, or a photo of the form | "Keep me updated by the Green Party" |
| Permission granted by | Name and role of the person who OK'd sharing | Local chair |
| Written permission | Link to the email or message | Link to email of 3/2/2027 |
| Campaign finance | Treasurer's note: not applicable, value and how reported, or paid | Not applicable (same party local) |
| Rows received / uploaded | Count before and after cleaning | 212 / 180 |
| Upload date and uploader | When and who | 3/10/2027, list admin |
| Welcome email sent | Date | 3/11/2027 |
| 60-day check | Opens, clicks, unsubscribes, and who was removed | 41% opened; 22 removed |

## Import process

Imports start in Phase 2c, after the 2a deliverability baseline is set, and go one list at a time so each one's results are clear.

1. Check the list against the table above. If it is "check first", get the answer in writing.
2. Get written permission from whoever owns the list, and the treasurer's note when a candidate committee is involved.
3. Fill in the permission log row.
4. Clean the file: one row per person, columns for email, first name, last name and ZIP. Drop addresses older than about three years, duplicates, role addresses such as info@, and obvious typos.
5. Upload in Action Network with a source tag that matches the log's list name. Lists over a few hundred people go in batches, a week apart.
6. Send the welcome email within two days of upload.
7. After 60 days, unsubscribe anyone from that list who has not opened or clicked, and note the results in the log.
8. When a partner won't share, run a co-sponsored action instead. Both groups promote it, and people who take part choose whether to hear from MGP.

## Welcome email

A draft to adapt for each list. Fill in the brackets from the permission log.

> **Subject:** Welcome to the Maryland Green Party list
>
> Hi [first name],
>
> You're getting this because you signed up with [source] at [event or place] and agreed to hear from the Green Party. [Source] has passed your details to us, the Maryland Green Party.
>
> We email [how often]: local actions, letter campaigns to Maryland lawmakers, and events near you. No spam, and we never sell your details.
>
> If you'd rather not hear from us, use the unsubscribe link below and you won't get another email.
>
> [One clear action, such as "Tell us which issues matter to you" linking to the current survey]
>
> Maryland Green Party

## Open questions

- [ ] Who owns each of the four first lists?
- [ ] Who keeps the permission log, and where (a shared sheet MGP officers can see)?
- [ ] Has MGP's treasurer agreed on how to value and report a candidate committee's list?
- [ ] Which allies would co-sponsor an action instead of sharing a list?

## Sources

- [Action Network: Can I upload my existing list into this system and email them?](https://help.actionnetwork.org/hc/en-us/articles/203117839-Can-I-upload-my-existing-list-into-this-system-and-email-them)
- [Action Network Acceptable Use Policy](https://actionnetwork.org/acceptable/)
- [COMAR 33.13.19.03, Mailing list](https://d1tvxue8o4w0fl.cloudfront.net/regulation/maryland-administrative-code/title-33-state-board-of-elections/subtitle-13-campaign-financing/chapter-331319-expenditures-and-disbursements/section-33131903-mailing-list)
- [Maryland SBE Summary Guide, Chapter 8](https://elections.maryland.gov/campaign_finance/summaryguide/Summary_Guide_Chapter_8.pdf)
