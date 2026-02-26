# The OpenClaw Book: Everything You Need to Master Your AI Agent

Ten chapters covering architecture, setup, skills, prompting, planning, optimization, proactive automation, sub-agents, real-world use cases, and security. Whether you just set up your first instance or you have been running one for months, this openclaw book is the complete reference for getting the most out of the platform.

## Table of Contents
1. 1 What Is OpenClaw
2. 2 Setting Up Your OpenClaw
3. 3 Skills: How Your Agent Gets Smarter
4. 4 How to Prompt: Think Before You Execute
5. 5 Planning: Most Work Is Done Before Building
6. 6 Optimization: Make It 10x Smarter
7. 7 Proactive AI: Your 24/7 Employee
8. 8 Sub-Agents: Build Your AI Team
9. 9 Real-World Use Cases
10. 10 Security: Lock It Down

## 1. What Is OpenClaw

### 1.1 The Architecture
OpenClaw is not a chatbot. It is an autonomous AI agent platform that runs on hardware you control. Understanding the architecture is the first step to using it well, and the core loop is surprisingly simple once you see it clearly.
Every interaction follows the same cycle: you send a message through a channel like Telegram, WhatsApp, Discord, or any supported platform. That message hits the Gateway, which is a process running 24/7 on your server. The Gateway takes your message and sends it to a large language model along with your agent's full context: its personality, its knowledge about you, its memories, and its operating instructions. The model processes everything and responds, sometimes with a direct reply and sometimes with a tool call.
Tool calls are where things get interesting. If the model decides it needs to take action, it can read or write files, execute shell commands, browse the web, send messages on your behalf, interact with APIs, or schedule future tasks. After executing a tool call, the result goes back to the model, which decides what to do next. This loop can repeat as many times as needed. The model might read a file, search the web, write code, test it, fix a bug, and then respond to you, all in a single interaction.
To put this in practical terms: you message your agent "draft an email to the client about the project delay." The model reads your recent conversation history and your relationship with that client from memory files, checks the project build log to understand the actual status, drafts an email in your voice, and sends you the draft for approval. If you say "send it," the agent opens your Gmail integration and sends the email directly. One message from you triggered reading, writing, reasoning, and execution. That is the core loop in action.
The Gateway itself is lightweight. It does not do the thinking. It routes messages between you and the LLM, manages tool execution, handles scheduling, and maintains the connection to your messaging platforms. Think of it as the nervous system connecting your brain (the LLM) to your hands (the tools). It runs 24/7 with minimal resource usage, typically consuming less than 500MB of RAM even under heavy load.
The key insight is that OpenClaw is not running on someone else's cloud. The Gateway runs on YOUR server, whether that is a VPS you rent for $15 a month or a Mac Mini sitting on your desk. Your data stays on your machine. Your conversations, your files, your memories, your business data. None of it passes through a third-party service beyond the LLM API call itself. This matters for privacy, for compliance, and for the simple peace of mind that comes from knowing exactly where your data lives.

### 1.2 The Brain Files
Every OpenClaw agent has a set of files that define who it is, what it knows, and how it operates. Think of these as the agent's brain. Change the files, change the AI. This is not a metaphor. These files load into every conversation, shaping every response, every decision, every action the agent takes. Understanding them is understanding your agent.

#### SOUL.md
This is your agent's personality. Its tone, its communication style, its boundaries, its values. If you want your agent to be formal and professional, you write that into SOUL.md. If you want it to be casual and funny, you write that instead. The SOUL file shapes every single response the agent produces.
Some users create agents that are direct and no-nonsense. Others build agents with distinctive personalities, complete with sarcasm, humor, or a particular communication cadence that feels like a colleague rather than a tool.

#### USER.md
This file is about you. Your name, your business, your goals, your preferences. The more context your agent has about who you are and what you are trying to accomplish, the better its output becomes.

#### MEMORY.md
Long-term memory that persists across sessions. Your agent wakes up fresh every time, with no inherent memory of previous conversations, but MEMORY.md gives it continuity. 

#### AGENTS.md
Operating instructions. This is the rulebook for how the agent behaves: how it handles files, when it should ask permission versus act independently, how it manages memory, what it does during idle time, and how it operates in group chats.

#### TOOLS.md
Local configuration notes. Account names, IP addresses, camera names, SSH hosts, voice preferences. This is NOT where instructions go.

#### HEARTBEAT.md
A periodic checklist. When the agent wakes up on its heartbeat cycle, it reads HEARTBEAT.md and follows the checklist.

### 1.3 Why This Is Different
Ownership, Memory, and Accumulation.
Ownership: Your agent runs on your hardware. No vendor lock-in. No dependency on a company staying in business.
Memory: OpenClaw remembers everything you tell it to remember, because memory is just files on disk. There is no context window limit for stored knowledge.
Accumulation: Every time your agent builds something useful, it can save that work as a skill. Skills are reusable instruction sets that make the agent better at specific tasks. 

