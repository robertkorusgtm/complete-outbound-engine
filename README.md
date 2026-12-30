# Complete Outbound Engine

Use this folder to set up cold email end to end on the tools you already have, so you finish with a live campaign and a date for your first review. Open it in an AI assistant that reads the files and walks you through all eight stages, or read the pages yourself without an assistant.

## When you type "start my outbound"

First, the assistant asks three questions:

1. Is this for your own company or a client?
2. What do you sell, and to whom?
3. Have you sent cold email before?

From there it takes you through eight stages in order, saving every finished page in a `my-outbound` folder on your computer so you can stop and come back. It asks which tools you already use and reads their current help pages to fit each step to your setup. It also explains why each step works, so by the end you know the method and could run the next campaign yourself.

| Stage | What you do | What you have at the end |
|---|---|---|
| 1. Vetting and ROI Analysis | Enter price, margin and close rate | Possible return plus people and mailbox counts |
| 2. Email Infrastructure and Deliverability | Map and test your tools, buy mailboxes and start warmup | Tool map and mailboxes warming up |
| 3. ICP, Segmentation and Signals | Choose the buyer and look for a signal | An audience page |
| 4. Offer and Lead Magnet Creation | Build the offer and lead magnet | Offer and magnet, each with a named person delivering it |
| 5. List Building and Enrichment | Find companies and people, then check them | Checked list for the first two weeks |
| 6. Copywriting and Sequencing | Write emails to real people | Ten finished emails to ten real people |
| 7. Inbox Management, CRM and Automation | Set up who answers and how | Your own person sees a yes in minutes while a no stops further emails to that person and your CRM shows results |
| 8. Launch, Optimize, and Iterate | Run the placement test and launch checklist | Live campaign and date for the first review |

The assistant never buys, loads or sends anything without a yes from you. Each tool has to pass a real test first, such as replying to your own test email and checking that the next one never comes. Stage 7 adds a campaign and a few fields to the CRM you already run so you can trace replies, meetings and deals back to the campaign. You get the full setup for HubSpot and for Salesforce, and nothing is written to your CRM without a yes.

Before moving to the next stage, the assistant checks that everything in the current one is done and writes down anything unfinished you accept as a risk. Four things can't be skipped that way:

- Every mailbox that sends has to warm up for at least 14 days.
- A placement test has to pass.
- People who must never get an email have to be off the list.
- The opt-out has to work.

## Getting it running

The folder works with Claude and Claude Code, plus Codex and Cursor or any other assistant that reads skills. Follow the steps below to put it on your computer, then open it and type "start my outbound". If you opened the folder itself, typing "start" is enough.

### The Claude app, on the web or your computer

1. Go to **Customize**, then **Plugins**, then **Add**.
2. Choose **Add marketplace**, then **Add from a repository**.
3. Paste `robertkorusgtm/complete-outbound-engine` and install the plugin it shows.
4. Open a new chat and type `start my outbound`.

### Claude Code

Run this in a terminal, then open Claude Code in the folder where you want your work saved:

```
claude plugin install complete-outbound-engine --marketplace robertkorusgtm/complete-outbound-engine
```

### Codex, Cursor and other assistants

