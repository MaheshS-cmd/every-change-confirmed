# Every Change Confirmed

**Closed-loop event change alerts for hotels.** When a group changes its numbers, menu, room or timings, every department it affects hears about it within seconds, each department head confirms with one tap, and the duty manager is alerted if anyone doesn't. Built with n8n, Google Sheets and a Telegram bot.

> [!NOTE]
> **Read this first: what this is, and its limits**
>
> - **A portfolio build, tested on a fictional resort** (Halcyon Cay, Nassau). No hotel has used it, so there are no time-saved or error figures here.
> - **It tracks the change, not the paperwork.** The banquet event order (BEO) stays in the hotel's sales and catering system. This sends the change and records who confirmed it.
> - **Telegram and Google Sheets are stand-ins** for the tools a hotel would approve, such as Microsoft Teams and its own systems. The logic stays the same.

![Demo: a timing change logged on the form, sent to three departments and confirmed](images/demo.gif)

*35-second cut, sped up. [Full demo video (96 s)](images/demo.mp4).*

## Why this problem

In most hotels, a change to a group or event reaches the operation by email, a reprinted BEO, a group chat or a word in the corridor. Most days that works. On the busiest days, with the hotel full and every function room booked, that's exactly when a change goes unnoticed. The design draws on my front office and duty manager experience, where making sure every group memo and BEO was delivered was part of the job.

### Where changes leak today

| How the change travels | Where it can leak |
|---|---|
| Email with the revised BEO or group memo | Read only when someone is back at a desk; forwarded beyond the people who need it |
| Reprinted BEO in pigeonholes or on the board | Old and new copies circulate together; no sign anyone read the new one |
| BEO meeting or daily change log | Anything after the meeting waits for the next one, or for someone to check the log |
| WhatsApp or team group chat | Buried under other messages; no record of who saw it |
| Word of mouth or radio | Depends on one person passing it on; nothing written down |

Two things make it worse. Clients send changes when it suits them, often in the evening or at the weekend when sales and events are off, while operations runs around the clock. And the busiest days, when every department head is on the floor, are when a missed change costs most.

None of these methods confirms that the right person got the change, or raises the alarm when they didn't. That's the loop this project closes.

## How it works

1. **Log it once.** Whoever takes the change, a catering manager off-site or the duty manager at night, fills in a short form.
2. **Send it only where it's needed.** A routing table decides who needs to know. A guest-count change goes to Kitchen, Banquets, Stewarding and Finance; an AV change only to AV and Engineering. Each department head gets one line about the change on their phone, with a Confirm button.
3. **Confirm or escalate.** If a department hasn't confirmed within 15 minutes, the duty manager is told to call them.
4. **Keep the record.** The BEO's revision number goes up (rev 3 to rev 4), and every change, confirmation and missed confirmation is logged.

<table>
  <tr>
    <td width="34%"><img src="images/change-form.png" alt="The change form, with its nine change types"></td>
    <td width="33%"><img src="images/telegram-alerts-1.png" alt="Department messages with Confirm buttons, and a duty manager alert"></td>
    <td width="33%"><img src="images/telegram-alerts-2.png" alt="Duty manager alert after no reply, and confirmed messages"></td>
  </tr>
  <tr>
    <td>The form: nine change types</td>
    <td>Messages with Confirm, and a duty manager alert</td>
    <td>A "no reply" alert, then confirmations</td>
  </tr>
</table>

![Process flow](images/process-flow.png)

## At a glance

| Item | Detail |
|---|---|
| Built with | n8n Cloud, Google Sheets, Telegram bot |
| Workflows | 3: log the change, confirm or escalate, error alert |
| Steps | 22 standard n8n nodes, no custom code |
| Change types | 9, each routed to between 2 and 7 departments |
| Test data | A fictional resort: 20 BEOs over one week, 9 department contacts |
| Who owns it | Events and sales log the changes; each department head confirms; the duty manager covers anything unconfirmed |
| Testing | 7 scenarios, all passed |

## How it's built

