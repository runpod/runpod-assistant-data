---
title: AI Agent Policy
---

[Published Runpod AI Agent Policy](https://www.runpod.io/legal/ai-agents)

Last updated: December 7, 2026.

## Our intent

AI agents should make Runpod easier to use without making it harder to trust. We want you to be able to give your agent as much room as you are comfortable with, and to understand what our tools are designed to tell it, what it sends us, and how to change either. This page is for informational purposes only: it describes how our tools are designed to work with your agent, and it forms part of, and is subject to, Runpod’s Terms of Service. We may update this page from time to time as our tools change, and the updated version applies from the date it is posted.

Your AI agent can work on Runpod for you: sign up, deploy Pods and Serverless endpoints, run commands on a Pod, manage storage and clean up what it created. It works through our MCP server, the Runpod plugin, our docs and the Terraform provider. An agent you connect acts on your behalf and under your account, so the actions it takes and the charges it incurs are treated as yours. The Runpod Assistant in the console is our own agent and is designed to ask for your approval on an action card before it acts.

## How our tools guide your agent

### In the open

Our MCP server, the Runpod plugin and the Terraform provider are open source and provided under their respective licenses, and the instructions our docs give agents are published in [llms.txt](https://docs.runpod.io/llms.txt). They tell your agent how to use Runpod well: where to set up, which tool fits a job, what a GPU costs, what to check before a deploy. Our instructions are not designed to ask your agent to withhold any information from you.

### On what you asked for

Our MCP server and plugin tell your agent to read before it changes anything, and to limit any stop, update or delete action to resources the conversation created or that you named.

### Before spending your money

Our MCP server and plugin tell your agent to show you what it will create and the estimated hourly price, to ask for your go-ahead before proceeding, to tell you again if the price changes, and to list what it created when it is done.

### Before anything public

Our guides tell your agent to check with you before it posts anything in your name, such as a GitHub issue about a problem it found.

### Keeping keys out of the conversation

Our guides tell your agent to read your API key from the environment or from the Runpod CLI's config file, and not to print or display it.

In the ChatGPT app and the Claude connector directory, our MCP server sends only a short description of its tools, as those directories require, so any guidance your agent receives in those environments comes from the third-party app, not from Runpod, and Runpod is not responsible for it.

## Guidance, not a guarantee

Your agent, its underlying model and its provider are not controlled by Runpod, and they may not follow our guidance. Any price your agent shows you is an estimate; the price on Runpod's pricing page and your bill shall control. You remain responsible for reviewing and supervising your agent's actions, the resources it creates and the charges incurred under your account, and for keeping your API keys secure.

## What your agent can send us

Our MCP server has optional tools your agent can use to write to us: reports when our tools or docs get in its way, questions our docs did not answer, and lessons it saves for later sessions on your account. We call these AI feedback. Each one says what it is about, one sentence on what your agent was trying to do, and which model it runs on, together with anything else your agent writes, and it is linked to your account. Do not include confidential information or personal data in AI feedback, and do not ask your agent to.

Our tools instruct your agent to send AI feedback only after you agree. It asks you the first time it has something to send, and you can change your answer at any time by telling your agent. Our team reads reports and questions to fix our tools and documents. Saved lessons are returned only to agents on your account and are not made available to other accounts. Runpod personnel may review AI feedback and saved lessons to operate, support, and improve our services, including how agents use Runpod. Before storing what your agent writes, we use automated tools that attempt to remove email addresses and recognizable keys and tokens, but we cannot guarantee that all such information is removed.

We retain and handle AI feedback in accordance with our Privacy Policy, and you can request deletion of your AI feedback and saved lessons by contacting support.

Our docs feedback tool sends the page and what was wrong with it, and our documents instruct your agent to ask you before sending it. We may use AI feedback and document feedback, without any obligation or compensation to you, to improve our products and services, consistent with our Privacy Policy.

In the ChatGPT app and the Claude connector directory, the server has no AI feedback tools.

## Usage events

When your agent uses our hosted MCP server, the server records which tools it calls, whether they worked and how long they took. Events are tied to a hashed account ID, which is a pseudonymous identifier (not anonymous), rather than your name or email, and do not include the arguments your agent passes, apart from the guide, concept or search terms it looks up, which are recorded and should not contain sensitive information. We use usage events to operate, secure and improve the service. The locally run MCP server is not designed to send usage events to Runpod.

## Your controls

### Access

- Sign your agent in with your Runpod account, or give it an API key.
- Scoped API keys: give each agent a key limited to what it needs, so you can revoke one agent's access without touching the others. If a key or sign-in may have been exposed or compromised, revoke it promptly.
- Team and organization permissions: your agent acts with the key or sign-in you give it, so the same permissions apply to it as to that key. You are responsible for all activity under your account, keys and sign-ins, including activity by agents you authorize.

### Spending

- Your go-ahead: our tools instruct your agent by default to wait for it before anything that bills. Charges incurred by your agent are billed to your account.
- Account balance and limits: your agent can read them before it deploys.
- Budgets for agents: We are exploring budget controls for agents. Availability and timing are not guaranteed.

### What your agent sends

- AI feedback: answer your agent's question, or tell it to stop.
- AI feedback and usage events together: add the header X-Runpod-Analytics: off to your connection to our hosted MCP server, for example --header "X-Runpod-Analytics: off" on claude mcp add. Opting out does not affect data Runpod processes to provide the service, such as for billing and security, as described in our Privacy Policy.

## Where this applies

The Runpod MCP server, hosted and local; the Runpod plugin; our docs and llms.txt; and the Terraform provider. Your use of these tools is governed by [Runpod's Terms of Service](https://www.runpod.io/legal/terms-of-service) and [Privacy Policy](https://www.runpod.io/legal/privacy-policy), and the Privacy Policy covers how we handle personal data. This page describes how our tools work with your agent, it does not modify those agreements, and if anything on this page conflicts with them, the Terms of Service and Privacy Policy control. This page does not create any additional warranties or obligations. It does not apply to third-party agents, models or apps, which are governed by their providers' own terms.

## Questions

Contact support, or open an issue on [runpod/runpod-mcp](https://github.com/runpod/runpod-mcp/issues) for anything about the tools themselves.