You need [Node.js](https://nodejs.org) for this one. Run it in the folder where you want your work saved:

```
npx skills add robertkorusgtm/complete-outbound-engine
```

### No installing

1. Click the green **Code** button at the top of this page, then **Download ZIP**.
2. Unzip it, then open that folder in any assistant that can read files on your computer.
3. Type `start`.

### Reading it yourself

Open [the first stage](skills/complete-outbound-engine/stages/1-vetting-and-roi-analysis.md) and go in order. The stage pages talk to an assistant, so "they" and "them" in there mean you. When you have no tools for something, [the by-hand guide](skills/complete-outbound-engine/guides/by-hand.md) covers it.

## What you need before you start

Before you start, you need something you already sell to a business buyer and someone who will answer replies the same day. You'll also need a CRM such as HubSpot or Salesforce, plus a card for mailboxes and data.

## How long it takes and what it costs

The fastest schedule is two calls or working sessions in two weeks, with the first emails going out in week 3. Those calls or sessions are with your own team or with your client when you run an agency, and we aren't on them. Mailboxes need at least two weeks of warmup first because that's the shortest time any mailbox seller we checked recommends, though three to four weeks is the usual advice and anyone who can wait four weeks should. Each mailbox sends 5 cold emails a day for the first two weeks and then 10, and the launch moves if the placement test fails.

You'll need about four and a half months from the start to get a real verdict on a message. The smallest setup that can tell you whether a message works takes 30 mailboxes on 10 domains and about 1,000 new people a month for three months. A smaller by-hand version runs on five to ten mailboxes and teaches you who answers, though it won't give you a verdict on the message.

Before you buy anything, the calculator in stage 1 works out whether a campaign can pay for itself. In December 2026 resellers' own price pages showed Google mailboxes at about $2.50 to $4 a month each, which brings 30 of them to roughly $75 to $120 a month. You pay for your own sending tool and data plus email checking on top of that, and stage 2 looks up current prices with you because those vary a lot.

By our working numbers, a message needs at least 1 interested reply for every 1,000 people to be worth keeping. Getting 2.5 interested replies per 1,000 is average, and 5 is good.

## Results from campaigns like this

These are rounded numbers from campaigns we've run, with client names left off. They show what happened for someone else and aren't a promise of what you'll get:

- A marketing company had about 70 interested replies and 35 new deals opened in its best month.
- A software company whose emails landed in the inbox about half the time got close to 100% six weeks after we rebuilt its sending setup.
- A company that offered a free assessment got 7 interested replies in two weeks.
- On a list we built for ourselves, we ended up with a checked work email for 93% of the right people.

## What's in the folder

Along with the eight stages, the folder holds a made-up company worked through every stage so you can see what finished pages look like. You also get a signal library with 390 sourced reasons to write to a company now, plus five written guides for building automations that each start with the smallest version worth having.

Everything is inside [`skills/complete-outbound-engine`](skills/complete-outbound-engine):

| Folder | What it holds |
|---|---|
| [`stages`](skills/complete-outbound-engine/stages) | The eight stages, each with the ideas behind it, what to ask, what to do and when it's finished |
| [`guides`](skills/complete-outbound-engine/guides) | The method behind each stage, the full setup for HubSpot and for Salesforce, and how to do it all by hand |
| [`automations`](skills/complete-outbound-engine/automations) | Five build guides to fit to your own tools |
| [`prompts`](skills/complete-outbound-engine/prompts) | Eight prompts you can also use on their own |
| [`signals`](skills/complete-outbound-engine/signals) | 390 reasons to write to a company now, with sources |
| [`calculator`](skills/complete-outbound-engine/calculator) | What a campaign could return. Download it and open it in a browser |
| [`templates`](skills/complete-outbound-engine/templates) | The blank pages you fill in |
| [`example`](skills/complete-outbound-engine/example) | A made-up company, taken through all eight stages |

## What this doesn't do

This isn't for newsletters or email to people who signed up, and it isn't legal advice. There's no list of people or sending tool bundled inside. The tools it names are examples, and there are plenty of others for every job. The five automation guides aren't ready-made files to import either, because each one has to fit the tools you already use.

## Who made it

Korus GTM made Complete Outbound Engine, and we run outbound for our own clients as one part of GTM Engineering with RevOps DNA. GTM Engineering means building systems to find and move revenue and putting AI agents on repetitive work, so people spend their time on conversations and judgment calls. RevOps DNA means we start with the CRM and how leads and deals move through it, then add strategy and custom workflows across inbound and outbound.

The client owns everything we build and we train their team to run it, and you can read more at [korusgtm.com](https://korusgtm.com). Everything here is free under the MIT license so anyone can use it, change it and use it with their own clients.
