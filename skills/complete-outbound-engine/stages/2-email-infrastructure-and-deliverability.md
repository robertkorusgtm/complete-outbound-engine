# Stage 2. Email Infrastructure and Deliverability

**This stage decides** which tool does each job, and it starts the one thing nobody can speed up, which is warmup. Do it in the first three days.

**It depends on:** the size from stage 1, and the real names of the people the emails will come from.

**Read first:** `guides/fit-it-to-your-tools.md` and `guides/06-sending-setup.md`.

## The method in this stage

| The idea | Why it holds | Bring it home with |
|---|---|---|
| **Choose for the job, then the tool** | Tools change and the eight jobs don't. When you know the job, you can swap a tool without starting over | "What would stop if this tool disappeared tomorrow?" |
| **Everything on a domain shares its reputation** | One bad mailbox can take the others on its domain down with it. That's why there are three at most, and never on the main domain | "What would it cost you if your normal company email started landing in spam?" |
| **New mailboxes start small** | One that sends a lot in its first days looks like a spammer. Two weeks of warmup is the shortest anyone recommends, three or four is more common, and the placement test has the last word | Work out their launch date together from the day warmup starts |
| **Only a placement test shows where the email lands** | Bounces and replies can look healthy on a domain that's failing | Read the first test result together, Google and Microsoft apart |
| **Count what was sent** | A tool can say 30 a day and send 3 | Have them read yesterday's real number out of the tool |

## Part 1. Map the tools they already have

Ask for all of it in one go. Most people can answer from memory:

1. Which CRM do you use, and who has admin access?
2. Which tools do you pay for today for finding companies, finding people, finding emails or sending email?
3. Where does your team talk, such as Slack or Teams, and do you use anything to connect tools, such as n8n, Zapier or Make?

Then go through the eight jobs in `guides/fit-it-to-your-tools.md` and fill in `my-tools.md`, one row for each job. For every row:

1. **Start with what they own.** Look up in that tool's current help pages whether it can do what the job needs.
2. **Say one of three things:** it does the job, it does part of it, or they need something else.
3. **When something is missing,** show two or three choices with what each costs today, from the sellers' own pages. Start from the examples in `guides/fit-it-to-your-tools.md`, and look beyond them, because there are plenty more. Say which one you'd pick for them and why. They choose.
4. **Say what it can't do.** A gap found today is cheap. The same gap found on launch day isn't.

**Prove each connection.** Every job in that guide ends with a check. Run it, or have them run it and tell you what they saw. Write the result and the date in `my-tools.md`. Some proofs have to wait. The filters for job 3 come out of stage 3, the alert and the CRM are proved in stage 7, and the placement test runs in launch week. Write "waits for stage 3" where the date would go. A tool that says "connected" hasn't been proved yet.

## Part 2. Buy the mailboxes

Go through guide 6 in order:

1. **Type and seller.** Show the table of mailbox types. Google Workspace through a reseller at low volume is where the guide starts most people.
2. **Names.** Suggest twice as many domains as they need. Never their main domain.
3. **The bill.** Show the count, the cost today, the cost each month and the date everything will be ready. Wait for a yes on the exact amount.
4. **Buy one first,** check it arrived, then the rest slowly.
5. **Two or three mailboxes on each domain,** and never more than three.
6. **Records, one-page site, photo and signature.** Check the DNS records with a second tool.
7. **Filters first, then warmup.** Warmup mail stays out of the place where people look for replies.
8. **Turn on warmup at about 30 a day** for each mailbox.

Everything a tool can do through a connection, offer to do. Everything else, give them the exact clicks from the tool's current help page.

**Then start the morning count.** From the day after warmup starts, somebody or something counts what each mailbox really sent the day before. The setting on the screen isn't proof. `automations/2-mailbox-setup.md` has the full version, and a daily reminder to look is a fine first one.

## If they already have mailboxes

Ask how old they are, how much they send now and when they last ran a placement test. Run a placement test before you trust them. Mailboxes on their main domain stay out of this.

## Save

- `my-outbound/my-tools.md`, with a proof for every row, or the stage it waits for.
- `my-outbound/mailboxes.csv` from `templates/mailboxes.csv`, one row for each mailbox.
- The earliest launch date in `progress.md`: the day warmup started plus 14 days, moved to the next Wednesday or Thursday.

## Finished when

- [ ] Every job has a tool or a "by hand" beside it, and every proof that can run now has a date. The rest name the stage they wait for.
- [ ] They know what's missing and what it will cost.
- [ ] Every mailbox is on a domain with three or fewer, with SPF, DKIM, DMARC and MX all green in a second tool.
- [ ] Warmup is on, and yesterday's real count has been read at least once.
- [ ] Warmup mail doesn't reach the reply inbox.

Warmup goes on by itself from here. Move to stage 3 the same day.
