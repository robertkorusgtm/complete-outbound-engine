# 3. The list run

**It starts when** the campaign plan is signed off. **It ends when** everyone is loaded in the sending tool and nothing is sending yet. What each step does is in the [company list guide](../guides/07-company-list.md) and the [people list guide](../guides/08-people-list.md). This is how those steps become one run that a person looks at three times.

## Fit it to your tools first

This is a description and not a finished workflow, because the right one depends on what you already use. Read `my-tools.md`, look up each question below in your tool's current help or developer pages, and write the answers down before anybody builds.

| Part | What your tool has to do | When it can't |
|---|---|---|
| Searching | Your data tool lets another tool run a search, show the count first and read every page | Build the search in the tool, export it, and let the run start from the file |
| A spending limit | The step can read the balance before each call, or the tool has its own cap | Run it in small batches and look at the balance between them |
| Checking a company or a job live | A data tool that reads the page on the day you ask | Check by hand, best-ranked first, and stop when you have enough |
| Finding and checking emails | Your finder and your checker take a list and give back a result for each row | Upload and download files |
| Loading | Your sending tool can create a paused campaign and add people to it | Upload the file yourself, ten rows first |
| The master list | A database, or a sheet that everybody uses | One spreadsheet with one tab for companies and one for people |

**The smallest version worth having:** a person running each step in order from one checklist, with the counts written down at each one, and the three stops. Join the steps once the order has worked twice.

## What it's made of

| Part | Its job |
|---|---|
| **The plan** | One page with the buyers, the filters, the word lists, the versions, the number of people needed and who's left out. Every step reads from it |
| **One folder for each run** | Each step reads the file the last one wrote and writes its own, so any step can be run again alone |
| **The master list** | A database of every company and person you've ever pulled, with the source, each check, the date and every campaign they've been in |
| **The run message** | One message that updates itself with counts, so nobody asks how it's going |
| **The sample page** | Where a person says yes to the market and to the ten emails. Whoever approves the list gets the same sample without the scores |
| **The spending gate** | Holds every paid step until a person approves its number, then stops it at that number |

## Four rules every step follows

1. **The counts have to add up.** Everyone who goes into a step either comes out or has a written reason for being dropped. When they don't add up, the run stops there.
2. **Nothing paid starts without its own yes.** The step first shows the rows, the cost, the limit and the balance after.
3. **The limit lives inside the step.** It checks what's left before each call and stops short of the number, whatever the estimate said.
4. **Write it down, then pay.** Each paid call is recorded before it goes out and its answer is saved, so a restart picks up where it stopped and never buys the same thing twice.

## From the plan to a loaded campaign, in order

**Stretch 1: companies**

1. **Read the plan and test it.** Run the example titles through the word lists. If one lands in the wrong place, stop here, because it's free to fix now.
2. **Look at the master list first.** Companies already on file with a check from the last 90 days go straight in.
3. **Do a dry run.** It works out how many companies the test needs, reads every balance, and shows what each source and the live check will cost. A person approves that amount.
4. **Pull from the sources you already own,** all at the same time, then merge them into one row for each company.
5. **Check each company live,** ask the fit question, date the signals, take out the exclusions and rank what's left.
6. **Short of the number?** Show the gap and the price of filling it from the next source. That's a separate yes.

> **A person decides: is this the right market?** The sample page shows 25 companies picked at random and the 10 you're least sure about. Whoever approves the list sees them, and the run waits for the answer. The same page shows what the people search will cost, and that needs its own yes.

**Stretch 2: people**

7. **Search the sources you already pay for first,** then any others, each with its own limit. Every paid source is told who you already have. When a persona still has nobody at a company, show how many gaps there are and what filling them costs. That's a separate yes too.
8. **Merge, check the fit, check the country and rank.** Leave out any country whose rules you haven't checked.
9. **Check who's still in the job,** best-ranked first. When someone fails, the next backup takes the place. At one read a second, 10,000 people take about three hours.

> **A person decides: is this worth paying for?** One card shows the people confirmed for each version against the 3,000 it needs, then the rows, the credits, the cost and the balance after. Approve this run, or cut a version.

**Stretch 3: emails and loading**

10. **Find and check the emails,** then rescue the unknowns and set aside the ones on another website for a person.
11. **Refill the short companies** from the backups. They go through steps 9 and 10 like everyone else.
12. **Take out who you can't email,** using exclusions refreshed that week.
13. **Clean the names, split the versions at random** inside each persona, and keep each company with one rep. Anyone whose account owner doesn't match is held back.
14. **Create the campaign, paused,** with the emails that were approved. They get written while the emails are being found, so both arrive here together. Load ten people, at least one for each version, and read them back from the sending tool.

> **A person decides: would you send these?** Ten finished emails on one page, each beside the person it's going to. Whoever approves the emails says yes in writing.

15. **Load everyone else,** count them in the tool against the file, and read ten more at random.
16. **Record the campaign and the date** on every person in the master list, so nobody ends up in two campaigns at once.

## When something fails

| What fails | What it does |
|---|---|
| A source is down or refuses the key | The others finish. The message says which one is missing, and a person decides whether to go on without it |
| A paid call never answers | It counts as spent and isn't repeated. A person checks the balance first |
| A step reaches its limit | It stops, keeps what it has and says how far it got. Going further needs a new yes |
| There aren't enough people for a version | Three choices on the card: cut the version, loosen one filter, or start with this batch and add the next one later |
| The same drop reason keeps coming up | It suggests one filter change and shows how many companies that would bring back |
| A loaded person doesn't match the approved email | Nothing else loads, and the ten are taken out |
| The customer list is more than a week old | Loading waits until there's a new one |

## Prove it works

Make a list of 25 companies where you already know the right answer, then tick off each one:

1. The wrong country, the wrong size, a customer, a customer's sister company and a competitor all come out, each with the right reason.
2. A limit of one dollar stops the run before a dollar is spent.
3. Turn the run off halfway and start it again. Nothing is paid for twice.
4. A person who left last month is replaced by the next backup.
5. Someone on the block list never reaches the file.
6. Someone already in a campaign is held back.
7. Ten people land in a paused campaign, and all ten read the way you approved them.
8. The number that came in equals the number loaded plus the number dropped, at every step.
