# Stage 5. List Building and Enrichment

**This stage decides** exactly which companies and which people get the email, checked one by one before anything is sent. It comes before the copy, because you write to the people who are really on it.

**It depends on:** the agreed audience from stage 3 and the campaign plan from stage 4.

**Read first:** `guides/07-company-list.md` and `guides/08-people-list.md`. Open `automations/3-list-run.md` when they want it to run by itself.

## The method in this stage

| The idea | Why it holds | Bring it home with |
|---|---|---|
| **Cast wide, then filter** | Titles and categories are messy. On one real list, a wide search kept about 60% more of the right people than exact titles did | Show them three good people that exact titles would have missed |
| **Believe the live page, and not the database** | Between 4% and 33% of the people a source returned had already left, depending on the source | Check three companies and three people together before running the rest |
| **Never pay for a record that failed the step before** | Companies are agreed first, then people are confirmed, then you pay for emails | Show how many rows dropped out before the paid step, and what that saved |
| **A filter removes, a preference ranks** | Too many filters leave you with a tiny list, and nobody notices what was lost | "Would you really turn this company away?" |
| **Every drop gets a reason** | The most common reason tells you which filter to fix | Read the top three reasons together |

## Ask

1. Is there a list somewhere already, such as an old export, a CRM or a past campaign?
2. Can you export your customers, your open deals and everyone who has asked you to stop? Where is that kept?
3. What's the most you want to spend on data for this first batch?

## Do

**Write the page before touching a tool.** Fill in `list-plan.md`: the filters, the four word lists for each kind of buyer, and who's left out. Then test the word lists on 10 titles that must pass and 10 that must drop. That's free, and it catches most mistakes.

**Companies**

1. Work out how many companies the first batch needs. Enough people for the first two weeks is plenty.
2. Start with what's on file, then the sources in `my-tools.md`. Translate each filter into that tool's own words, and look up its category names. Two tools rarely mean the same thing by the same word.
3. Pull 50 first. Check 25 of them by hand against the company's own site and its LinkedIn page. Fix the filter before pulling more.
4. Merge, check each company live, date the signal, and take out the exclusions by parent company as well as by website.
5. **Show 25 picked at random and the 10 you're least sure about.** Nobody searches for people until they say yes to the market.

**People**

6. Search wide on broad title words, then filter with the word lists. Every person you drop gets a reason.
7. **Check that each person is still in the job** before spending anything on email addresses.
8. **Show the spend and wait.** How many confirmed people for each message, how many rows, the most it can cost and the balance after.
9. Find the emails with their finder, check them with a separate checker, and keep only the ones that pass.
10. Take out anyone who must not be emailed, once more, on fresh lists.

**Run every paid step on 10 rows, then 100, then the rest.** Look at the results at each size.

## With their tools

- **A data tool with a connection you can use:** do the searches yourself, show the count first, and stop at the limit they gave you.
- **A tool without one:** write the exact filters for them to paste, in that tool's words, and read the export they give you back.
- **No data tool:** `guides/by-hand.md` has the free route, and it's fine for the first 100 people.

## Save

- `my-outbound/list-plan.md` from `templates/list-plan.md`.
- `my-outbound/list.csv` with the columns in `templates/list.csv`. Each row keeps its source, the date of each check and the result.
- `my-outbound/never-email.csv` from `templates/never-email.csv`.

These files hold people's contact details. The `.gitignore` here keeps `my-outbound/` out of git, so don't move them somewhere public.

## Finished when

- [ ] At least 23 of 25 random companies are ones they'd be glad to win.
- [ ] Every person was confirmed in the job, and every address passed a separate check.
- [ ] Everyone who must never get an email is out, matched on the parent company too.
- [ ] The person who decides approved the list in writing.
- [ ] You could explain why any one person is on it.
