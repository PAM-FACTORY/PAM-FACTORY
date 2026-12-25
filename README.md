# Dmitriy Radu

**IT leader and AI engineer. I help companies in Central Asia put AI agents into real work: from the business task and data security to a running system with a measured result.**

Angren, Tashkent region, Uzbekistan · remote, or 1–2 office days a week in Tashkent · Russian, English

---

## About

I work as a player-coach: I lead people and I still build and run the systems myself.

**Leadership**
- Deputy Director for CIS at SIA Mega Grupa.
- Led teams of up to 10 people and trained specialists.

**Engineering**
- 20 years in systems administration and infrastructure: servers, networks, security. Microsoft and Cisco are my core platforms.
- I understand business from the inside through investment projects, so I start with the question "where does this pay off?", not with the model.
- I build and run my own self-hosted stack of AI agents (PAM), so what I recommend is something I have operated myself.
- I work with the Claude, GPT, Gemini and DeepSeek model families and pick the one that fits the task.
- Currently studying through Anthropic Academy.

**Focus:** AI plus leadership: deploying AI agents reliably and safely, and leading the teams and processes around them. Agent architecture, MCP, memory, security of code and data, operations.

---

## Projects

> The source code of these projects is private, except LocalSandbox and subagent-usage, which are open source (MIT). This page describes what each one does and why it exists.

### PAM: Personal Autonomous Manager
A self-hosted stack of AI agents that automates my own work.
- Agents connected through MCP, tasks passed through a NATS message bus, workflows in Windmill, everything in Docker.
- Long-term memory service for agents.
- **Shows:** how to build and operate an agent system end to end, not just call an API.

### Librarian: memory for an AI agent
When an agent's context is compacted, it forgets what was already established and starts collecting facts again. The Librarian brings back verified references in seconds:
- the user's exact words with date and time, plans and decisions;
- a map of nodes, services and how they connect;
- measurements, prices and deadlines.

Every record carries its freshness and its source. It works through hooks: on each message and after every compaction.
- **Shows:** an answer to one of the real weak spots of agents: lost context, repeated work and wasted tokens.

### LocalSandbox: script sandbox ([open source](https://github.com/PAM-FACTORY/LocalSandbox))
Checks an admin script before it runs: a dangerous-command scan and a run in a disposable Windows Sandbox next to decoy folders, with an HTML risk report.
- Agents write and run code; this answers the question "will this script harm us?" before it does.
- **Shows:** a security-first approach to AI in production.

### subagent-usage: token counter for AI subagents ([open source](https://github.com/PAM-FACTORY/subagent-usage))
Counts how many tokens Claude Code subagents actually consumed, from the logs on your own machine. Python, no dependencies.
- In the logs we checked, the number in a subagent's completion notice is the size of its last request, not its total. This tool adds up every request.
- **Shows:** cost control for agent systems based on measurements, not on the first number on the screen.

### Angren business channel
A Telegram channel about business in Angren, Uzbekistan, with automated collection and posting.
- **Shows:** a working automation anyone can see from the outside, and knowledge of the local market.

---

## Stack

`Microsoft` `Cisco` `Claude` `Claude Code` `MCP` `Docker` `NATS` `Windmill` `Linux` `Telegram Bot API`

---

## Writing and consulting

I write about AI adoption in business, agent engineering and AI in Central Asia, and I consult companies on AI adoption.

---

### Коротко по-русски

ИТ-руководитель и инженер по ИИ, «играющий тренер». Помогаю компаниям Центральной Азии внедрять ИИ-агентов (Claude, GPT, Gemini, DeepSeek): от задачи и безопасности данных до работающей системы и измеренного результата. За плечами 20 лет в ИТ (Microsoft, Cisco), должность заместителя директора по СНГ, команды до 10 человек и опыт инвестиционных проектов. Построил собственный стек агентов PAM, память для агентов «Библиотекарь», песочницу для проверки скриптов, счётчик расхода токенов субагентами и автоматический Telegram-канал о бизнесе Ангрена. Пишу о внедрении ИИ и консультирую компании.
