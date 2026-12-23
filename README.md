# Pursor for Claude

Your company's connected systems in Claude, with the access your company
gave you.

Pursor is where a company connects its systems once, decides who sees
what, and sees the agents its people build. This is how your Claude
reaches what your company connected.

- **One connection.** Your company connects a system to Pursor once, and
  everyone's Claude can use it. You add Pursor; you don't add each system
  yourself.
- **Your own access.** You read the kinds of data your company switched
  on for you. Where one is off, Claude tells you which, and who can turn
  it on.
- **Your agents, listed.** A repeating job you build in Claude appears on
  your company's Agents page under your name, with how often it runs.
- **Recorded.** Every request is recorded under your name. Your company
  sees how many, never what you asked.

What you can read depends on what your company has connected. Claude
cannot post or change anything in those systems.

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
