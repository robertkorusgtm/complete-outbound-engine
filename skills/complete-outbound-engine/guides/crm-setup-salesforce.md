# Setting up Salesforce before the first email

**What this decides:** whether anybody can say, six months from now, which campaign a won opportunity came from. The design, the fields and what each one means are in [guide 12](12-crm-and-results.md). This page is how you build them in Salesforce, in order.

**You need** a Salesforce admin for about a day, a week before launch, and a sandbox when your edition has one. Fields, rules and flows get built in the sandbox and moved across. Campaigns and their statuses are records, so they don't move across. Make a test campaign in the sandbox, and the real one in the live org.

*Checked against Salesforce's own help and training pages in December 2026. We haven't run every step in every edition, so try each one in the sandbox first.*

## What your edition can do

Salesforce [changed its editions in September 2026](https://www.salesforce.com/sales/pricing/). Core replaced Enterprise, Advanced replaced Unlimited, and Pro Suite sits below them. Your contract may still use the old names, so this page does too.

- **Connecting another tool** needs API access. Enterprise and above include it. Professional and Pro Suite sell it as an add-on.
- **Custom fields** have a limit for each object, which is 100 on Professional and 500 on Enterprise. This page adds about 15 to the contact.
- **Campaign Influence** beyond one campaign for each opportunity starts at Professional.

## 1. Write down what already runs

In Setup, list every active flow, validation rule and required field on Contact, Account and Opportunity. Ask what happens in other tools when an opportunity is won, such as an invoice or a message to the whole company. Save the list in `crm-setup.md`. A required field nobody told you about is the usual reason a record doesn't get made.

## 2. Decide between contacts and leads

Use **contacts** when you can. Only a contact can hold a role on an opportunity, and that role is what ties the person to the money. When the company already has an account, the person goes under it.

If your reps work from **leads**, make every person field below on Lead as well as on Contact. Then go to **Object Manager > Lead > Fields & Relationships > Map Lead Fields** and match each pair, because a field nobody mapped is lost when the lead converts. The lead's place on the campaign moves to the contact by itself. Once the fields are locked in step 4, convert one test lead into a new contact and another into a contact that's already there, and compare all the records.

## 3. Make the fields

Go to **Setup > Object Manager**, pick the object, then **Fields & Relationships > New**. [The steps are here](https://trailhead.salesforce.com/content/learn/modules/custom-fields-quick-look/create-a-custom-field). Put them on the page layout as you go.

**On the contact**

| Label | Type |
|---|---|
| First outbound campaign | Lookup to Campaign |
| Latest outbound campaign | Lookup to Campaign |
| Kind of buyer | Picklist |
| Segment | Picklist |
| Angle | Picklist |
| Version | Picklist |
| Signal | Picklist |
| Date first emailed | Date |
| Date first interested | Date |
| Kind of reply | Picklist: Wants a meeting, Wants information, Not now, Sent us to a colleague |
| Referred by | Lookup to Contact |
| Link to the thread | URL |
| Good fit | Picklist: Yes, No |

**On the campaign member:** date meeting booked and date meeting held. The status is there already.

**On the account:** date first emailed, segment, and what they were to you that day (picklist: New, Known, Open opportunity, Customer).

**On the opportunity:** outbound credit (picklist: Started, Touched, Neither, Needs a ruling), outbound source campaign (lookup to Campaign), source contact (lookup to Contact), kind of buyer, angle, version and signal.

**Why a source campaign of your own?** Salesforce already has **Primary Campaign Source**, and it usually fills with the contact's [most recent campaign](https://help.salesforce.com/s/articleView?id=faq_campaigns_how_can_i_track.htm&type=5). That can be the webinar they joined last week. Keep yours beside it, and leave marketing's field alone.

Kind of buyer, angle, version and signal belong to the first campaign. Leave them as they are when the same person answers a later one.

## 4. Lock the fields called "first"

Do both, because each covers what the other misses.

1. **Field-level security.** Open the field, choose **Set Field-Level Security**, and leave edit access only with the people or the connection that fills it in. Everyone else can read it.
2. **A validation rule** on Contact, which stops a value from being changed once it's there. Make a custom permission called `Edit_First_Touch` and put it in a permission set for the one admin who fixes mistakes. Then use this formula with your own field names:

```
AND(
  NOT(ISNEW()),
  ISCHANGED(First_Outbound_Campaign__c),
  NOT(ISBLANK(PRIORVALUE(First_Outbound_Campaign__c))),
  NOT($Permission.Edit_First_Touch)
)
```

Make the same rule for date first emailed, date first interested, kind of buyer, angle, version and signal. On a picklist, the third line becomes `NOT(ISBLANK(TEXT(PRIORVALUE(Version__c))))`. Test each one as somebody without that permission: fill the field, save, change it, and read the error.

## 5. Make the campaigns

The person doing this needs **Marketing User** ticked on their user record, and so does the user behind any connection.

1. **Campaigns > New.** Make the parent for the year, `OB | 2027`, and tick **Active**.
2. Make one campaign under it for this play, such as `OB | 2027 | Restaurant groups | Opening plan`. Set its **Parent Campaign**, tick **Active**, and fill in the owner and the start date. [Results add up to the parent](https://trailhead.salesforce.com/content/learn/modules/campaign_basics/campaigns_basics_unit_2).
3. On the campaign's **Related** tab, open **Campaign Member Statuses** and [add the four](https://trailhead.salesforce.com/content/learn/modules/campaign_basics/campaigns_basics_unit_3): Interested, Referred us, Meeting booked, Meeting held. Tick **Responded** on every one.
4. Choose **Change Default Status** and pick Interested.
5. Copy the campaign's ID from the address bar into `campaign-plan.md`. Connections should find it by that ID, because names get edited.

**Every new campaign starts over with Sent and Responded.** So the four statuses get added again for each play. Skip that and the campaign reports the wrong number of responses.

Once a month, write the number of people contacted into **Num Sent** and what the program cost into **Actual Cost**.

## 6. Choose how an interested person gets in

**By hand, fine for a first campaign.** The person who answers the reply finds or creates the contact the same day and adds them to the campaign with the status Interested, or Referred us when they passed you to a colleague.

- **The first time somebody answers,** fill in every outbound field on the contact, both campaigns included.
- **When the same person answers a later campaign,** add them to that one, and change only latest campaign and the link to the thread.

Do it before anybody opens an opportunity, or there's nothing to copy onto it.

**By a connection**

1. Give it a user of its own. Enterprise and above come with [five free integration licenses](https://help.salesforce.com/s/articleView?id=platform.integration_user.htm&type=5), with a profile that can use the API and can't log in to the screens.
2. Give that user a permission set with read, create and edit on accounts and contacts, read and edit on campaigns, read on opportunities, and access to your new fields and to notes. Leave out delete, and tick **Marketing User** on the user.
3. Make an **External Client App** in Setup. New Connected Apps [can't be created anymore](https://help.salesforce.com/s/articleView?id=005228017&type=1) without asking Salesforce, though old ones still work. If your tool can sign in with its own keys, turn on **Client Credentials Flow** and set **Run As** to the user you just made.
4. Enter its keys in the tool that needs them. Never paste them in a chat or save them in a file.
5. Try each thing it has to do as that user, once: find a contact, make one, add it to the campaign, write a note.
6. Follow [the CRM link guide](../automations/4-crm-link.md) for what it reads before it writes.

## 7. Agree how an opportunity gets opened

The rep opens it **from the contact**: the **Related** tab, then **Opportunities > New**. Then they look at **Contact Roles** on the new opportunity. If the person isn't there, add them. An opportunity opened from the account has nobody on it, so nothing ties it to the campaign until somebody adds the person.

## 8. Build the flow that copies the source

Workflow Rules and Process Builder are no longer supported, so build it in Flow.

1. **New > Record-Triggered Flow.** The object is **Opportunity Contact Role** and it runs when **a record is created**. Choose **Actions and Related Records**.
2. **Get Records:** the contact on that role. Then get the opportunity on that role.
3. **Decision:** carry on only when all three are true. The contact has a first outbound campaign, the opportunity was created after your launch date, and its outbound source campaign and outbound credit are both empty. Without the date, adding a contact to an old opportunity would rewrite where it came from.
4. **Update Records** on the opportunity: outbound source campaign, source contact, kind of buyer, angle, version and signal from the contact, and outbound credit set to **Needs a ruling**.
5. **Debug** it on one test opportunity, then **Activate.**

Starting from the contact role means it works whether the rep opened the opportunity from the contact or added the person later. When two people from outbound are on one opportunity, the first one added wins, so check the source contact when you rule on it. A person changes outbound credit to Started, Touched or Neither with the rules in guide 12.

## 9. Record the meeting

A meeting in Salesforce doesn't change the campaign by itself. When the booking is made, someone opens the person's record on that campaign, sets the status to **Meeting booked** and fills in the date. The day after, they set **Meeting held** and its date in the same place. Good fit goes on the contact.

## 10. Build four reports

| What you want to see | Report type | Filter and grouping |
|---|---|---|
| Interested people | Campaigns with Campaign Members | Parent campaign is this year's, grouped by campaign, then by member status |
| Which message worked | Contacts & Accounts | Date first interested isn't empty, grouped by angle, then by version |
| Opportunities, started and touched | Opportunities | Outbound credit is Started or Touched, grouped by credit, then by outbound source campaign, with count and amount. Never add the two together |
| Waiting for a ruling | Opportunities | Outbound credit is Needs a ruling. Clear it every week |

**Once a month, look for the opportunities nobody marked.** Compare every opportunity opened that month with everyone you emailed, first by person and then by company. People who never answered aren't in Salesforce, so this is the only way to find one that outbound touched.

**Campaign Influence is optional.** It shows every campaign that touched an opportunity, under **Setup > Campaign Influence Settings**. It only counts people who are on the campaign and have a contact role. Salesforce's [own examples](https://help.salesforce.com/s/articleView?id=000387019&type=1) show it crediting a campaign the person joined after the opportunity was opened, so never use it to say what outbound started.

## 11. Take out the people who must never get an email

Three exports go into `never-email.csv`:

1. **People who opted out.** Contacts and leads with **Email Opt Out** ticked.
2. **Customers.** Every customer account with its website, whether or not it has contacts.
3. **Open opportunities.** Every open one with its account, including those with no contact role.

Block the whole company for the last two. Do it again every two weeks and before every new campaign.

## Prove it

Write down what the four reports say now. Then run the fake person in [guide 12](12-crm-and-results.md) in the sandbox. Without one, pick a quiet hour and use a company name nobody could mistake. Check four things that go wrong in Salesforce:

1. The campaign's number of responses went up by one when the person was added.
2. Changing the first outbound campaign gives an error.
3. An opportunity opened from the contact has the contact role, the source campaign and the version.
4. An opportunity opened from the account, with the contact added afterward, gets the same three.

Delete the opportunities, the contact and the account you made for the test, and nothing else. Then look at the four reports once more.

## Done when

Every row in `crm-setup.md` is filled in, the fake person went all the way to a won opportunity, the four reports are back to what they said before, and the people who answer replies have each added one test contact themselves.
