# 6. Sending setup

**What this decides:** where the mailboxes come from, how many you need, how they're warmed, how much each one sends, and how you know the email is reaching the inbox. It starts on day one, because nothing should send for at least two weeks.

## Where mailboxes come from

Every choice is a trade between trust and control. Google and Microsoft mailboxes borrow the trust of the biggest email companies, and live by their rules. Your own mail server answers to nobody, and has to earn its reputation alone.

| Type | What's good | What's bad | Cost | Worth it? |
|---|---|---|---|---|
| **Google Workspace,** through a reseller | More replies than Microsoft in the two biggest samples, both from companies that sell email tools. Quick to set up | Google's terms bar mass unsolicited email, and it can suspend a whole account. Many cold email mailboxes were shut off on December 4 and 5, 2026 ([one seller's count](https://outreach2day.com/reports/cold-email-ban-tracker/google-workspace-2026-12)) | About $2.50 to $3.90 a mailbox each month, or $7 from Google | **First choice,** at low volume |
| **Microsoft 365 or Outlook** | Real business mailboxes | Weaker replies in the biggest public samples, and tighter limits on new accounts since autumn 2026. Password sign-in for sending tools goes off by default in January 2027 | About $2.50 to $3.50, or $7 direct | **Not recommended** |
| **Azure or Entra packs,** 25 to 100 mailboxes on one domain | The cheapest for each address | Only 2 to 10 cold emails a day each, and the whole pack shares one reputation | $20 to $69 for each pack | Only for high volume, by a team that expects to lose some |
| **Private mail servers,** shared address | Cheap and quick to replace | Other customers' sending affects yours. No independent placement tests | $0.65 to $3 a mailbox | Fine for a trial |
| **Private mail servers,** your own address | Full control, and your reputation is only yours | You have to warm the address too, and a small sender may never send enough to build its name | $4 a mailbox plus about $99 a month, or a flat $147 to $249 a month | Worth a test at volume |
| **Product email services** such as SendGrid, Amazon SES, Mailgun or Postmark | Excellent for receipts and newsletters | Their rules ban cold email, and they close accounts for it | By the email | Never for this |

Prices are from the sellers' own pages on December 29, 2026, and they move often, so check them again before you buy.

**What the evidence can and can't tell you.** Nearly every comparison is published by someone who sells one side. Start with one type, test it on your own buyers, and believe the test.

**Know what the industry says about this setup.** M3AAWG, an industry group that works against email abuse, wrote in November 2025 that getting around volume limits, avoiding spam filters and faking engagement are "not acceptable in any manner", and it names lookalike domains and several sending accounts as misleading ([its position](https://www.m3aawg.org/sites/default/files/legacy/m3aawg_position_on_cold_email.2025_0.pdf)). Extra domains and warmup are how most cold email is sent, this setup included. So keep the volume low, the list tight and the opt-out working, and decide with that in view.

## How many mailboxes

1. **Emails a month** = new people a month x emails in the sequence.
2. **Emails a day** = emails a month ÷ 20 sending days.
3. **Mailboxes sending** = emails a day ÷ 10.
4. **Domains** = mailboxes ÷ 3.
5. **Double both.** Set A sends while set B only warms, so there's always a rested set to swap in.

| New people a month | Emails a day | Mailboxes sending | Bought in total | Domains in total |
|---|---|---|---|---|
| 1,000 | 150 | 15 | 30 | 10 |
| 2,000 | 300 | 30 | 60 | 20 |
| 4,000 | 600 | 60 | 120 | 40 |
| 8,000 | 1,200 | 120 | 240 | 80 |

This assumes three emails to each person. A four-email sequence needs a third more.

**The people who answer set the ceiling.** Work out how many replies and calls they can handle before you buy anything.

## The setup, in order

1. **Get the sender list.** Each sender's first name, last name, real email, headshot, and a plain signature with no links or images.
2. **Pick the names.** Never your main domain, because one bad list would hurt the whole company's email. Mix names that carry the brand, use its initials or say what the company does. No hyphens. .com and .co are both fine. Write down twice as many as you need, and leave out anything close to a name somebody else owns.
3. **Buy slowly,** about one every half hour over a couple of days, and check the first ones before buying more. Whole batches bought at once have been blacklisted together.
4. **Set the records.** One SPF record on each domain, plus DKIM, DMARC and MX. Wait until all of them show green in a second tool.
5. **Put a one-page site on each domain** that says who you are and links to the main site.
6. **Create two or three mailboxes on a domain, and never more than three,** in the real names of the people who'll take the meeting. When a domain goes bad it takes everything on it, so this limit matters more than anything about the name.
7. **Connect and tag** each one with the set it belongs to, the seller and the sender. Load the signature, and check one.
8. **Keep warmup mail out of the reply inbox.** Set the filters before warmup starts, and never forward these mailboxes to a person's own inbox. Forwarded warmup mail trains people to ignore the folder where the real yes will land.
9. **Warm up for at least two weeks,** at about 30 emails a day each, on weekdays. Leave it running after launch.
10. **Run a placement test.** Pass it, and the mailboxes are ready.

**What two weeks costs you.** It's the shortest time any seller we checked recommends. Three to four is the most common, and nobody has published an independent study. So launch on the placement test and never on the date, and start gently: 5 cold emails a day from every mailbox, both sets, for the first two weeks. That's as many emails as one set sends at 10.

**Count what was sent, never the setting.** A tool can say 30 a day and send 3.

## How much to send

| Setting | Value |
|---|---|
| **Cold emails from each mailbox** | **5 a day for the first two weeks, then 10.** After a month of good replies, 15. After another good month, 20, and stop there. Without good results, stay at 10 |
| **When warmup ran three weeks or more** | Start at 10 a day, from set A only |
| **Warmup** | About 30 a day, and it never goes off |
| **Gap between emails from one mailbox** | At least 3 minutes |
| **Days and hours** | Monday to Friday, 9 to 5 in the buyer's time zone |
| **New people a day** | People that month ÷ 20 |

Good results means interested replies at 1 in 1,000 or better, people still writing back, and a clean monthly placement test.

## Is it landing in the inbox?

**Bounce rates and reply rates won't tell you.** Failing domains can look the same as healthy ones on both. Only a placement test shows it: a test email goes from each mailbox to a set of inboxes at Google and Microsoft, and you count where it landed.

- **Test every month,** and once more when interested replies fall off.
- **Read Google and Microsoft separately.** One blended score hides the problem.
- **A mailbox fails when half or more of its test emails to one of them land in spam.**
- **Rest the whole domain when one of its mailboxes fails.** First count who is partway through a sequence, because their next email can only come from that mailbox.
- **Nothing comes back without passing a new test.**
- **Swap A and B every 60 to 90 days** even when both are healthy.
- **Bounces:** aim for under 3%. A jump to 15 or 20% usually means a company security filter has blocked your domains, so filter those people out and read the bounce messages.

## The rules to know

Google and Microsoft set stricter rules for anyone sending more than about 5,000 emails a day to personal inboxes, and Google and Yahoo both ask for spam complaints under 0.3%.

Countries have their own laws on emailing businesses. The US doesn't ask for consent first, but it has rules about who the email says it's from, the subject line, what the email has to include and how fast you stop when someone opts out. Read the FTC's [guide for businesses](https://www.ftc.gov/business-guidance/resources/can-spam-act-compliance-guide-business) before you launch, because it has the full list and it's short. Canada and Germany generally need consent first, with exceptions. None of this is legal advice, so check the rules for the places you write to.

## LinkedIn, once email works

- About 20 connection requests a day for each person, and 100 a week. LinkedIn doesn't publish a number, and automated requests are against its terms.
- A person enters LinkedIn after their first email goes out.
- Send the request blank.
- Someone checks the LinkedIn inbox every day.

## Done when

Warmup has run for at least two weeks, proven by emails sent. Every DNS record is green, no domain has more than three mailboxes, a placement test has passed, and you know how many people a day the setup can reach.
