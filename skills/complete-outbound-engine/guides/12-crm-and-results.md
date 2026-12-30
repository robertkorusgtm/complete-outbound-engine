# 12. The CRM, and what the results mean

**What this decides:** what the numbers mean, which messages stay, what you test next month, and how much pipeline came from it. The last part only works when the CRM is set up before the first email, so that comes first.

## Set up the CRM before the first email

Pipeline can't be worked out afterward from memory. Agree four things on call 2: who gives access, who opens deals, what counts as started by outbound, and how long a campaign can claim credit.

**The design in six lines**

1. **The sending tool keeps the count, and the CRM keeps the people who said yes.** Cold contacts stay out of the CRM. The number of people emailed goes onto the campaign as one number.
2. **One parent campaign for the year, and one under it for each play.** A play is one audience with one offer or signal. Name it so it sorts, such as `OB | 2027 | Restaurant groups | Opening plan`.
3. **Kind of buyer, angle, version and signal are fields, and never campaigns.** They change from one month to the next.
4. **Anything called "first" is written once and locked.** The latest campaign is a separate field. Kind of buyer, angle, version and signal describe the first campaign, so they're written with it and don't change either.
5. **The rep opens the deal from the contact.** That's the one habit the whole report rests on.
6. **Report two numbers and never add them together:** deals outbound started, and deals it touched.

**The fields**

| On | Fields |
|---|---|
| **The contact** | First campaign, latest campaign, outbound status, kind of buyer, segment, angle, version, signal, date first emailed, date first interested, kind of reply, who referred them, link to the thread, meeting booked, meeting held, good fit |
| **The company** | Date first emailed, segment, and what they were to you that day: new, known, open deal, customer |
| **The deal** | Started or touched by outbound, source campaign, source contact, and the buyer, angle, version and signal copied from that contact |
| **The campaign** | People contacted, cost, start date, owner |

**Four statuses are enough:** Interested, Referred us, Meeting booked, Meeting held.

### Build it in your CRM

These pages have the steps in order, with the menu to open, the fields to make, the automation to build and the reports to save.

| Your CRM | Open | What catches people out |
|---|---|---|
| **HubSpot** | [Setting up HubSpot](crm-setup-hubspot.md) | Workflows and custom reports need a Professional plan. The older campaigns tool goes away on February 1, 2027. There's no status on a campaign member, so it's a property on the contact |
| **Salesforce** | [Setting up Salesforce](crm-setup-salesforce.md) | Every new campaign needs its four statuses added again, with all four marked as "Responded". The opportunity has to have the person on it as a contact role |
| **Another one** | The fields above | It needs a way to group people by campaign, and a deal that remembers which contact it came from. When it can't do one of those, keep that part in a table |

**Buying a connector.** Several tools link a sending tool to a CRM. Before you buy one, check whether it creates a record for everybody you email, whether it overwrites the first campaign with the latest, and whether it opens deals by itself. Filter out the first, and switch off the other two.

### Prove it with one fake person

Use a sandbox when there is one. In a live CRM, check first what fires when a deal is won, such as an invoice or a company-wide message. Deleting a record afterward doesn't take back an invoice. When you can't keep the test out of those, stop before step 5.

1. Answer "yes, interested" from a test inbox. One alert, one company, one contact, status Interested.
2. Answer again. There's no second record, and nothing called "first" has changed.
3. Book a meeting and mark it held. Both dates fill in.
4. Open a deal from the contact. The source campaign fills itself.
5. Add an amount and close it as won. It shows up in every report.
6. Have a second test person say "no thanks". They're blocked, and there's no record in the CRM.
7. Delete the records you made for the test, and check that the reports go back to where they started.

## What counts as started by outbound

Agree this in writing before launch, because it's a hard conversation once there's money in it. There's no industry standard, so these are our suggestions.

| What happened | Count it as |
|---|---|
| They answered with interest or sent you to a colleague, there was no open deal, and one opened within 90 days of the meeting | **Started** |
| You emailed the company in the 90 days before a deal opened, and nobody there had answered with interest | **Touched** |
| There was already an open deal when they answered | Touched at most. It also means the block list failed |
| They came in through the website after you'd emailed the company | It stays inbound. Mark it touched when it's inside the 90 days |
| A customer or a former one | Reported by itself |