- **WF1 · Log the change** checks the BEO number, raises the revision, logs the change, finds the departments and their heads, and starts WF2 once for each. If the BEO number doesn't exist, the form says so and nothing is written.
- **WF2 · Confirm or escalate** sends the message and waits up to 15 minutes, then records "Confirmed", or alerts the duty manager and records "No reply".
- **WF3 · Error alert** messages me if WF1 or WF2 fails, naming the workflow, the step and the error.

![WF1 in n8n](images/wf1-canvas.png)

![WF2 in n8n](images/wf2-canvas.png)

## Testing

| Scenario | What happened | Result |
|---|---|---|
| Guest count 140 → 152, BEO 5119; nobody confirms | Kitchen, Banquets, Stewarding and Finance messaged. After 15 minutes the duty manager got four alerts, and all four "No reply" records were logged | Passed |
| Weather call, Flamingo Lawn → Junkanoo C, BEO 5101; nobody confirms | Six departments messaged, front office included. Six duty manager alerts and six "No reply" records | Passed |
| Session start 08:30 → 09:00, BEO 5104; everyone confirms | Banquets, Kitchen and AV messaged; all three confirmed and were logged | Passed |
| Allergen update, BEO 5115 | Only Kitchen and Banquets messaged, as the routing table says. Kitchen confirmed; Banquets didn't, so the duty manager was alerted | Passed |
| Cocktail hour 17:15 → 17:45, BEO 5118 (the demo) | Banquets, Kitchen and AV messaged; Kitchen and AV confirmed; Banquets didn't, so the duty manager was alerted | Passed |
| A BEO number that doesn't exist (5199) | The form said it wasn't found; nothing was written and no messages went out | Passed |
| Error alert | WF3 sent its alert for n8n's sample error, naming the workflow, the step and the error | Passed |

![Ack_Tasks tab during testing](images/ack-tasks.png)

## What testing taught me

- **Lookups match text exactly.** The form offered "Guest Count" and the routing table said "Guest count", so no department was found, and n8n still marked the run a success. The form's options now come straight from the routing table, and I check each step's item count when I test.
- **A number isn't text.** Chat IDs came out of the sheet as numbers while WF2 expected text, so the hand-off failed until I converted them.
- **The test link runs the draft.** n8n's test form runs the latest edits; the live form runs the last published version. The files in this repo are the tested draft.

## What a hotel would change

- **The channel:** the messaging app IT approves, such as Teams.
- **The event list:** read from the sales and catering system (such as OPERA Cloud Sales and Event Management or Delphi) where the vendor offers an API.
- **The contacts:** taken from the duty rota by shift, not one fixed person per department.
- **The records:** kept in a system the hotel already audits, for as long as its data policy allows.

## How a hotel would measure it

A four-week trial on the busiest event weeks, using records the hotel already keeps:

1. Changes confirmed by every department within 15 minutes, from the change log.
2. Escalations to the duty manager per week, which should fall as departments get used to confirming.
3. Functions with a missed-change problem raised at the BEO meeting or the post-event review.
4. Client complaints or credits given on functions.

## Run it yourself

1. Import the three files in `workflows/` into n8n (workflow menu → Import from file).
2. Upload `sample-data/halcyon-cay-mock-data.xlsx` to Google Sheets and connect Google Sheets and a Telegram bot in n8n. Put your Telegram chat ID in the Department_Contacts tab and in WF3.
3. In each step showing a warning, pick your sheet and credentials. In WF1's Start WF2 step, pick WF2.
4. Publish WF3 and set it as the error workflow on WF1 and WF2, then publish WF2 and WF1.

The files contain no credentials, sheet IDs or chat IDs.

---

**Hospitality automation portfolio:** three projects built on the same fictional resort, Halcyon Cay.

1. [Every Change Confirmed](https://github.com/MaheshS-cmd/every-change-confirmed): closed-loop event change alerts, built with n8n *(this project)*
2. [Ask Once](https://github.com/MaheshS-cmd/ask-once): in-room guest requests, built with Power Automate
3. [Know Before You Quote](https://github.com/MaheshS-cmd/know-before-you-quote): tonight's rates and the comp set for the front office and duty manager, built with Power Automate
