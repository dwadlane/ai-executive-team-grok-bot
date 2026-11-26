# An AI Executive Team for a Company Founder

Built by Gaps2Gains. Five AI agents run the back office for the Founder of Lane Moving & Storage (Asian Tigers Philippines) and brief her every morning from live business data. [Book a Free Discovery Call](https://gaps2gains.com/diagnosis)

![The Command Center, figures blurred](images/1-command-center.jpg)
*The Command Center the Founder opens on her phone. Every figure and client name is blurred.*

## The Results

**5 agents**
Chief of Staff, Sales, Operations, Marketing, and Accounting and HR, each with one clear job.

**35 skills and 30 routines**
24 routines run on their own: briefs, checks and reports, with no one asking.

**3 live data sources**
GoHighLevel CRM, GreatDay HR and Juan Accounting, read only. Microsoft 365 and the moving software are next.

**About 15% of the weekly allowance**
The whole team runs with room to spare and no surprise bills.

## The Gap

The Founder ran a moving and storage company out of five systems: the CRM, HR, accounting, email and the moving software. Getting a straight answer meant asking three people and waiting a day. Leads sat unassigned, invoices aged past 60 days, and nobody saw it until it hurt.

## The Team We Designed

Built on Grok Bot. The Founder talks to one agent. That agent talks to the rest.

| Agent | Role | What it does every day |
|---|---|---|
| **Jessica** | Chief of Staff | Writes the 7:00 AM brief, ranks today's 3 decisions, keeps the Command Center fresh, and is the only agent that pings the Founder |
| **Harvey** | Sales | Watches GoHighLevel for unassigned and unanswered leads, stalled deals and stage moves, and sends a 6:00 PM end of day sales snapshot |
| **Mike** | Operations | Keeps the register of every promise made to customers and staff, chases owners, and checks the work was actually done |
| **Rachel** | Marketing | Interviews the Founder by voice, turns what she says into LinkedIn drafts in her own voice, and keeps one review queue |
| **Louis** | Accounting and HR | Reads receivables, payables and aging from Juan Accounting, plus leave, overtime and attendance from GreatDay |

```mermaid
flowchart LR
  F[Founder, phone or voice] <--> J["Jessica: Chief of Staff"]
  J <--> H["Harvey: Sales"]
  J <--> M["Mike: Operations"]
  J <--> R["Rachel: Marketing"]
  J <--> L["Louis: Accounting and HR"]
  H --> GHL[GoHighLevel CRM]
  L --> JU[Juan Accounting]
  L --> GD[GreatDay HR]
  J --> MS[Microsoft 365 mail and calendar]
  M --> RE[Reedge moving software]
  J --> CC[Command Center Pages]
```

## The Daily Rhythm

| When | Who | What the Founder gets |
|---|---|---|
| 7:00 AM | Jessica | One brief: what needs her, what can wait, and up to 3 recommended decisions |
| 1:00 PM weekdays | Jessica | An exception sweep. Silent unless something changed that needs her today |
| 4:00 PM weekdays | Jessica | Tomorrow's prep: meetings, open promises, anything to read first |
| 6:00 PM | Harvey | End of day sales snapshot |
| Tue and Thu | Rachel | One LinkedIn draft or useful industry item, ready to approve |
| Thursday | Louis and Mike | Staffing coverage, training deadlines and move bottlenecks |
| Friday | Louis | Weekly money review: receivables, payables, aging and anything unexplained |

## The Command Center

![The owner dashboard, figures blurred](images/2-owner-dashboard.jpg)
*The owner dashboard: revenue trend, moves by month, revenue by service, business health and critical signals. Figures and client names are blurred.*

One screen the Founder checks before anyone else is awake. Money, Sales, Operations and People each get a page. Every block shows where its number came from and when, and says "not available" instead of guessing.

## Guardrails

- **Read only.** The collectors read the CRM, HR and accounting systems. Nothing writes back.
- **Drafts, never sends.** Anything that sends, posts, pays or deletes waits for the Founder's tap.
- **No alert fatigue.** At most 3 pings a day, each with one number, its source and one recommended action.
- **Honest numbers.** Pesos and US dollars stay separate, reported cash is never shown as reconciled, and yesterday's number is never passed off as today's.
- **Cost capped.** An 80% weekly ceiling, paid extra credits off, and routine work kept out of group chats, which wake every agent.
- **One writer per file.** Each shared snapshot has exactly one agent that updates it, so the numbers never fight.

## What Is Next

Reedge, the moving software, is being connected so moves, schedules and crew load go live on the Operations page. After that come voice ("Brief me" from the phone) and email triggers: forward any email to an agent and get a summary back.

## Built With

Grok Bot (agents, skills, routines, Pages), Python collectors for GoHighLevel, GreatDay, Juan Accounting and Microsoft 365, Cloudflare Workers, and a design pass on every Page.

The collectors hold live client credentials, so the code stays private. This page shows the system and what it does.

Want an AI executive team for your business? [Book a Discovery Call](https://gaps2gains.com/diagnosis).
