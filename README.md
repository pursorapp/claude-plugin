# Pursor for Claude

Pursor is your company's control panel for AI.

Centralize all your system connections by connecting each system to
Pursor once. Everyone in the company adds the Pursor MCP to their Claude
and works from the same connections, instead of each person setting up a
subset of their own.

Decide who gets access to what with granular data access controls for
each person. Their Claude gets only what you allowed, and tells them who
to ask when they need more access. When someone leaves, you remove them
once.

See the agents your people build. When someone builds a repeating job in
Claude, Pursor registers it under their name and reports what it does,
how often it runs and when it last ran.

Every request is recorded. You see how many each person makes, never
what they asked.

## Getting Pursor

Start at https://pursor.com/start. If your company already uses Pursor,
ask an admin there to add you on Team.

## Install

```
claude plugin marketplace add pursorapp/claude-plugin
claude plugin install pursor@pursor
```

The first call opens pursor.com: sign in, approve, and from then on
Claude uses Pursor as you. In claude.ai or Cowork, add Pursor from
Claude's directory (https://claude.ai/directory/pursor), or add
`https://pursor.com/api/mcp` as a custom connector.

## What it reads

The kinds of data your company switched on for you, and no others. A
person at a firm that serves a company reads that company only once its
team has accepted them.

## What it records

Every tool call is recorded under your name: which tool, which company,
how long. Your company sees a count of your requests, never what you
asked. A repeating job that announces itself is listed on the company's
Agents page with its name, what it says it does, its owner and its runs.

## Disconnect

On Connections in Pursor, the "Your AI" line has Disconnect. Signing out
everywhere ends it too. In Claude Code, `claude mcp logout pursor`.

## Tools

| Tool | What it returns |
| --- | --- |
| `clients` | The companies you can see |
| `agent` | Lists a repeating job on the company's Agents page, under your name |
| `ask` | A question put to what the company has connected, recorded; for a person with every kind of data on |

For a company with an accounting system connected, and a person with
Accounting on:

| Tool | What it returns |
| --- | --- |
| `today` | The Inbox: what needs a person today, one line per card |
| `card` | One card whole, with its reason and the answer it carries |
| `close` | The month's close: what needs a person, and the rows behind it |
| `reconcile` | Every account the close reconciles, one line each |
| `account` | One account for a month: the books against the bank or the rail |
| `cashflow` | The open twelve-week sheet, where the company has it |

Documentation: https://pursor.com/plugin
