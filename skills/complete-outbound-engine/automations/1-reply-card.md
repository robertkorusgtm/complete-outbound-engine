# 1. The reply card

**It starts when** a reply lands in the shared inbox. **It ends when** a person has answered and what happened next is on record. The rules for what to say are in [guide 11](../guides/11-answering-replies.md). This is the machinery under them.

## Fit it to your tools first

This is a description and not a finished workflow, because the right one depends on what you already use. Read `my-tools.md`, look up each question below in your tool's current help or developer pages, and write the answers down before anybody builds.

| Part | What your tool has to do | When it can't |
|---|---|---|
| Hearing about a reply | Your sending tool or inbox tells another tool the moment a reply arrives, usually called a webhook | Check the inbox every 5 minutes on a schedule, and keep a list of what you've already seen |
| Posting the card | Your chat tool lets another tool post a message and change it later | Post a new message for each change, or send an email |
| Buttons | Your chat tool sends a button press back to your automation | An emoji on the message to claim it, and a link to the thread for everything else |
| Saving a draft | Your inbox lets another tool save a draft in the thread | Put the draft in the card for a person to copy |
| Sending from the card | Your inbox can send from the same address in the same thread when asked | Leave this out. Open the thread and send from there |
| Work hours and days off | One place says who works when | A small table with names, hours and time zones |

**The smallest version worth having:** a message with the reply, the person and a link to the thread, one owner tagged, and a second message to the backup when nobody has answered in 15 minutes.

## What it's made of

| Part | Its job |
|---|---|
| **The reply inbox** | Holds every thread. Tells the automation when a reply arrives, when a label changes and when your own answer goes out. Can save a draft and send it from the address that wrote |
| **Two automation flows** | One makes the card and keeps it up to date. The other answers every button press |
| **Your team's chat tool** | Shows the card, changes it and opens the form. In Slack this takes a small app of your own, because the ready-made approval steps in most automation tools can approve a message but can't edit one |
| **Two AI models** | A small, cheap one sorts the reply. A stronger one writes the draft |
| **Who answers** | One list: each sender, their backup, their manager, work hours, time zone and days off |
| **The answer sheet** | The offer, the approved answers, the pricing rule, the free thing. Guide 11 has the full list |
| **The card table** | One row for each card, so every flow knows its state |

## From a reply to a card, in order

