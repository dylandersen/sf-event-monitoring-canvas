---
name: sf-event-monitoring-canvas
description: Creates an executive-readable Cursor Canvas from Salesforce Event Monitoring logs. Use when the user asks to audit Salesforce org activity, summarize EventLogFile data, identify API/RestApi/Login/Apex/Lightning activity, or create an Event Monitoring Canvas.
disable-model-invocation: true
---

# Salesforce Event Monitoring Canvas

## When Invoked

Create a privacy-conscious Cursor Canvas summarizing Salesforce Event Monitoring activity for a target org. The Canvas explains, for a non-technical executive audience, what happened, who did it, where it came from, and what Salesforce objects or features were accessed.

Treat this as a complete workflow: collect inputs, query Salesforce with `sf`, download log CSVs, aggregate locally, resolve users and connected apps where possible, then write the final `.canvas.tsx`.

## Required Inputs

Before running commands, determine:

- Target org alias
- Org display name for the Canvas
- Lookback window in days, defaulting to `7`
- Target username, optional and only needed if the user provided it for clarity

If the org alias or org display name is missing, ask the user before querying Salesforce. Do not assume a default org. If the lookback window is missing, use 7 days and state that default.

Useful question:

```text
Which Salesforce org alias and display name should I use for the Event Monitoring Canvas? The lookback defaults to 7 days unless you want a different window.
```

## Hard Rules

- Use Salesforce CLI (`sf`) only for Salesforce org access.
- Do not use MCP for Salesforce queries, downloads, user resolution, or org operations.
- Use local bash/Python scripts for CSV parsing and aggregation.
- Cursor file tools are allowed for creating the final `.canvas.tsx` artifact.
- Never print raw CSV contents.
- Do not expose raw CSV rows, session identifiers, login keys, request IDs, tokens, or unnecessary full URLs.
- Do not deploy anything.
- Keep the raw CSVs and sanitized summary in `/tmp`; only the Canvas should be written to the Cursor canvas directory.

## Workflow

### 1. Prepare Names

Create a filesystem-safe alias by lowercasing the org alias and replacing non-alphanumeric characters with `-`. Use:

```text
/tmp/sf-event-activity-<safe-org-alias>-csv/
/tmp/sf-event-activity-<safe-org-alias>-summary.json
```

Canvas filename:

```text
salesforce-org-activity-<safe-org-alias>.canvas.tsx
```

### 2. Query EventLogFile Rows

Use the target org alias and lookback window:

```bash
sf data query -o <ORG_ALIAS> --json -q "SELECT Id, EventType, LogDate, LogFileLength FROM EventLogFile WHERE LogDate = LAST_N_DAYS:<LOOKBACK_DAYS> AND EventType IN ('Login','API','RestApi','ApexExecution','LightningInteraction') ORDER BY LogDate DESC"
```

If no rows are returned, stop and tell the user that no matching Event Monitoring logs were available for the window.

### 3. Download Raw Log Bodies

Download each returned log body to a temp directory:

```bash
/tmp/sf-event-activity-<safe-org-alias>-csv/<EventType>-<Id>.csv
```

Use:

```bash
sf api request rest "/services/data/v62.0/sobjects/EventLogFile/<Id>/LogFile" -o <ORG_ALIAS> > "/tmp/sf-event-activity-<safe-org-alias>-csv/<EventType>-<Id>.csv"
```

Use a bash array with `EventType:Id` pairs or a Python script so file names and IDs are parsed safely. Some files can be several MB; aggregate them in code.

After download, verify that files are larger than tiny error placeholders and that the file count matches the EventLogFile row count. If any download failed, retry only the failed file.

### 4. Parse CSVs And Resolve Users

Parse with Python's `csv.DictReader`. Collect every distinct `USER_ID_DERIVED`.

Resolve users with chunked SOQL:

```bash
sf data query -o <ORG_ALIAS> --json -q "SELECT Id, Name, Username, Profile.Name FROM User WHERE Id IN (<chunked quoted ids>)"
```

If a `USER_ID_DERIVED` no longer resolves, keep its aggregate activity and label it `Unknown or inactive user`.

### 5. Detect Connected Apps And MCP Patterns

For API and RestApi logs, extract these fields when present:

- `CONNECTED_APP_ID`
- `CLIENT_NAME`
- `USER_AGENT`
- `METHOD_NAME`
- `ENTITY_NAME`
- `URI`
- `CLIENT_IP`

Group API activity by connected app ID, client name, user agent, method, object, URI pattern, and source IP. If `CONNECTED_APP_ID` is populated, attempt to resolve it:

```bash
sf data query -o <ORG_ALIAS> --use-tooling-api --json -q "SELECT Id, Name, DeveloperName FROM ConnectedApplication WHERE Id IN (<chunked quoted ids>)"
```

If that fails, try available CLI-supported setup/tooling objects only if you can do so with `sf` and without MCP. If connected app resolution remains unavailable, keep summarized counts by connected app ID internally and present them as unresolved OAuth clients only when useful.

