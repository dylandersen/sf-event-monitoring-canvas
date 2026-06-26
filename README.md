# Salesforce Event Monitoring Canvas

An unofficial Cursor skill for turning Salesforce Event Monitoring logs into clear, executive-readable Cursor Canvases.

This skill helps teams understand how people, agents, MCP clients, connected apps, and API integrations are using Salesforce without dumping raw logs into a chat.

## Why This Exists

Salesforce Event Monitoring is powerful, but the raw log files are not easy for most people to read.

This skill gives Cursor a focused workflow for collecting EventLogFile data, summarizing it safely, and building a visual Canvas that explains:

- who signed in
- which users or integrations made API requests
- what Salesforce objects or features were touched
- where activity came from
- whether MCP, Cursor, Salesforce CLI, Agentforce, Apex, or Lightning activity appears in the logs

## What It Creates

The skill produces a privacy-conscious Cursor Canvas for a Salesforce org.

The Canvas is designed to be simple, polished, and useful for end users, admins, architects, and executives who need to understand org activity quickly.

It can highlight:

- login activity
- API and REST API usage
- connected app and OAuth client patterns
- possible MCP and Cursor-related Salesforce activity
- Apex execution
- Lightning UI interaction
- top users, clients, objects, methods, and source IPs

## How It Works

The skill uses the Salesforce CLI to query Event Monitoring data, downloads the relevant log files locally, aggregates the results, and writes a sanitized `.canvas.tsx` file.

It does not deploy anything.

It does not expose raw CSV rows, session identifiers, login keys, request IDs, tokens, or unnecessary full URLs.

## Installation

Install the skill with `skills.sh`:

```bash
npx skills add dylandersen/sf-event-monitoring-canvas
```

## When To Use It

Use this skill when you want to answer questions like:

- What API activity happened in this Salesforce org?
- Which integrations or connected apps are active?
- Is MCP activity visible in Salesforce Event Monitoring?
- Which objects are being read or modified through APIs?
- Who is logging in, from where, and with what clients?
- What should an executive know about org activity this week?

## Using The Skill

Ask Cursor for a Salesforce Event Monitoring Canvas and provide:

- the Salesforce org alias
- the org display name
- the lookback window, or use the default of 7 days

Example:

```text
Create a Salesforce Event Monitoring Canvas for org alias my-dev-org, display name "Acme Dev", for the last 7 days.
```

## Important Note

This is an unofficial Salesforce skill. It is not produced, endorsed, or supported by Salesforce.

It is a practical way to use Salesforce Event Monitoring with Cursor Canvases so teams can build better, safer ways to monitor MCP and API usage in Salesforce.