1. **Drop what isn't a reply.** Warmup mail and your own addresses go out first.
2. **Sort it.** Every message goes through this, even on a thread that already has a card, because a yes on Monday can turn into "remove me" on Tuesday. The small model picks one of the nine labels in [guide 10](../guides/10-reply-system.md). In the same call it answers a second question: is there anger, a legal word, a privacy question, or "is this automated?"
3. **Put the label in a queue, one at a time.** It looks unnecessary, and without it one reply can bring two alerts.
4. **If the answer to the second question is yes,** stop all contact, close any card that's open on the thread and write the row first. Then send a private message to the named senior person with the reply, what you sent and where you found the address. There's no draft and no card in the channel, and nothing below runs.
5. **Split by label.** Wants a meeting, Wants more information, Positive and Wrong person carry on to the next step. A no is tagged, unsubscribed and blocked, with no alert, and it closes a card that's open. Out of office and automatic replies go to the two quiet jobs below. Anything the model can't label goes to a person to read.
6. **Check for a card already open on that thread.** If there is one, post the new message under it, tag the owner, write a new draft and stop here.
7. **Find the owner.** Whoever owns the account in the CRM comes first. If nobody does, it's the rep whose mailbox wrote. If that person is off today, it's their backup.
8. **Post the card right away** with what's known, and write its row. Nothing slow may hold this up.
9. **Schedule the nudges,** counted in work time: a direct message to the owner at 5 minutes, the backup at 15, the manager at 60. Outside work hours the clock starts at 8 AM the prospect's time. The day ends with one list of every yes still waiting.
10. **Fill in the rest within a minute:** the warnings (a customer, an open deal, somebody else's account), then the draft, then the mobile number when one is found. With a number, the card says to call first and send straight after. When the campaign ran on more than one channel from the start, the number is already on file.
11. **For a handoff, look up the person they named right away,** then run the job check and the email check for that one person. The card shows the match and a draft to them that says who sent you.
12. **Do the bookkeeping last:** the tag, the interested mark and the CRM record. It still runs within a couple of minutes, and it never waits for the rep to answer.

## How the draft gets written

1. Gather the whole thread, the answer sheet, what you know about the company with its source, two or three of the sender's own recent answers, and two free times from their calendar in the prospect's time zone.
2. Run [the drafting prompt](../prompts/7-draft-the-answer-to-a-reply.md). It asks for two to four sentences that answer the question first and end on one next step.
3. **Check the draft with plain rules, not another model.** Every number, price, date and link in it has to be in the sheet, the thread or the calendar. Anything that isn't becomes "needs a fact".
4. Put it on the card with those gaps in bold.

## What each button does

| Button | Straight away | Then |
|---|---|---|
| **Claim** | The card says who has it and since when | The 5 and 15 minute nudges are canceled. The 60 minute one stays |
| **Edit and send** | A form opens with the draft, the sender and the recipient | It won't send while a "needs a fact" is left. It sends from the same address in the same thread, reads the thread back, and only then says "Answered" |
| **Open thread** | The thread opens in the inbox | Nothing changes |
| **Not a yes** | Five choices | The label changes in the inbox, which runs that label's own steps. The nudges stop and the correction is kept. A handoff to a colleague is one of the choices, and it still counts as interested, so the nudges carry on |
| **Snooze** | One hour, this afternoon or tomorrow at 8 AM | The owner's nudges move. The manager's still counts from the first reply |
| **Hand it over** | Pick a colleague | The new owner is tagged and gets their own 5 and 15 minutes |
| **Meeting booked, Went quiet** | A booking asks for the day of the meeting and saves today's date beside it | Both go to the CRM |
| **Write to the person they named,** on a handoff | The draft to them opens, once the job check and the email check have passed | The rep sends it the same day, and it says who sent you. If a check fails, the card says which one and the rep asks for an introduction instead |
| **I've handled it,** on the private message | It closes, with who and when | That person stays blocked |

- **When two people press Claim,** the first one wins and the second is told who has it.
- **When someone answers from the inbox and never touches the card,** the inbox reports your own outgoing message, and that marks the card answered. Without this the nudges chase people who have already done the job.
- **Read the thread once more right before anything is sent.** The person may have said no while the draft was open, and then nothing goes out.

## What each row keeps

The thread, the person and the company. The campaign, the version and which email they answered. The label, how sure the model was, and whether the sensitive flag was on. The owner and the backup. When it arrived, was posted, claimed and answered, and by whom. The machine's draft beside what the person really sent. The outcome. The ID of every message that comes in, because that's how you tell a repeat from a second reply. The IDs of the chat message and its three nudges, so they can be changed or canceled.

**The draft beside the sent answer is the most useful thing here.** After 100 of them you can see which kinds of reply need no correction, and which ones still need a person to think.

## Two quiet jobs that run beside it

**Someone is out of office**

1. The small model reads the return date from the message.
2. The person's sequence pauses, and the day to carry on is saved: two working days after they're back, or a week from today when there's no date.
3. Every morning, a check picks up everyone whose day has come and starts their next email.
4. If your tool can't pause one person, stop them there and add them to a small campaign that holds only the emails they haven't had.

**Someone has left the company**

1. Their address is blocked everywhere.
2. If the message names a replacement, that name goes to the next list check with the company. Nobody gets an email because an automatic message mentioned them.

## When something fails

| What fails | What it does |
|---|---|
| The sorting model gives no answer | The card still posts as "Unsorted, please read". Missing a yes costs more than a false alarm |
| The draft fails or takes over two minutes | The card stays, with "No draft. Write your own" |
| The chat tool refuses the card | Two more tries, then an email to the owner and an alert to the builder |
| The answer doesn't send | The card stays open and says so. The words are saved as a draft in the inbox |
| The same reply is reported twice | The message ID is already in the table, so the second one is ignored |
| Everything was down for an hour | An hourly check compares interested threads in the inbox with rows in the table, and posts a card for any that have none |

## Prove it works

Use a test inbox and a private channel, and tick off each one:

1. A yes brings a card within a minute, on a phone, with the right owner.
2. Claim stops the first two nudges and leaves the third.
3. Edit and send lands in the same thread, from the same address, and the card changes only after it has arrived.
4. A draft with a gap in it won't send.
5. An answer typed in the inbox marks the card answered.
6. A second message from the same person goes under the first card. When that message says "remove me", the card closes, no draft is written and the person is blocked.
7. A yes at 11 PM waits, then alerts at 8 AM their time.
8. "I'll pass this to our lawyer" reaches one person privately, stops everything, and has no draft. A plain "no thanks" brings no card at all.
9. "Not a yes" with "Do not contact" blocks the person in every tool.
10. Turn the sorting model off, and a card still arrives.
