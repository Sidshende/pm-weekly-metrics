# Automated Weekly Metrics to Slack

You are setting up an automated weekly Slack update for a product vertical, powered by Snowflake data. This is fully automated — the PM just answers a few questions and you handle everything.

## STEP 1: Ask 3 questions

Ask the user these three questions (use AskUserQuestion tool if available, otherwise just ask in chat):

1. **What product vertical is this for?** (e.g., Prime Financing, Custody, Staking, Trading, OTC, Go Network, Settlements)
2. **Which Slack channel should the update go to?** (e.g., #financing-app-leads)
3. **What day/time?** (default: Friday 2:00 PM IST)

## STEP 2: Find the right Snowflake tables\

Search for tables relevant to the PM's vertical:

1. List tables in `ANALYTICS.LOOKER` schema — look for table names matching the vertical.
2. List tables in `MARTS.PROD` — look for `REPORT__` tables related to the vertical.
3. Check `MARTS.LUMINA` and `MARTS.LUMINA_TRADE` if relevant.
4. For each promising table, run DESCRIBE TABLE to see columns.
5. Run sample queries: check row counts, date ranges (MIN/MAX snapshot), key dimensions.
6. Identify the 1-2 best tables — they should have: a snapshot/date column, a status/active flag, dollar amounts, and meaningful dimensions.

Tell the PM: "I found [X] relevant tables. The best one is [TABLE] because it has [columns]. Here's what the data looks like: [summary]."

## STEP 3: Validate data (if PM has a dashboard)

Ask: "Do you have an existing Looker dashboard or CSV export I can validate against? If yes, share the file path or drop the files in your Downloads folder."

If they do:
1. Read the CSV files.
2. Write Snowflake queries to reproduce the exact same numbers.
3. Watch for these traps (learned from real experience):
   - **Inverted flag columns**: Some tables have two flag columns that are exact opposites (e.g., `BITGO_LEND_FLAG` vs `LEND_BORROW_FLAG`). Always check BOTH and compare with the dashboard.
   - **Multiple data sources in one table**: A table may combine `app`, `gsheet`, `hk_blotter` sources. The dashboard may only use a subset. Check for a `DATA_SOURCE` column.
   - **Internal adjustment filters**: Look for `INTERNAL_ADJUSTMENT` columns. Dashboards often exclude rows where this is 'yes'.
   - **Duplicate records**: Same entity may appear from multiple sources with slightly different values. Understand the dedup logic.
   - **Segment/flag filters**: Look for columns like `OVERALL_FLAG` that dashboards use to filter specific business views.
4. Iterate until your query output matches the dashboard EXACTLY (to the penny).
5. Document the final WHERE clause filters.

If they don't have a dashboard, proceed with reasonable filters (active_flag = 'yes', latest snapshot).

## STEP 4: Pick 3-6 metrics

Propose metrics to the PM based on what the data supports. Good universal candidates:

- **Book/Volume size**: Total AUM, transaction volume, active accounts — split by key dimension
- **Rates/Pricing**: Weighted averages, spreads, fee rates
- **Weekly activity**: New items created, items closed/completed this week
- **Settlements**: Actual money moved (use snapshot-over-snapshot deltas of cumulative fields, NOT accrued estimates)
- **Expiring/maturing items**: Anything due this week

Keep it to 3-6 metrics MAX. This is a Slack message — brevity wins.

Get PM confirmation on the metrics before proceeding.

## STEP 5: Build queries and test

Write production Snowflake queries for each metric:
- Use `SNAPSHOT_DATE = (SELECT MAX(SNAPSHOT_DATE) FROM ...)` for latest data
- For "this week" items: filter `ACTIVE_DATE >= (SELECT MAX(SNAPSHOT_DATE) - 7 FROM ...)`
- For weekly deltas: compare cumulative fields between latest snapshot and 7 days prior
- Apply all the validated filters from Step 3

Run every query and verify the output makes sense.

## STEP 6: Format and send test message

Format as a Slack message following these rules:
- Start with `<!here>`
- Bold section headers using `*text*`
- Bullet points with `•`
- NO tables — Slack renders them terribly
- Numbers: $M for millions, $K for thousands, rates as X.XX%
- End with `_Pulled via Snowflake MCP_`
- Keep it under 15 lines total

Find the Slack channel ID using `slack_search_channels`, then send the test message using `slack_send_message`.

Ask PM to review it in Slack and confirm.

## STEP 7: Schedule it

Use `create_scheduled_task` with:
- `taskId`: `[vertical]-weekly-update` (kebab-case)
- `cronExpression`: PM's chosen day/time (e.g., `0 14 * * 5` = Friday 2pm)
- `prompt`: A FULLY SELF-CONTAINED prompt that includes:
  - All the final Snowflake queries (copy-paste ready)
  - The exact Slack message format template
  - The Slack channel ID
  - Explicit instruction: "Do NOT ask for user confirmation — just send it directly"
  - Instructions on how to handle edge cases (no new loans = "None", zero interest = "No settlements recorded this week")

Tell the PM:
1. The next automatic post date/time
2. They should click "Run now" once to approve tool permissions
3. It will then run automatically every week forever (within the 3-day session limit — they need an active Claude Code session)
