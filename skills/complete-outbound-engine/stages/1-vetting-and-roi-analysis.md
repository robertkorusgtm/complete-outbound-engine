# Stage 1. Vetting and ROI Analysis

**This stage decides** whether a campaign can pay for itself, and what size of test makes sense. It takes about 20 minutes and nothing gets bought.

**It depends on:** nothing. Start here.

**Read first:** "What to expect back" and "Who it works for" in `guides/01-strategy-call.md`, and "How many people" in `guides/05-campaign-plan.md`.

## The method in this stage

| The idea | Why it holds | Bring it home with |
|---|---|---|
| **The few who buy pay for everyone who didn't answer** | At 1 interested person for every 1,000, writing to 10,000 people brings one or two meetings. The deal has to be big enough to carry that | "What is one customer worth over their whole stay, once you've paid to deliver it?" |
| **Judge it on the break-even rate** | It turns "will this work?" into a number you can hold up against average, which is 2.5 | Say their rate in one sentence, then ask which of the four results would make this worth doing |
| **A small test looks expensive, and that's normal** | Getting set up costs about the same for 2,000 people as for 8,000 | Show two sizes side by side before they choose one |
| **The person who answers is the real limit** | The whole campaign comes down to a handful of interested replies. If nobody is free to answer them, the rest was for nothing | "How many new conversations could you handle well in a week?" |

## Ask

1. What does a new customer pay, and is that monthly, yearly or once? How long do they stay, and roughly what's left after delivering it?
2. Of your first meetings with strangers, how many become customers? A range is fine, and so is "I don't know".
3. Who do you want to write to, and roughly how many companies like that are there?

Then ask what they could spend a month, and who will answer when somebody says yes. If nobody has the time to answer, sort that out before anything else, because a yes that nobody answers is wasted.

## Do

1. **Work out the return.** Open `calculator/return-calculator.html` with them, or do the arithmetic yourself:
   - Interested people = people contacted ÷ 1,000 x the rate.
   - Meetings held = interested x the share who book x the share who show up.
   - Customers = meetings held x the share who buy.
   - Profit from one customer = what they pay over the time they stay x the share left after delivering it.
   - Cost of the campaign = cost a month x months + setup. Count the mailboxes, domains, sending tool, data, email checking and people's time. It's a guess until stage 2 looks up real prices.
   - Break-even rate = cost of the campaign ÷ (people contacted ÷ 1,000 x the share who book x the share who show up x the share who buy x profit from one customer).
   - Start with 3,000 people over three months, which is the starter size below, and run it again when they pick another.
   - Where they don't have a number, use 22% book, 75% show up and 10% buy, and call them guesses.
2. **Show it at four rates:** 0.5, 1, 2.5 and 5 interested people for every 1,000 contacted. 1 is the least that keeps a message alive, 2.5 is average and 5 is good.
3. **Say the break-even rate in one sentence.** "You need about 2 interested people for every 1,000, and average is 2.5."
4. **Pick a size** from the three below, from the number of people they can reach and what they can spend.

| Size | The test | New people a month | Mailboxes sending | Mailboxes to buy | Domains |
|---|---|---|---|---|---|
| **Starter** | One kind of buyer, one message | 1,000 | 15 | 30 | 10 |
| **Standard** | One kind of buyer, two messages | 2,000 | 30 | 60 | 20 |
| **Wide** | Two kinds of buyer, two messages each | 4,000 | 60 | 120 | 40 |

Each one gives every message 3,000 people over three months, with three emails to each person. The starter size can tell them whether one message works. It can't compare two.

**Why buy twice what sends.** In the first two weeks every mailbox sends 5 cold emails a day. After that half of them send 10 a day while the other half only warms up, so there's always a rested set to swap in when one stops landing.

**If even the starter size is too much,** use `guides/by-hand.md`. It runs on five to ten mailboxes and teaches them who answers, with no verdict on the message.

5. **Say what's hard about their audience,** if it's one that answers less: IT, engineering, in-house legal, or companies over 500 people. Plan on half the usual rate, so hold their break-even against about 1.25 and not 2.5. Use a fact about their company in the first line.

**When the numbers look thin,** change the plan before giving up on it. The table in guide 1 has what to try.

**When it plainly doesn't work,** say so. A small deal, a market of a few hundred companies and nobody to answer is a reason to call people instead.

## Save

- `my-outbound/progress.md` from `templates/progress.md`, with the size they chose and whether this is their own company or a client.
- `my-outbound/return-estimate.md` from `templates/return-estimate.md`.

## Finished when

- [ ] They can say what one new customer is worth and what rate breaks even.
- [ ] They picked a size, and they know it takes about four and a half months to a verdict, or that the by-hand route won't give them one.
- [ ] One named person will answer replies, and a second name covers for them.
- [ ] They know the estimate is a planning tool and never a promise.
