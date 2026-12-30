# Stage 3. ICP, Segmentation and Signals

**This stage decides** which companies come first, which people inside them hear from you, who never does, and whether there's a reason to write to them now.

**It depends on:** three real customers they'd like more of, and somebody who can say yes to the audience.

**Read first:** `guides/01-strategy-call.md`, `guides/02-audience.md` and `guides/03-signals.md`.

## Before call 1

1. **Send the intake form,** `templates/intake-form.md`, when this is for a client or when somebody else knows the customers best. Ask for it back a day before the call. When the user knows the answers, skip it and ask here.
2. **Research first.** Run `prompts/1-research-the-company.md` with what you already have. It finds what the call shouldn't have to spend time on.
3. **Prepare the call.** Run `prompts/2-prepare-the-call.md`. It gives them an agenda to send, a run sheet and a listening sheet.
4. **An agency holds call 1 with its client.** A company doing this for itself holds the same hour with whoever leads sales. If the user is that person, you can run the questions in this chat.

They read the agenda before it goes to anyone.

## Call 1, about 60 minutes

You're after three real companies, the situation that made each one buy, and one filter you can look up from outside. The question bank in guide 1 has everything, in order.

When you're asking the questions here in the chat, take one customer at a time. Ask for the last time it happened and stay on that story. When an answer sounds like marketing, use the follow-ups in "When the answer is generic".

## After call 1

1. **Build the audience page.** Run `prompts/3-turn-the-call-into-an-audience.md`. Show two to four segments with their scores, and say which one you'd start with.
2. **Look up 20 real companies** for the top segment, each with a link that shows it fits. If you can't find 20, that tells you something about the segment.
3. **Write who never gets an email.** Customers, open deals, partners, competitors, people who asked you to stop, and the parent and sister companies of all of these.
4. **Look for a signal.** Run `prompts/4-find-the-signals.md` with the five closest matches from `signals/signal-library.csv`. Filter by the kind of company they sell to, and never paste the whole file into the chat.
5. **Test it honestly.** Seven tests, then 20 companies checked by hand. "There isn't a good one" is a fine answer, because a campaign can run without a signal when the offer is strong.

**When the data has to come from a tool they pay for,** check that it can be pulled before you put it in the plan. Ten rows is enough to find out.

## On call 2

Stage 4 adds the offer, and both get agreed on the same call. Show three segments, five companies under each, the people left out, and the signal as one real company with the line it would write. End on: "We start with this segment and these people, and we leave these out for now. Is that a yes?"

## Save

- `my-outbound/strategy.md` from `templates/strategy.md`, one for each audience.
- `my-outbound/signal.md` from `templates/signal.md`, or one line in `strategy.md` that says you chose to run without one.
- The buyers' own words, copied exactly, in `strategy.md`. They become the first lines of the emails.

## Finished when

- [ ] They can describe three real companies and finish this sentence for each: "If I see this situation happening, they're a perfect target."
- [ ] One segment is chosen, and it scored 10 or more with no zero on need or on visible from outside.
- [ ] The person who decides has looked at 20 real companies and agreed they belong.
- [ ] The list of who never gets an email exists, with who keeps it current.
- [ ] The signal passed all seven tests, or the page says there isn't one.
