# Build plan: the reply alert, smallest version

*(Made-up example. It's `automations/1-reply-card.md` fitted to the tools in [my-tools.md](../my-tools.md).)*

**What it does:** when somebody answers, Dana gets a message with who it is, what they said and a link to the thread. If she hasn't put an emoji on it in 15 minutes, Priya gets one too.

## What their tools can do

| Part | What we found in the help pages | So we |
|---|---|---|
| Hearing about a reply | The sending tool can tell another tool the moment a reply arrives | Use that, sent to their automation tool |
| Posting the message | The automation tool has a ready-made step for their team chat | Use it, in a private channel called replies |
| Buttons | Would need a small app of their own | Leave them out. An emoji claims it |
| Saving a draft in the thread | Not possible in this inbox | Put the draft in the message, and Dana copies it |
| Out of office | The tool labels them by itself, but can't pause one person | Omar handles them each morning |

## The steps

1. The sending tool reports a reply.
2. Stop here when it's warmup mail or one of our own addresses.
3. An AI step picks one of the nine labels and answers one more question: is it angry, legal or about data?
4. When that answer is yes, stop all contact, message Priya in private and go no further.
5. When it's a no, the sending tool unsubscribes and blocks them. Add them to the never-email list, with no alert.
6. When it's interested or a wrong person, post the message and tag Dana.
7. Run the drafting prompt with the answer sheet, and add the draft under the message.
8. Wait 15 minutes of work time. With no emoji, tag Priya.
9. Add a row to the interested people table.

## When something fails

| What fails | What happens |
|---|---|
| The AI step gives no answer | The message still posts, marked "Unsorted, please read" |
| The chat tool is down | An email to Dana and Omar |
| The whole flow stops | Every hour, a second flow compares the inbox with the table and posts anything missing |

## Proof, March 11

| Test | Result |
|---|---|
| "Sure, send it over" from a test inbox | On Dana's locked phone in 40 seconds, and the link opened the thread |
| "no thanks" | Blocked in the sending tool, on the never-email list, no alert |
| "I'll pass this to our lawyer" | Priya in private, contact stopped, no draft |
| Left alone for 15 minutes | Priya was tagged |
| The AI step switched off | Posted as "Unsorted, please read" |
| The same reply sent twice | One message |

**How to switch it off:** turn off the flow called "Reply alert". Replies still arrive in the inbox, so somebody checks it at 9, 12 and 4 until it's back.

**Next, if the campaign works:** a button to claim it, and the CRM record.
