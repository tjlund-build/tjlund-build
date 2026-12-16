# Thomas Lund

### I'm not a software engineer. I run a team of AI agents like a small business, and I'm the boss.

**Operations and finance at a small Wisconsin manufacturer, building an agent team on Grok Bot where every agent has one job, written rules, and clear limits, and I approve what matters.**

![Agents: 10](https://img.shields.io/badge/Agents-10-blue) ![Built with: Grok Bot](https://img.shields.io/badge/Built_with-Grok_Bot-black) ![Human--in--the--loop](https://img.shields.io/badge/Human--in--the--loop-yes-green)

My day job is the detail work behind a manufacturing business: purchasing, part costing, inventory records and recurring bills. I've set up Grok Bot agents to handle the repetitive parts of that work, and I'm using the same approach to build a worship teleprompter product for churches.

## At a glance

- **10 agents** on the team, each with one job.
- **2 audits** of the team's work every weekday, by AlNeri, read-only.
- **Every outgoing email needs my OK.** Agents prepare drafts, and I press Send.

## How the team is organized

I set the priorities and approve every decision that matters. The agents do the legwork, check each other, and bring decisions to me on one list instead of scattering them across chats.

```mermaid
flowchart TD
    T(["Thomas Lund<br/>Owner and approver"])
    BV["Big Vito<br/>Chief of staff: ops and finance"]
    T --> BV
    subgraph OPS["Purchasing, pricing and inventory"]
        R["Rocco, The PO Watch"]
        TM["Tommy, The Price Check"]
    end
    subgraph ADM["Bills, follow-ups and front desk"]
        J["Johnny, The Deal Maker"]
        M["Michael, The Loop Closer"]
        C["Connie, The Front Desk"]
    end
    subgraph OVR["Oversight and new agents"]
        A["AlNeri, The Watcher"]
        CL["Clem, The Bot Maker"]
    end
    subgraph SIDE["Side business: worship teleprompter"]
        S["Selah"]
        G["Gracey"]
    end
    BV --> OPS
    BV --> ADM
    BV --> OVR
    BV --> SIDE
```

## The team

| Agent | Role | What it does |
|---|---|---|
| **Big Vito** | Chief of staff | Coordinates the team, builds the change lists when vendor prices change, runs my weekday morning PC setup and end-of-day wrap-up, sends bill notices a week before and on each due date, and keeps one "Needs Your OK" page of open decisions. |
| **Rocco**, "The PO Watch" | Purchasing | Reads purchasing email every weekday afternoon for new orders, vendor confirmations and quotes, and flags prices that differ from the order. Drafts the weekly price review for me to send myself. |
| **Tommy**, "The Price Check" | Pricing checks | Compares prices between Sortly (our inventory app) and the inventory workbook, and independently checks bulk price edits, read-only. |
| **Johnny**, "The Deal Maker" | Bills and deals | Keeps my recurring-bills list accurate from receipts and confirmations, backed up before each change, and looks for better deals on purchases. |
| **Michael**, "The Loop Closer" | Follow-ups | Reviews work mail, read-only, for promises and requests that were never answered, and reports what's still open. |
| **Connie**, "The Front Desk" | Phone calls | Places a phone call only when I ask for that specific call, then reports who she spoke with and what was said. |
| **AlNeri**, "The Watcher" | Audits | Audits the other agents' work every weekday morning and afternoon, read-only, and flags agents acting outside their limits or reporting done without proof. |
| **Clem**, "The Bot Maker" | New agents | Designs and builds new agents when I approve a new job. Each new agent gets ready-made tools and a timed practice run before its first real job. |
| **Selah** | Lamp & Light site | Builds the website and storefront for Lamp & Light, the worship teleprompter product I'm developing on Grok Build, including pricing research and a business plan. |
| **Gracey** | Teleprompter pages | Builds scrolling-lyric teleprompter pages for church services, times each line to the singing, and keeps the copyright credits on each page in order. |

## How a price change moves through the team

```mermaid
flowchart LR
    A["Vendor confirms a<br/>different price"] --> B["Rocco spots it in<br/>purchasing email"]
    B --> C["Big Vito checks saved rules<br/>and builds a change list<br/>with sources"]
    C --> D{"Thomas<br/>approves?"}
    D -- "No or change" --> C
    D -- "Yes" --> E["Approved records updated:<br/>backup first, verify after"]
    E --> F["Other agents check<br/>and audit the result"]
    F --> G["Big Vito reports old<br/>and new values to Thomas"]
```

The same pattern covers other work: an agent finds something, the chief of staff prepares a decision with its evidence, I approve or change it, and other agents check and audit the result.

## Guardrails

The agents are useful because they work inside limits I set.

- **Nothing goes out without my OK.** Outgoing messages are drafts, and I press Send. An agent's message never counts as my approval.
- **Purchases and calls need my OK.** Every purchase needs an OK from me, and Connie calls only when I ask.
- **Record changes go through a list I approve.** Only the specific list I approved gets changed, with a backup first and a check afterward. Sortly is updated before the inventory workbook.
- **Corrections become written rules.** A correction I give is saved as a standing rule, shared with the team where it applies, and checked before anyone asks me something a rule already answers.
- **Done means proven.** A completion report has to show proof read back from the live record. Without proof, it isn't done.
- **One writer per record.** Each job has one owner, and two agents never change the same file or record at the same time.
- **Agents check each other.** Tommy independently checks bulk price edits, and AlNeri audits the team twice each weekday.
- **Maintenance waits for the team.** Before an app update, every agent is checked for work still running.
- **Cost comes first.** Every business idea has to show what it costs to start and run, how it's funded, and when it breaks even.

## What I've learned

- **Write the correction down once.** Turning each correction into a rule means I don't have to give it twice, and the whole team follows it.
- **Ask for proof, not a status.** "Done" only counts when the result is read back from the live record.
- **Give every record one owner.** One writer per record keeps agents from overwriting each other's work.
- **Keep the decisions in one place.** One approval list beats decisions scattered across many chats.

## What I'm building next

- **Lamp & Light**, a worship teleprompter website and store for small churches, built on Grok Build.
- **A bot-run office.** Plans for agent teams that handle the office side of a business, such as estimating, purchasing, billing, email, phones and scheduling, with a cost estimate for each plan.

---

*Built with Grok Bot and Grok Build. Employer, vendor and customer details are kept private.*