## 2. Setting Up Your OpenClaw

### 2.1 Choose Your Hardware
VPS (Virtual Private Server) is the recommended path for most users. A Hetzner CX43 gives you 8 vCPU cores, 16GB of RAM, and 160GB of storage for roughly $15 per month. 
Mac Mini is the alternative for users who want everything local.

### 2.2 The "AI Installs AI" Setup
The setup process uses Claude Code (Anthropic's CLI tool) to install everything automatically.

```
npm install -g @anthropic-ai/claude-code
```
```
claude
```
```
claude setup-token
```

### 2.3 Essential First Connections
Create a dedicated Gmail account for your OpenClaw. 
```
yourname-openclaw@gmail.com
```

Groq Whisper should be your first connection. Gives your agent the ability to understand voice messages using Whisper transcription, completely free.
SearXNG is a self-hosted search engine that gives your agent web search capabilities without rate limits or API costs.
Google Workspace integration connects Gmail, Google Calendar, and Google Drive.
GitHub and Vercel let your agent deploy websites and tools.

### 2.4 Subscription Tiers
OpenClaw itself is free and open source. The cost comes from the AI model that powers it.
- $20/month (Claude Pro) is the trial tier.
- $100/month (Claude Max) is where most users land.
- $200/month (Claude Max 2x) is for heavy users.

### 2.5 Onboarding Your Agent
The quality of your onboarding directly determines the quality of every interaction that follows.
Onboarding Prompt
```
I just set up OpenClaw and I want you to learn about me and my business. Ask me questions one at a time to build a comprehensive understanding of: - Who I am and what my business does - My daily workflow and biggest time sinks - What tools and platforms I use - My short-term and long-term goals - What I wish I could automate After the interview, update USER.md with everything you learned and suggest 5 specific ways you can help me starting today.
```

## 3. Skills: How Your Agent Gets Smarter

### 3.1 What Skills Are
Skills are reusable instruction sets that load only when needed. They live in a skills/ folder, each with its own SKILL.md file that tells the agent what the skill does, when to use it, and how to execute it.

### 3.2 Three Ways to Create Skills
Method 1: From scratch. Describe what you want and let the agent build it.
Method 2: From a completed task. After the agent does something well, tell it: "Turn what you just did into a skill." 
Method 3: Explain and refine. Walk the agent through a process step by step.

Turn a Completed Task into a Skill
```
That was great. Turn what you just did into a reusable skill. Include every step, the decision logic you used, and any templates. Save it to skills/ with a clear SKILL.md so you can repeat this exact process whenever I ask.
```

### 3.3 The Feedback Loop
Skills get better over time, but only if you give feedback. Use the Feedback Prompt to permanently upgrade capabilities.

Feedback Prompt
```
Good output, but two changes needed: 1. [Specific feedback about what to change] 2. [Specific feedback about what to change] Update the skill with these changes so all future runs follow these new guidelines automatically.
```

### 3.4 Notable Community Skills
- QMD (Query Memory Database)
- SuperMemory
- Agent Browser
- Frontend Design
- Prompt Injection Defense

## 4. How to Prompt: Think Before You Execute

### 4.1 The Golden Rule: Flesh Out Before Executing
Explain your idea, let the agent ask clarifying questions, agree on the approach together, then execute.

The "Flesh Out First" Prompt
```
I want to [describe the goal]. Before you start building anything, let's flesh out the approach together. Ask me clarifying questions about: - The audience and purpose - Any constraints or preferences I have - What success looks like Then propose a plan. I'll review it before you execute.
```

### 4.2 Meta Prompting
Ask the agent to write its own prompts based on what it handles best.
Basic Meta Prompt:
```
I need to write a cold outreach email... Write the best possible prompt...
```

### 4.3 The Feedback Prompt
Focus on permanent corrections by telling the agent to update the skill.

### 4.4 Copy-Paste Prompt Toolkit
Brainstorm Use Cases
```
Based on everything you know... brainstorm 15 specific things you could do for me...
```
Skill Creation Prompt
```
Create a new skill for [task description]...
```
Context File Audit
```
Audit all of your context files right now...
```

## 5. Planning: Most Work Is Done Before Building

### 5.1 Why Planning Matters
Any project that involves more than three steps or will take more than two hours needs a plan document first.

### 5.2 The Planning Workflow
Project Planning Prompt
```
I want to build [project description]. Before we start, create a plan document...
```

### 5.3 Build Logs: Never Lose Context
Create a build log file: memory/build-project-name.md. Log every step as it happens.

Build Log Prompt
```
Before we start building, create a build log at memory/build-[project-name].md...
```

### 5.4 Managing Sub-Agent Projects
One feature per spawn. Break the project into discrete tasks and assign one task per sub-agent session.

## 6. Optimization: Make It 10x Smarter

### 6.1 The Token Problem
Bloated files cause slower responses, lower quality output, and higher costs.

### 6.2 The Audit Prompt
```
Audit all of your context files right now...
```

### 6.3 Context File Best Practices
TOOLS.md should contain addresses and account names ONLY.
MEMORY.md should be compact and curated.
HEARTBEAT.md should be a short checklist.

### 6.4 Smart Model Routing
Use faster / cheaper models for simple tasks to drastically cut API costs, reserving Opus for complex interactions.

## 7. Proactive AI: Your 24/7 Employee

### 7.1 The Proactive Mindset
Switch from a reactive user asking questions to a manager who receives proactive updates and suggestions from their AI.

### 7.2 Heartbeats
Periodic check-ins where your agent wakes up, reads its HEARTBEAT.md, and acts on tasks.

Heartbeat Setup Prompt
```
Set up my heartbeat system...
```

### 7.3 Cron Jobs
Cron jobs are for exact-time tasks (like morning reports or overnight builders).

### 7.4 Morning Reports
Start the day with a briefing on meetings, emails, leads, content, and overnight tasks.

Morning Report Prompt
```
Set up a morning report cron job for 7:00 AM every day...
```

### 7.5 Accountability Mode
The agent checks in at escalating levels of intensity to ensure tasks get done.

### 7.6 Overnight Autonomous Work
Use cron jobs so the agent can build tools, do research, or draft content at 3:00 AM.

### 7.7 Lead and Opportunity Monitoring
Automated tracking for CRM leads, new inquiries, and identifying mentions on forums.

## 8. Sub-Agents: Build Your AI Team

### 8.1 The Concept
A team of specialist AI agents, each with its own personality and job description.

### 8.2 Types to Build
Website Builder, SEO Agent, Competitor Research, Content Writer, Outreach Agent, Research Agent.

### 8.3 Creating a Sub-Agent
Sub-Agent Creation Prompt
```
Help me create a sub-agent called [NAME] that specializes in [SPECIALTY]...
```

### 8.4 Management Rules
Stagger spawns, use ephemeral sessions, don't overlap heartbeats.

### 8.5 Practical Workflows
Overnight research batches, website deployment in 10 minutes, content pipelines, the lead machine.

### 8.6 Information Isolation and Token Savings
Sub-agents are cheaper and more secure because they load only what is necessary to do their domain-specific job.

## 9. Real-World Use Cases

### 9.1 SEO Domination
Site audits, keyword gap analysis, programmatic SEO, content optimization.

### 9.2 YouTube Content Machine
From idea research and scripting to b-roll lists, thumbnails, optimization, and filing in Google Drive.

### 9.3 Business Operations
Automated booking prep briefs, intelligent email triage, CRM tracking, and proactive business summaries.

### 9.4 Content Accountability and LinkedIn
An automated content pipeline coupled with firm check-ins to fix consistency problems.

### 9.5 Tools and Integrations
Drive, Analytics, Search Console integrations mapped out.

### 9.6 Industry Examples
From Real estate management to AI agency operations and physical meatspace API outsourcing.

### 9.7 Meta Prompts for Any Business
Revenue Roadmap
```
Design a 90-day plan to increase my revenue by 30%...
```

Content Machine Design
```
Design a content machine for my business...
```

## 10. Security: Lock It Down

### 10.1 Why Security Matters
Your agent has full shell access to your environment. A compromised agent means a completely compromised machine.

### 10.2 The 12-Step Hardening Checklist
1. Security audit
2. Gateway Auth Token
3. DM Pairing
4. BotFather Lockdown 
5. UFW Firewall
6. File Permissions
7. Log Redaction
8. Sub-Agent Sandboxing
9. Tailscale private network
10. Vet third-party Skills
11. Use Strong Models for untrusted input
12. Review and Monitor

### 10.3 Tailscale Setup (Step-by-Step)
Use Tailscale to place the agent in a secure, zero-trust private network, closing external ports.

### 10.4 Mac-Specific Security
FileVault, disabling Sharing Services, binding properly, ensuring SIP is on.

### 10.5 Golden Rules
1. Never let the agent verify its own security.
2. Always read SKILL.md yourself before installing.
3. Apply least privilege always.

Full Security Hardening Prompt
```
Run through the complete security hardening checklist...
```

---
You have read the complete openclaw book. Ten chapters covering everything from architecture and setup to security hardening and multi-agent workflows. That is the knowledge. Now the question is implementation. If you are just getting started, go back to Chapter 2 and follow the setup guide. 