**Ask people too.** "How did you hear about us?" on the first call, kept in their own words.

## Count these five things

| Number | How it's counted | Why it matters |
|---|---|---|
| **People contacted** | People, never emails | Everything else is divided by it |
| **Human replies** | Replies a person wrote. No out-of-office, no "I've left" | Shows the emails arrive and get read |
| **Interested replies** | A yes, a request for information, a request to meet, a "not now, try me in January", or a handoff to a colleague | Shows the message and the offer work |
| **Meetings held** | Meetings that took place | Shows the interest was real |
| **Time to first answer** | Read off the threads that said yes, once a month | Shows whether you lost it yourselves |

**The one rate to steer by is interested replies for every 1,000 people contacted.** Leave opens out. The tracking hurts delivery, and the numbers aren't real.

**Counting rules**

- A reply to any email counts for the version that person started with.
- Compare a message only with others sent to the same kind of buyer in the same month.
- Count only people whose last email went out at least a week ago.
- A reply from a different address still counts, so match it back by name and company.
- Give no verdict on a version before it's had 3,000 people, or the number guide 5 gives for the rate you need.

## From people to money

Follow one month's people forward, and never mix months.

| Step | How it's worked out |
|---|---|
| **Interested for every 1,000 people** | Interested people ÷ people contacted x 1,000 |
| **Booked** | Meetings booked ÷ interested people |
| **Held** | Meetings held ÷ meetings booked |
| **Cost of a meeting** | Everything the program costs ÷ meetings held |
| **Return** | (Profit on deals won, less what the program cost) ÷ what it cost |

**Read money late.** Show meetings after 30 days, pipeline after 90, and revenue after one full sales cycle plus 90 days. The latest month always looks like a loss.

## The monthly review

**Before the call**

1. Read every human reply, the no's included. Copy out the phrases people used, and check each label.
2. Fill in the grid: messages down the side, kinds of buyer across the top.
3. Check delivery first. If placement is bad, stop, because the other numbers don't mean anything.
4. Look up what happened to every interested person.
5. Write four short paragraphs: what worked, what didn't, why, and what you'll test next.

`prompts/8-prepare-the-monthly-review.md` does the first draft.

**On the call, 45 minutes:** the five numbers against last month, what worked with real replies, what the team is hearing on calls, the interested people one by one, and what you keep, drop and test next. Send the page a day ahead.

## Working out what's wrong

Go down this list in order and stop at the first yes. Most teams start at the bottom.

| Look at | A sign that this is it | Fix |
|---|---|---|
| **1. Delivery** | A placement test fails, or human replies fall off everywhere at once | Rest the domains, swap sets, test again |
| **2. The list** | Mostly handoffs, "not here anymore", or the interested people don't fit | Back to filters and titles |
| **3. The offer** | People reply and say no, and several messages all land at zero | A new offer. Leave the wording alone |
| **4. The message** | One kind of buyer answers and another doesn't, on the same offer | A new angle for the one that didn't |
| **5. The answer** | Interested replies, but no meetings | Time to first answer, then what was said. Fix it that day and keep sending |
| **6. The wording** | One message leads and you want more from it | Now test subject lines and openers |

## Keep, drop or add

- **Keep** the best message as the one to beat.
- **Drop** a version with no interested replies after 3,000 people, or fewer than five after 5,000. With one or two after 3,000, carry on only when no other version is beating it.
- **Add** a new message only when the arithmetic leaves room for it, and build it from what people wrote back.
- **Change two things at most in a month,** or nobody can say what caused the difference.

## The learning bank

After every review, each finding gets one line: the date, the campaign, the kind of buyer, what you tried and expected, what happened with the numbers, and how sure you are. Drops count as much as wins. Read it before you plan the next campaign. It's what makes the tenth campaign better than the first.

## Done when

You can say which message is winning, how you know, what you dropped and what you test next. Every interested person has an answer and an outcome beside them, and every deal that came from outbound is on its campaign.
