# Stage 7. Inbox Management, CRM and Automation

**This stage decides** what happens in the minutes after somebody answers, and whether you can prove later which message brought the deal. Set it up while the list and the emails are being made.

**It depends on:** the tool map from stage 2, and the named person who answers replies.

**Read first:** `guides/10-reply-system.md`, `guides/11-answering-replies.md`, and "Set up the CRM" in `guides/12-crm-and-results.md`. Then open the setup page for their CRM, `guides/crm-setup-hubspot.md` or `guides/crm-setup-salesforce.md`. Open a file in `automations/` only when you're about to plan that part.

## The method in this stage

| The idea | Why it holds | Bring it home with |
|---|---|---|
| **The first minutes matter most** | They've just read your name, and they're probably still at their desk | Time one practice reply together, from the alert to the answer |
| **A no is as urgent as a yes** | Writing again to somebody who said stop costs you their goodwill, and it can break the law | Send a test "no thanks" and watch it stop everywhere |
| **The machine sorts and drafts, and a person sends** | People who put up a hand and feel a machine on the other side tend to leave | Have them edit one draft until it sounds like them |
| **Build small until a message works** | Automation around a message nobody answers is wasted work | "What would go wrong if somebody did this by hand for three months?" |
| **Credit can't be worked out afterward** | Six months later nobody remembers which email started a deal | Agree in one sentence what counts as started by outbound, before there's money in it |

## Three things have to work before launch, at any size

1. A yes reaches a person where they work, with one link that opens the thread.
2. A no stops that person everywhere, at once.
3. The list of people who must never get an email is current, and it's loaded in the sending tool too.

Everything else can wait for a message that works.

## Choose how much to build now

Go through `my-tools.md` and give each part one of three answers.

| Part | By hand, fine for a first test | With what their tools include | Built for them |
|---|---|---|---|
| **Alert on a yes** | Someone checks the inbox at set times | The sending tool's own notification to email or chat | `automations/1-reply-card.md` |
| **Stopping a no** | Someone does it the same day, in every tool | The sending tool's own opt-out and block list | The same guide |
| **Drafting the answer** | First lines from guide 11 | The inbox's own drafting, when it reads your answer sheet | The same guide |
| **Getting it into the CRM** | Someone adds it the same day | The sending tool's own link, with automatic deals turned off | `automations/4-crm-link.md` |
| **Counting results** | One page, filled in each month | The tool's report, with automatic replies taken out | `automations/5-results-page.md` |

Say which you'd choose for each, and why. For a first campaign, most people need the middle column for the first two rows and by hand for the rest.

## How to plan a build with them

When a part is worth building, don't start with a tool. Do this:

1. **Open the build guide** and read it to the end, including "The smallest version worth having" and "Prove it works".
2. **Fill in the parts table** with their tools. For each part, find out from the tool's current developer pages whether it can do that job: does it tell other tools when a reply arrives, can it save a draft, can it send from the same address in the same thread?
3. **Name the gaps out loud,** and offer the smallest version that works without them.
4. **Write the build plan** in `my-outbound/automations/{name}.md`: the steps in order, which tool does each, what each needs access to, what happens when it fails, how you'll prove it and how to switch it off.
5. **Get a yes on the plan.** Then build with a test inbox and one fake person, never on live replies.
6. **Prove it** with the list in the guide, and write each result down.
7. **Turn it on for new replies only.** Never let it run through old ones.

If they have a developer or an automation specialist, that plan is what they hand over.

## The answer sheet

Fill in `answer-sheet.md` with the person who answers. It holds the offer in plain words, the proof you may quote, an answer to each common objection, the pricing rule, the lead magnet and who sends it. Then practice: send one test yes, and time how long it takes them to answer it.

## The CRM

Assume their sales team already works in one, most often HubSpot or Salesforce. You add a campaign and a few fields to it, and you leave everything else as it is.

1. Agree in writing what counts as a deal that outbound started, and for how long after an email.
2. Ask which plan or edition they're on, because it decides what can run by itself. The setup page says what each one can do.
3. Go through that page in order: write down what already runs, then make the fields, the campaign, the way a person gets in, the automation, the reports and the never-email export. Read the vendor's current help page before each step, since menus move.
4. Show each change and wait for a yes before you make it. Use a sandbox when there is one, and one test record when there isn't.
5. Take one fake person from a reply all the way to a won deal, then delete it. Check first what fires in their CRM when a deal is won.

**Another CRM?** Guide 12 lists the fields and the two things it has to do. Look up how theirs does each one.

## Test every kind of reply

Send one real reply for each label from a test inbox, then the awkward ones in guide 10. Write down what happened to each. Test the no's hardest.

## Save

- `my-outbound/answer-sheet.md` from `templates/answer-sheet.md`.
- `my-outbound/crm-setup.md` from `templates/crm-setup.md`.
- `my-outbound/automations/`, one plan for each part they build.

## Finished when

- [ ] A test yes reached the right person, on their phone, with a link that opened the thread. By hand, they found it at the next set time and answered from the address that wrote.
- [ ] A test "no thanks" stopped that person in every tool.
- [ ] An alert nobody touched reached the backup. By hand, the backup has the same set times on the days they cover.
- [ ] Every kind of reply was tested once, and the results are written down.
- [ ] The person who answers has claimed, answered and called one practice reply.
- [ ] One fake person went from a reply to a won deal, and everything they left behind is deleted.
