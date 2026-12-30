# 10. The reply system

**What this decides:** what happens by itself between somebody answering and a person writing back, and how much of it to build now. Guide 11 is what the person does with it.

## Three things you never skip

1. An alert that reaches a person where they work. At the smallest size, that can be somebody who checks the inbox at set times.
2. A stop that works, everywhere at once.
3. A list of who must never get an email that's current.

## Two sizes

**The small set is enough to test with.** The full set is for a message that already works.

| | While testing | While scaling |
|---|---|---|
| **Sort every reply** | Yes | Yes |
| **Alert a person, with the thread one click away** | Yes, one owner | Yes, sent to the right person, with a backup |
| **Draft the answer** | Yes, for a person to approve | Yes |
| **Stop anyone who asks** | Yes, everywhere at once | Yes, everywhere at once |
| **Count interested replies correctly** | Yes | Yes |
| **LinkedIn after the first email** | Off, or only for people with no email | Yes |
| **CRM campaign and fields** | Made on day one | Same |
| **A CRM record when somebody is interested** | By hand, the same day | By itself |
| **Meetings, deals and money tied to the campaign** | Kept on the results page | By itself, checked every month |
| **Mailbox health and placement** | Checked by hand | Every day |
| **Dashboard** | One page, filled in by hand each month | Refreshed every morning |

## What happens to a reply

1. **It arrives.** The sending tool stops that person's sequence.
2. **What isn't a reply gets dropped first.** Warmup mail and your own domains never reach the next step.
3. **It gets one of nine labels,** from a person or an AI model working from the table below. When it's a close call, pick the label that keeps the conversation open. When someone asks you to stop, that beats everything else.
4. **Labels are handled one at a time,** so nobody gets two alerts for one reply.
5. **The alert goes out first, then the bookkeeping,** so a person still hears about a yes when something later breaks.
6. **Any later message on a live thread alerts again.**
7. **A draft is written for the interested ones,** and a person edits it and sends it.

## What each label does

| Label | Means | What happens |
|---|---|---|
| **Wants a meeting** | Wants to talk, asks for times | Alert, with a draft. Mark as interested |
| **Wants more information** | A question, or a thank-you that leaves the door open | Same |
| **Positive** | A yes, or a real "not now, try me in January" | Same. A "not now" counts as interested |
| **Wrong person** | Still works there and points to somebody else | Alert somebody to write to the person they named, or to ask who it is. It counts as interested, and nobody gets blocked |
| **Not interested** | A no, or they're pitching you | Unsubscribe and block |
| **Do not contact** | Wants all contact to stop | Unsubscribe, block everywhere, mark as do not contact |
| **Out of office** | Away for now | Pause. Carry on two working days after they're back, or a week later when there's no date |
| **Automatic reply** | Written by a system, including "I've left the company" | Never an alert. When someone has left, block the address |
| **Can't tell** | Nothing to read, or unclear | A person looks at it |

**One flag sits on top of every label.** Anger, a legal threat, a privacy question, "where did you get my email" or "is this automated" always goes to a named person, even when the label is a no. The system stops contact, and it never answers.

## Who you must not email

| List | Where it comes from | How often to refresh it |
|---|---|---|
| Customers and their parent companies | The CRM or a spreadsheet | Every two weeks |
| Open deals | Same | Every two weeks |
| Partners and competitors | The person who decides | At launch, then when it changes |
| People who said no | Your own replies | At once |
| People who opted out of any other email from the company | The newsletter or sales tool | At launch, then every week |
| Bounced addresses | The sending tool | At once |

- **Load it twice:** once when you build the list, and again as a block list inside the sending tool.
- **Match on parent company, website and the person's name.** Someone with two addresses gets through otherwise.
- **The refresh isn't optional.** A block list from launch day is wrong within a month, and the cost is an email to somebody in an open deal.
- One person saying no doesn't block their whole company.

## Test it before a single real email goes out

Send one real reply for every label from a test inbox. Then send the awkward ones: "remove me", a legal threat, an out-of-office with a return date and one without, "I've left the company", a colleague's name, and "is this a bot?". Then check five things:

1. Every yes reached the right person, on their phone, with a link that opens the thread.
2. Every no stopped that person in email, on LinkedIn and in the list.
3. An alert nobody answers goes on to the backup.
4. A reply that arrives at night waits for the morning and still gets an owner.
5. The pause switch stops every campaign.

**Test the no's hardest.** When a label is missing, an automation can fail before the step that unsubscribes, and you'd keep emailing somebody who said no.

## Done when

A test yes reaches the right person where they work, with a link that opens the thread. A test "no thanks" stops that person everywhere. Every failure shows up somewhere a person looks.