Only label activity as Cursor, MCP, Salesforce CLI, SFDX, or related tooling when `CLIENT_NAME`, `USER_AGENT`, `METHOD_NAME`, `URI`, connected app name, or `CONNECTED_APP_ID` clearly supports that attribution. If unclear, call it `API client` or `integration activity`.

If Salesforce-hosted MCP activity is detected, explain that Event Monitoring captures it as Salesforce API activity under the authenticated user, connected app, IP, method, and object touched.

### 6. Aggregate Safely

Normalize values before summarizing:

- Strip wrapping quotes from CSV string fields.
- Convert missing clients to `API client`.
- Convert missing objects to `Unspecified object`, but keep a separate count instead of making it the main "top object."
- Simplify browser/user-agent strings to human-readable labels.
- Count distinct source IPs from `SOURCE_IP` and `CLIENT_IP`.
- Separate real people from integration/system users using name, username, profile, browser, login type, client name, and user-agent patterns.

### 7. Write Sanitized Aggregate JSON

Write:

```bash
/tmp/sf-event-activity-<safe-org-alias>-summary.json
```

The aggregate may include:

- total events
- distinct users
- distinct source IPs
- event counts by type and day
- top users
- top client apps
- top connected apps / OAuth clients
- top Salesforce objects or features touched
- top methods
- summarized Login, ApexExecution, and LightningInteraction table rows
- notes about unresolved users or unclear clients

The aggregate must not include raw CSV rows, session keys, login keys, request IDs, tokens, or full sensitive URLs.

## Event Columns To Use

- Login: `USER_ID_DERIVED`, `LOGIN_STATUS`, `SOURCE_IP`, `COUNTRY_CODE`, `BROWSER_TYPE`, `LOGIN_TYPE`
- API / RestApi: `USER_ID_DERIVED`, `CLIENT_NAME`, `METHOD_NAME`, `ENTITY_NAME`, `URI`, `ROWS_PROCESSED`, `CLIENT_IP`, `CONNECTED_APP_ID`, `USER_AGENT`
- ApexExecution: `ENTRY_POINT`, `RUN_TIME`, `NUMBER_SOQL_QUERIES`, `BOT_ID`, `PLANNER_ID`, `USER_ID_DERIVED`
- LightningInteraction: `USER_ID_DERIVED`, `UI_EVENT_SOURCE`, `COMPONENT_NAME`, `RECORD_TYPE`, `PAGE_URL`, `CLIENT_IP`, `BROWSER_NAME`

## Canvas Requirements

Before writing a Canvas, use the Cursor canvas skill or Canvas SDK declarations if available. Write exactly one `.canvas.tsx` file in the current workspace's Cursor canvas directory:

```text
/Users/<user>/.cursor/projects/<workspace-id>/canvases/salesforce-org-activity-<safe-org-alias>.canvas.tsx
```

Use inline aggregate data only. Do not fetch from the Canvas.

Canvas title:

```text
Salesforce Org Activity: <ORG_DISPLAY_NAME>
```

Subtitle:

```text
Salesforce Event Monitoring · org <ORG_DISPLAY_NAME> · last <LOOKBACK_DAYS> days
```

Include:

- 3 stat tiles: total events, distinct users, distinct source IPs
- This explainer sentence: `Event Monitoring captured every sign-in, API request, automation run, agent action, and UI interaction below — with the user, time, IP, and object touched.`
- A card per non-empty event type

### Card 1: Sign-ins (Login)

Show:

```text
User | Result | Source IP | Country | Browser
```

Separate real people from integration/system users based on username, profile, browser, login type, and client patterns.

### Card 2: Data & Metadata Access (API + RestApi)

Show:

- top users
- top client apps
- top connected apps / OAuth clients when available
- Salesforce objects touched, such as Account, Opportunity, Case, Lead, Contact, custom objects, metadata, Agentforce metadata, or Data Cloud objects
- common methods, such as query, insert, update, delete, read, meta_deploy, meta_list
- number of distinct IPs

Only attribute activity to Cursor, MCP, Salesforce CLI, SFDX, or related tooling when the logs clearly support it.

### Card 3: Apex Executions

Show:

```text
Entry point | Runs | Total ms | SOQL
```

Add an `Agent action` badge to any row where `BOT_ID` or `PLANNER_ID` is populated. Explain that these are governed Salesforce automation or Agentforce actions captured as real Apex execution.

### Card 4: UI Interactions (LightningInteraction)

Show:

```text
User | Action | Component | Browser | IP
```

Describe this as human activity inside Salesforce.

Footer:

```text
Every API read, automation run, agent action, and UI interaction is captured as an auditable Salesforce Event Monitoring record — with the user, time, IP, and object touched.
```

Keep the Canvas clean, executive-readable, and privacy-conscious. Summarize patterns and highlight notable activity.

## Verification

Before responding:

- Confirm the EventLogFile count, downloaded CSV count, total parsed events, distinct users, and distinct source IPs.
- Confirm user resolution completed, including any unresolved users.
- Confirm connected-app detection was attempted when `CONNECTED_APP_ID` appeared.
- Confirm the Canvas TypeScript check reports no errors.
- Return a markdown link to the Canvas file and a short summary of the key counts.

