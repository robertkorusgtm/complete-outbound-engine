# Fit it to your tools

**Nothing in this folder needs a particular tool.** It needs eight jobs done. This page says what each job takes, how to find out whether a tool you already pay for can do it, and how to prove that it really does.

## How to fit any step to a tool

1. **Say what the job needs,** from the tables below.
2. **Look it up in the tool's current help pages,** and not from memory. Menus, limits and plans change every few months. Search for "{tool} {job}" and "{tool} API {job}".
3. **Pick the lightest way that works:**
   - *Built in:* the tool already does it, and somebody turns it on.
   - *Connected:* your AI assistant, or a tool that joins other tools, does it through the tool's own connection.
   - *By hand:* a person does it on a schedule. That's a real answer at small numbers.
4. **Say what it can't do** before you rely on it.
5. **Try it on one record you made up.** Then on ten. Then on the rest.
6. **Read it back.** Open the record in the tool and look. A message that says it worked isn't proof.

**Before you connect anything,** find out what the connection can see and change. Give it the least it needs. Keys go into the tool's own settings or a password manager, and never into a chat, a document or this folder.

## The eight jobs

### 1. Domains and mailboxes

**What it has to do:** sell or connect domains and real mailboxes with a first and last name, set the DNS records, and let you add a photo and a signature.

**Kinds of tool:** a reseller that sells mailboxes ready for sending, or a domain registrar and a Google Workspace account you set up yourself.

**Ask before you choose:** Can I buy one first? Who owns the domains if I leave? What happens to the mailboxes when I cancel? How do they replace one that goes bad?

**Proof:** look up one domain in a separate DNS checker. SPF, DKIM, DMARC and MX all pass. Then send one email from the mailbox to yourself and reply to it.

### 2. Sending and warmup

**What it has to do:** send from many mailboxes, keep a gap between emails, stop the sequence when somebody answers, cap how much each mailbox sends, warm mailboxes up, honor an opt-out and hold a block list.

**Kinds of tool:** a tool made for cold email. A newsletter tool or a CRM's own marketing email isn't one, and most of them ban cold email in their terms.

**Ask before you choose:** Does it stop on a reply from a different address? Does it tell other tools when a reply arrives? Can I export everything? What's counted as a contact on my plan?

**Proof:** put yourself in a two-email test campaign. Email 1 arrives, you reply, and email 2 never comes. Then add yourself to the block list and check that you can't be loaded again.

### 3. Companies and people

**What it has to do:** find companies by filters you choose, find people at them by title, and give you the LinkedIn page for both.

**Kinds of tool:** one big database, a table that pulls from several, or a list made for one market.

**Ask before you choose:** How old is the data? Do I pay to see a record or to keep it? Can I exclude companies I already have? Can I get the results out?

**Proof:** search for a company you know well, with three people whose titles you know. Count how many it gets right. Once stage 3 has given you real filters, pull 25 companies with them and check each against its website.

### 4. Finding and checking emails

**What it has to do:** turn a name and a company into a work address, then have a different service say whether it will deliver.

**Kinds of tool:** a single finder, a table that tries several in turn, and a separate checker.

**Ask before you choose:** Do I pay when it finds nothing? Does it say when it's guessing? What does it call an address it isn't sure of?

**Proof:** run ten people whose addresses you already know, including one that no longer works. The checker should catch that one.

### 5. The reply inbox

**What it has to do:** show replies from every mailbox in one place, answer from the address that wrote, and open the exact thread from one link.

**Kinds of tool:** the inbox inside your sending tool, a separate inbox made for cold email, or a shared team inbox.

**Proof:** reply to a test email from your own address. Find it in the inbox, copy its link, open the link on a phone, and answer. The answer arrives in the same thread, from the same address.

### 6. Alerts and automation

**What it has to do:** hear that a reply arrived, put it where your team works, tag one person, and remind them when nobody answers.

**Kinds of tool:** the sending tool's own notifications, a tool that joins other tools such as n8n, Make or Zapier, or your AI assistant on a schedule.

**Ask before you choose:** Does my sending tool send a message out when a reply arrives, or does something have to go and look? Does it run while my computer is off? What does it do when it fails?

**Proof:** send a test yes while the owner's phone is locked. The alert shows on the phone, and its link opens the thread. Then turn the connection off on purpose and check that somebody hears about it.

### 7. The CRM

**What it has to do:** hold a campaign, the fields in guide 12, and a deal that remembers which contact it came from.

**Kinds of tool:** whichever one your sales team already opens every day. The setup is written out for [HubSpot](crm-setup-hubspot.md) and for [Salesforce](crm-setup-salesforce.md).

**Ask before you choose a connection:** Does it create a record for everybody I email? Does it overwrite the first campaign? Does it open deals by itself?

**Proof:** the fake person in guide 12, from a reply to a won deal, then deleted.

### 8. Placement tests

**What it has to do:** give you a set of test addresses at Google and Microsoft, take one email from each of your mailboxes, and show where it landed for each of the two.

**Kinds of tool:** a separate deliverability tool, or the test inside your sending tool. A second opinion is better than a tool grading its own work.

**Proof:** run it on two mailboxes. You get one result for Google and one for Microsoft, and not a single blended score.

## The map

Fill in `my-tools.md` from the template, one row for each job: the tool, who has access, how it's connected, what it can't do, and the date you proved it. Every other stage reads from it.

## When two tools can do the same job

Pick the one your team already opens. A tool nobody looks at is worth less than a plain one they check all day. Add a tool only when you can name the job it does and what it replaces.
