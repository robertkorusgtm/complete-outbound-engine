# Setting up HubSpot before the first email

**What this decides:** whether anybody can say, six months from now, which campaign a won deal came from. The design, the fields and what each one means are in [guide 12](12-crm-and-results.md). This page is how you build them in HubSpot, in order.

**You need** a Super Admin, or somebody with permission to edit properties, workflows and records. Set aside half a day, a week before launch.

*Checked against HubSpot's own help pages in December 2026. Menus and plans change, so open the linked page before each step.*

## What your plan can do

| Plan | What you get |
|---|---|
| **Free** | [10 custom properties in total](https://legal.hubspot.com/hubspot-product-and-services-catalog/free-tools), which isn't enough. Keep first campaign, latest campaign, status, version and the date first interested, and put the rest in a table |
| **Starter** | Every field on this page. A person fills in the two dates and copies the source onto the deal by hand |
| **Professional** | The two workflows in steps 6 and 7 and the reports in step 10. HubSpot's own campaigns come with Marketing Hub Professional |
| **Enterprise** | All of that, plus a sandbox to test in and properties you can lock |

## 1. Write down what already runs

Open **Automation > Workflows** and list every workflow that's on and starts from a contact, a company or a deal. Ask what happens in other tools when a deal is won, such as an invoice or a message to the whole company. Save the list in `crm-setup.md`. Your test record is about to set off everything on it.

## 2. Make the properties

Go to **Settings > Data Management > Properties**, pick the object, open the **Groups** tab and make a group called `Outbound`. Then choose **Create property** for each row. HubSpot never lets you change an internal name later, so [set it as you create the property](https://knowledge.hubspot.com/properties/create-and-edit-properties).

**On the contact**

| Label | Internal name | Field type |
|---|---|---|
| First outbound campaign | `outbound_first_campaign` | Dropdown select |
| Latest outbound campaign | `outbound_latest_campaign` | Dropdown select |
| Outbound status | `outbound_status` | Dropdown select: Interested, Referred us, Meeting booked, Meeting held |
| Kind of buyer | `outbound_buyer` | Dropdown select |
| Segment | `outbound_segment` | Dropdown select |
| Angle | `outbound_angle` | Dropdown select |
| Version | `outbound_version` | Dropdown select |
| Signal | `outbound_signal` | Dropdown select |
| Date first emailed | `outbound_first_emailed` | Date picker |
| Date first interested | `outbound_first_interested` | Date picker |
| Kind of reply | `outbound_reply_kind` | Dropdown select: Wants a meeting, Wants information, Not now, Sent us to a colleague |
| Referred by | `outbound_referred_by` | Single-line text |
| Link to the thread | `outbound_thread` | Single-line text |
| Date meeting booked | `outbound_meeting_booked` | Date picker |
| Date meeting held | `outbound_meeting_held` | Date picker |
| Good fit | `outbound_good_fit` | Dropdown select: Yes, No |

**On the company:** date first emailed (date picker), segment (dropdown select), and what they were to you that day (dropdown select: New, Known, Open deal, Customer).

**On the deal:** outbound credit (dropdown select: Started, Touched, Neither, Needs a ruling), source campaign, kind of buyer, angle, version and signal (dropdown select, with the same options as the contact), and source contact (single-line text).

**Three habits that save the report later**

- Use a dropdown for anything you'll group by. Text lets three spellings of one campaign turn into three rows.
- Give each dropdown the same options on the contact and on the deal, because a workflow copies from one to the other.
- Kind of buyer, angle, version and signal belong to the first campaign. Leave them alone when the same person answers a later one.

## 3. Put them where the rep looks

Go to **Settings > Data Management > Objects**, choose Contacts, open **Record Customization** and then the default view, and [add a card](https://knowledge.hubspot.com/object-settings/customize-records) with status, first campaign, version, the link to the thread and good fit. Do the same for deals with outbound credit, source campaign and source contact. Four or five fields is plenty, since the rest is there for reports.

## 4. Make the campaign

**With Marketing Hub Professional or Enterprise,** the older campaigns tool [goes away on February 1, 2027](https://knowledge.hubspot.com/campaigns/understand-campaigns), so make the campaign in [Marketing Studio](https://knowledge.hubspot.com/campaigns/create-campaigns-using-marketing-studio) instead: **Marketing > Marketing Studio > Create**. In December 2026 it was still a beta that a Super Admin has to turn on. We couldn't confirm that it has parent campaigns, so let the name do the sorting: `OB | 2027 | Restaurant groups | Opening plan`.

**On every plan,** add that same name as an option in first campaign, latest campaign and the deal's source campaign. Those properties carry the reporting. The number of people contacted and the cost go on your results page once a month.

HubSpot doesn't count emails sent from another tool. Its own attribution won't show this campaign unless you attach the people and the deals to it, by hand or with the **Add to campaign** step in a workflow.

## 5. Choose how an interested person gets in

**By hand, fine for a first campaign.** The person who answers the reply creates or opens the contact the same day.

- **The first time somebody answers,** fill in latest campaign, status, kind of buyer, angle, version, signal, date first emailed and the link to the thread. On Professional and up, leave first campaign and date first interested empty, because the first workflow fills those in. On Starter, fill in both by hand.
- **When the same person answers a later campaign,** change only latest campaign, status and the link.

Somebody who passed you to a colleague gets the status Referred us. Check that the company on the record is the right one. Leave **Set this contact as a marketing contact** unticked, so the person doesn't add to the bill.

**By a connection.** HubSpot stopped new private apps [in the fall of 2026](https://developers.hubspot.com/changelog/legacy-private-app-creation-sunset), so use a service key.

1. Go to **Development > Keys > Service keys** and [create one](https://developers.hubspot.com/docs/apps/developer-platform/build-apps/authentication/account-service-keys) named after the job, such as `Outbound replies`.
2. Give it read and write on contacts, companies and deals, and nothing else. Then have it write one note on a test contact, because a missing permission shows up there first.
3. Enter the key in the tool that needs it. Never paste it in a chat or save it in a file.
4. Before you turn anything on, go to **Settings > Integrations > Marketing Contacts** and see that the switch for this connection is off, if it's listed there. Contacts made through a connection should [come in as non-marketing](https://knowledge.hubspot.com/records/default-marketing-statuses-for-created-contacts), and a wrong one can stay on the bill until your next renewal date. Make one test contact and check it.
5. Follow [the CRM link guide](../automations/4-crm-link.md) for what it reads before it writes. A service key can read and write, and it can't tell another tool that something changed. Use a workflow for that, or a check that runs on a schedule.

## 6. Workflow 1: stamp the first yes

This one fills in the first campaign and the date, once, and never touches them again. It needs a Professional plan.

**HubSpot has two places to build workflows.** The one under **Automation > Workflows** is now called [legacy workflows](https://knowledge.hubspot.com/workflows/create-workflows), and there's a [newer builder in Agent Hub](https://knowledge.hubspot.com/workflows/create-workflows-in-agent-hub). Both work, and we found no end date for the older one. The button names here come from the older one, because it has been in every paid account longer.

1. **Automation > Workflows > Create workflow > From scratch,** based on contacts.
2. Start it when a contact meets all three filters: **Outbound status is known**, **Latest outbound campaign is known** and **Date first interested is unknown**. Without the second one, a record saved half filled in gets a date and no campaign.
3. Add a branch: is **First outbound campaign** unknown?
4. When it is, add **Edit record** for first outbound campaign, click **Choose data token**, and pick latest outbound campaign.
5. On both sides, add **Edit record** for date first interested and choose **Use the date the action completes**.
6. Leave re-enrollment off.
7. At **Review and publish,** choose the option that starts with **No, only enroll**, so it runs for new people and leaves everybody already in HubSpot alone.

## 7. Workflow 2: put the source on a new deal

1. Create a workflow based on deals. Start it on the event **Object created**.
2. Add a delay of five minutes. The contact has to be attached to the deal before anything can be copied from it.
3. Add a branch with two checks: the associated contact has a **First outbound campaign**, and the deal's **Source campaign** is still empty. If either is untrue, stop there.
4. When it does, add **Edit record** on the deal and [copy from the associated contact](https://knowledge.hubspot.com/workflows/edit-records-using-workflows): source campaign, kind of buyer, angle, version, signal, and the contact's email into source contact.
5. Set outbound credit to **Needs a ruling**. A person changes it to Started, Touched or Neither with the rules in guide 12.
6. Turn it on for new deals only.

**Watch for two contacts on one deal.** HubSpot may copy from the one that was updated last. Open every new deal once a week, compare its source contact with the thread, and fix it by hand when it's the wrong person. Look for new deals with no contact on them in the same sitting, because the workflow skips those.

## 8. Agree how a deal gets opened

The rep opens it **from the contact**: the deals card on the right, then **Add**, then **Create new**. That ties the person to the deal, which is what workflow 2 depends on. Check that the company is on the deal too. Leave the outbound properties off [the form for creating a deal](https://knowledge.hubspot.com/object-settings/set-up-fields-seen-when-manually-creating-records), so nobody fills them in before the workflow does. On Starter there's no workflow, so the rep copies them from the contact right after creating the deal.

## 9. Record the meeting

When the booking is made, someone sets the status to **Meeting booked** and fills in the date. The day after the meeting they set **Meeting held**, the date and good fit. HubSpot logs a meeting by itself when it's booked through a HubSpot scheduling page. A different booking tool has to be connected, or written in by hand.

HubSpot keeps one status for each contact, so the status and both meeting dates always belong to the latest campaign. When somebody books from a second one, the new dates replace the old, and the property's history still shows what was there.

## 10. Build four views or reports

Custom reports need [a Professional plan](https://knowledge.hubspot.com/reports/create-custom-single-object-reports). On Starter, save a filtered view for each of these and export it once a month.

| What you want to see | Built on | Filter and grouping |
|---|---|---|
| Interested people | Contacts | Date first interested is known, grouped by first campaign, then by version |
| Meetings held | Contacts | Date meeting held is known, grouped by latest campaign |
| Deals, started and touched | Deals | Outbound credit is Started or Touched, grouped by credit, then by source campaign, with count and amount. Never add the two together |
| Deals waiting for a ruling | Deals | Outbound credit is Needs a ruling. Clear it every week |

**Once a month, look for the deals nobody marked.** Compare every deal opened that month with everyone you emailed, first by person and then by company. People who never answered aren't in HubSpot, so this is the only way to find a deal that outbound touched.

## 11. Take out the people who must never get an email

Three exports go into `never-email.csv`:

1. **People who opted out.** Go to **CRM > Segments** and make a segment of contacts where **Unsubscribed from all email** is true, then [export it](https://knowledge.hubspot.com/segments/export-your-lists).
2. **Customers.** Export companies whose lifecycle stage is Customer, with their website.
3. **Open deals.** Export every open deal with its company, including deals with no contact on them.

Block the whole company for the last two. Do it again every two weeks and before every new campaign.

## 12. Lock it, if you're on Enterprise

[Manage access](https://knowledge.hubspot.com/properties/restrict-view-edit-access-for-properties) on a property lets you choose who can change it. Set the ones called "first" to view only for everybody except the people who add new contacts. HubSpot says the lock doesn't stop a connection from writing, or a person who is creating a new record, so your connection still has to check for a value before it writes. On other plans, put "Don't edit" in the property's description.

## Prove it

Write down what the four reports say now. Then run the fake person in [guide 12](12-crm-and-results.md), in a sandbox when you have one, and check three things that go wrong in HubSpot:

1. Set the status twice. The date first interested stays on the first day.
2. Open a deal from the test contact and wait ten minutes. Source campaign and version are filled in, and outbound credit says Needs a ruling.
3. Open the test contact's marketing status. It says non-marketing.

Delete the deal, the contact and the company you made for the test, and nothing else. Then look at the four reports once more.

## Done when

Every row in `crm-setup.md` is filled in, the fake person went all the way to a won deal, the four reports are back to what they said before, and the people who answer replies have each added one test contact themselves.
