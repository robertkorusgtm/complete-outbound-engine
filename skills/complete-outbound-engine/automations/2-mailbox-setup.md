# 2. The mailbox setup

**It starts when** you know how many new people a month you'll write to and whose names the emails come from. **It ends when** every mailbox has passed a placement test and the launch page has no "no" left on it. The numbers and the reasons are in [guide 6](../guides/06-sending-setup.md). This is how it runs with two approvals and a quiet stretch between them while the mailboxes warm up.

## Fit it to your tools first

This is a description and not a finished workflow, because the right one depends on what you already use. Read `my-tools.md`, look up each question below in your tool's current help or developer pages, and write the answers down before anybody builds.

| Part | What your tool has to do | When it can't |
|---|---|---|
| Buying | Your seller can check a name, show its price and sell it when another tool asks | Work out the names and the count here, and buy them on the seller's page |
| DNS records | Your seller sets them when the mailbox is made | Follow the seller's instructions, one domain at a time |
| Checking the records | A separate checker you can ask about many domains at once | Look up five domains a day by hand |
| Connecting mailboxes | Your sending tool can add a mailbox from another tool | Upload a file, or connect them one by one |
| Counting what was sent | Your sending tool reports emails sent for each mailbox, for each day | Open five mailboxes each morning and look in Sent |
| Placement tests | Your testing tool can start a test and give back results for Google and Microsoft apart | Start it by hand once a month |

**Keep the spending outside the automation until it has run once.** Give it a hard limit, and never the only copy of the password to the seller.

**The smallest version worth having:** the sheet, and a check every morning that counts what each mailbox really sent and tells you when one falls behind. A person can do every other step.

## What it's made of

| Part | Its job |
|---|---|
| **The setup sheet** | One row for each domain and one for each mailbox, with the state it's in, the date it got there and who approved it |
| **The seller** | Where the domains and mailboxes are bought, with a wallet the run can read |
| **The sending tool** | Holds the mailboxes, the signatures, the daily limits and the warmup |
| **A second opinion** | A separate tool that checks the DNS records and runs the placement test. The tool that made something never checks it |
| **The morning check** | Runs once a day, moves on every row that's ready and speaks up when one is stuck |

**Every row moves through the same states:** suggested, approved, bought, mailboxes made, records checked, site up, connected, warming, passed, sending. Two more are for later: resting and retired. A row moves only when the run has seen proof, so the sheet always tells you where the setup stands.

## From a number to ready mailboxes, in order

**Day 1: names and spend**

1. **Do the arithmetic.** New people a month gives emails a day, then live mailboxes, then double for the resting set.
2. **Suggest twice as many names as you need,** .com or .co, with a mix of the brand, its initials and what the company does. Drop anything with a hyphen, anything that looks like a copy of the next one, and anything close to a name somebody else owns.
3. **Check that each one is free** and what it costs today.

> **A person decides: names and spend.** One card has the names, the cost today, the cost each month and the wallet after. Whoever owns the brand approves the names, and whoever pays approves the amount. Nothing is bought before both.

**Days 1 to 3: buying and building**

4. **Buy one, then stop.** Check that the domain is in the right account and that the wallet moved by the right amount. A person confirms it, and the rest follow at about one every half hour.
5. **Make two or three mailboxes on each domain** in the reps' real names, with a photo.
6. **Set the records,** or let the seller do it as the mailboxes are made. Then check them with the second tool: one SPF record, DKIM, DMARC and MX. A row waits here until all four are right.
7. **Put up the one-page site** from one template, with the company's name, what it does, how to reach it and a link to the main site.
8. **Set the reply inbox filters before anything warms up,** so warmup mail never reaches the place where people look for a yes.
9. **Connect each mailbox to the sending tool and to the reply inbox,** tag it with the set, the seller and the rep, and load the signature. Read one back from each rep. No mailbox joins a campaign yet.
10. **Turn on warmup at 30 a day** and read the setting back.

**From the day warmup starts: two weeks at the least**

Warmup has to be on by Wednesday of week 1 to launch in week 3. A mailbox that starts later launches later.

11. **Every morning, count what was really sent** by each mailbox the day before, and compare it with the 30 on the sheet and never with the tool's own setting. Under 80% for two days in a row means warmup goes off and on again once. If that doesn't fix it, a person hears about it.
12. **Say nothing when nothing is wrong,** apart from one line a week.

**When warmup is done: the test**

13. **Ask before testing,** because a placement test usually costs a credit for each mailbox. The card shows how many, and the balance after.
14. **Run it and read Google and Microsoft apart.** A mailbox fails when half or more of its test emails to either one land in spam, and that means its whole domain should rest.
15. **Suggest the swap and wait.** The card names each domain that failed, the spare to move in, and anyone partway through a sequence from it. A person approves it. The failed one is tested again two weeks later.

> **A person decides: go or no-go.** The launch page fills in its own lines from this run, the list run and the reply tests. It needs a written yes to the list and the emails, and any "no" keeps the launch button locked. A person presses it.

## After launch it keeps going

| When | What it does |
|---|---|
| Every morning | Counts what was sent, and looks for bounces above 3% |
| Every week | Looks each domain up on the public blacklists, which are lists of domains that spam has come from. A free checker does it |
| Every month | Asks for a yes on the test credits, runs the test, and lists what failed with a swap for a person to approve |
| Every 60 to 90 days | Suggests swapping the live set and the resting set, with the number of people partway through a sequence |
| After a good month | Suggests going from 10 to 15 a day, and later to 20, with the results that support it |
| 45 days before a renewal | Lists what's about to renew, the cost, and which domains did badly enough to drop |

**Resting a domain always shows a number first:** how many people are partway through a sequence from it. Their next email can only come from the same mailbox, so resting it strands them.

## When something fails

| What fails | What it does |
|---|---|
| A name is gone, or costs more than the limit | It's skipped and the next approved name is used. A name nobody approved is never bought |
| The seller says yes but the domain isn't there | Buying stops. A person looks at the account and the bill before the next one |
| The wallet moves by the wrong amount | Same: stop, and a person looks |
| A record is still wrong after a day | That row waits, and the message says which record and what it should be |
| A mailbox asks for a person to sign in | You get the link and nothing else waits for it |
| Several new domains land on a blacklist together | Buying stops for the whole batch |
| More than a third of the domains fail the test | No swapping. The launch moves, because the cause is bigger than one domain |

## Prove it works

Run it once with one domain and two mailboxes of your own:

1. The arithmetic matches the table in guide 6 for 2,000 people a month.
2. A name over the price limit is skipped.
3. The first purchase waits for a person before the second.
4. Delete one DNS record, and the row stops with the right message.
5. Turn warmup down to 3 a day in the tool, and the morning check notices, because the sheet still says 30.
6. The placement test won't start until its credits are approved.
7. Put one "no" on the launch page, and the button stays locked.
8. Every row's state matches what you see when you open the tools yourself.
