# Weekly Product Metrics → Slack (Automated)

**Created by [Siddhivinayak Shende](https://github.com/Sidshende)**

A plug-and-play Claude Code skill that lets any Product Manager set up automated weekly Slack updates for their product vertical — powered by Snowflake. No coding required.

## What it does

You run a slash command, answer 3 questions (your vertical, Slack channel, schedule), and Claude automatically:
1. Discovers relevant Snowflake tables for your vertical
2. Validates the data against your existing dashboard
3. Builds the right queries
4. Formats a clean Slack message
5. Schedules it to post every week

## Setup (2 minutes)

### Prerequisites
- [Claude Code](https://claude.ai/code) installed
- Snowflake MCP server connected to your Claude Code ([setup guide](https://bitgoinc.atlassian.net/wiki/spaces/ENG/pages/4659707931/Snowflake+MCP+Setup+Guide+for+Claude+Code))
- Slack MCP server connected to your Claude Code

### Install

```bash
# Clone this repo
git clone https://github.com/Sidshende/pm-weekly-metrics.git

# Copy the skill into your Claude Code commands
cp -r pm-weekly-metrics/.claude/commands/* ~/.claude/commands/
```

### Run

Open Claude Code and type:

```
/setup-weekly-metrics
```

That's it. Claude will walk you through everything.

## Example output

Here's what the weekly Slack post looks like (from Prime Financing):

```
@here

Prime Financing Weekly Update (as of Mar 24)

📊 Loan Book
• Lend Book: $191.8M across 94 active loans to 45 borrowers
• Borrow Book: $793.4M across 110 active loans from 17 funding sources
• Total Book: $985.2M

📈 Interest Rates
• Avg Lending Rate: 9.81%
• Avg Borrowing Rate: 5.53%
• Net Spread: 4.28%

🆕 New Loans This Week
• New Lends: 1 — $20M USD to CM - Two Prime - Fold at 8.0%
• New Borrows: 3 — $9M total from Criptan Global in USDC at 5.75–6.0%

📅 Expiring Loans
• None

💰 Interest Settled This Week (on-platform)
• Interest Received from Borrowers: No settlements recorded this week
• Interest Paid to Funders: $1,755,760

Pulled via Snowflake MCP
```

## How it works under the hood

The skill instructs Claude to:
1. Search `ANALYTICS.LOOKER`, `MARTS.PROD`, `MARTS.LUMINA` schemas for tables matching your vertical
2. Cross-validate Snowflake data against your existing dashboard CSVs (catches filter mismatches, inverted flags, duplicate records)
3. Build queries using the validated filters
4. Create a `scheduled-task` that runs your queries and posts to Slack on your chosen schedule

## Verticals already tested

| Vertical | Status | PM |
|---|---|---|
| Prime Financing (Lending & Borrowing) | ✅ Live | Siddhivinayak Shende |

## Contributing

Set up your own vertical using the skill, then add your vertical to the table above via PR.
