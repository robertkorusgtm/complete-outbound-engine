# 4. The CRM link

**It starts when** a campaign is approved. **It ends when** a won deal shows which message to which buyer brought it. The fields, the four statuses and the rules for what counts are in [guide 12](../guides/12-crm-and-results.md), and the setup is written out for [HubSpot](../guides/crm-setup-hubspot.md) and [Salesforce](../guides/crm-setup-salesforce.md). Do that first. This is how the fields get filled in by themselves.

## Fit it to your tools first

This is a description and not a finished workflow, because the right one depends on what you already use. Read `my-tools.md`, look up each question below in your tool's current help or developer pages, and write the answers down before anybody builds.

| Part | What your tool has to do | When it can't |
|---|---|---|
| Finding and creating records | Your CRM lets another tool search, create and change contacts, companies and deals, on your plan | A rep adds the person by hand the same day |
| Campaigns | Your CRM groups contacts by campaign and keeps a status for each one | A property on the contact for the campaign, and one for the status |
| Locked fields | You can stop everyone but the link from changing a field | Name them clearly, and check them in the monthly match |
| Seeing a new deal | Your CRM tells another tool when a deal is created, or runs its own workflow | A list of new deals once a week |
| A test copy | Your CRM has a sandbox | One fake company with a name nobody could mistake, deleted afterward |

**This one can do real damage,** because it writes to the system your sales team lives in. Before you turn it on, write down what already runs in the CRM when a contact or a deal changes, and test against those.

**The smallest version worth having:** flow 1 only. When somebody says yes, find or create the contact, add the campaign and the status, and put a link to the thread in a note. Do the other four by hand once a month.

## What it's made of

| Part | Its job |
|---|---|
| **The sending database** | Remembers everyone you emailed: person, company, campaign, version, signal and dates. It's where the counts come from |
| **One user in the CRM for the link** | Everything it writes is easy to spot, and it can touch only what it needs |
| **The fields and the campaign** | The fields are made once, then one new campaign for each play |
| **Five small flows** | A yes, a meeting, a new deal, the daily count and the monthly match |

## Before the first email

1. Agree in writing what counts as started by outbound, and for how long after an email.
2. Create the fields in a sandbox, then lock the ones called "first" so only the link's user can fill them.
3. Create the parent campaign for the year, then one for this play, with its four statuses. In Salesforce, mark all four as "Responded" and make Interested the default, or the campaign reports zero. HubSpot has no status on a campaign member, so there it's a property on the contact.
4. Save the campaign's ID on the campaign page and beside the campaign in the sending database. Every flow finds the right one through that ID and never by its name. On a HubSpot plan with no campaigns, use the internal value of the dropdown option instead.
5. Take one fake person all the way to a won deal, as guide 12 describes.

## Flow 1: someone says yes

It runs after the alert is posted, so the rep never waits on it.

1. **Find the company** by its website, then by the parent company's. Two matches means a person picks.
2. **Find the contact** by email, then by LinkedIn page, then by name inside that company.
3. **Look before writing.** Read the owner, any open deal and whatever the "first" fields already hold.
4. **Create only what's missing.** An owner that's already there stays. A new record goes to whoever your own rules give it to. In HubSpot it's marked as a non-marketing contact, so it doesn't add to the bill.
5. **Fill in the "first" fields that are empty,** then the "latest" ones, which can change. Kind of buyer, angle, version and signal go in with the first campaign and stay with it, or a deal ends up with one campaign's name and another one's message.
6. **Put them on the campaign** with the status Interested, or Referred us for a handoff.
7. **Add the whole thread as a note,** with a link to it.
8. **Read the record back.** Then put its link under the alert, with a warning when there's an open deal or another owner.

**For a handoff,** the person who passed you on gets a record with Referred us. The colleague gets one only when they answer, with a note of who sent you.

## Flow 2: a meeting is booked, then held

1. The booking tool reports a new meeting, and the flow finds the person by email. If there's no booking tool, the "Meeting booked" button on the card does it.
2. The status moves to Meeting booked, with the date it was booked. The booking tool holds the day it's for.
3. The morning after, the rep gets one message with two questions: did it happen, and are they a good fit? The answers are buttons.
4. "Held" writes the date, the yes or no on good fit, and moves the status. "Moved" waits for the new date. "Didn't happen" keeps the person on the list for a follow-up.
5. No answer in a day means one reminder, then a line on the weekly list.

## Flow 3: a rep opens a deal

1. The rep opens it from the contact, the way they always do.
2. The flow sees a new deal with a contact on it who has a first campaign.
3. It copies the campaign, the contact, the persona, the angle, the version and the signal onto the deal. After that, the copy never changes.
4. It suggests Started, Touched or Neither from the rules in guide 12. Anything unclear is marked for a person.
5. When a deal has no contact on it, the flow looks for anyone you emailed at that company and puts the deal on the weekly list. It never guesses.

## Flow 4: the daily count

Once a day it counts the people whose first email has gone out in each campaign, and writes that one number onto the CRM campaign, or onto your results page when the CRM has nowhere to keep it. The same run adds the month's cost. Nobody who hasn't replied goes into the CRM.

## Flow 5: the monthly match

1. Pull every deal opened in the month.
2. Match each one against everyone you emailed, first by person and then by company.
3. Put the date first emailed on companies that already exist. Never create one here.
4. Sort them into started, touched, neither and needs a ruling.
5. Post the last group with a suggested answer and the reason beside each. A person rules on them.

## Four rules for every write

1. **Read, write, then read again.** A CRM can accept a change and not make it.
2. **Never overwrite** an owner, a stage, an amount or a "first" field.
3. **Every flow can run twice** without making a second record.
4. **When it isn't sure, it asks.** Two matches, a missing campaign or a locked field all become a line for a person.

## When something fails

| What fails | What it does |
|---|---|
| The CRM is down or refuses the write | It saves the person to a waiting list and tries again every 15 minutes for a day, then tells the builder. The alert has already gone out |
| Two companies match | Nothing is written. The rep picks from two links under the card |
| The campaign ID is missing | Nothing is written, and the builder is told. Launch should have caught this |
| A required field in the CRM blocks the record | The error goes to the builder in full, with the person's name, and the rep makes the record by hand that day |

## Prove it works

Take the fake person in [guide 12](../guides/12-crm-and-results.md) from a reply to a won deal. Then check four more things:

1. Run the same reply through twice. There's still one contact and one note.
2. Use a company that has two records in the CRM. Nothing is written, and a person is asked to pick.
3. Take away the campaign ID. Nothing is written, and whoever runs the automation hears about it.
4. Turn the connection off, send a yes, then turn it back on. The record arrives late, and the alert was never held up.
