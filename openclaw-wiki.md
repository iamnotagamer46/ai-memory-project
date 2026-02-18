# OpenClaw Wiki — Complete Reference
> Source: https://openclaw-wiki.vercel.app/ | Extracted: February 2026

---

## Table of Contents

1. [What Is OpenClaw?](#what-is-openclaw)
2. [Hardware Setup](#hardware-setup)
3. [Communication Channels](#communication-channels)
4. [AI Models & Strategies](#ai-models--strategies)
5. [Installation](#installation)
6. [Agent Profiles](#agent-profiles)
7. [Use Cases](#use-cases)
8. [Scaling Strategy](#scaling-strategy)
9. [Skills & MCP Servers](#skills--mcp-servers)
10. [Cost Optimization](#cost-optimization)
11. [OpenClaw vs Alternatives](#openclaw-vs-alternatives)
12. [Security](#security)
13. [Local Memory System](#local-memory-system)
14. [Ollama Setup](#ollama-setup)
15. [Troubleshooting](#troubleshooting)
16. [Quick-Start Path](#quick-start-path)
17. [Resources](#resources)
18. [Glossary](#glossary)
19. [Quick Reference Card](#quick-reference-card)

---

## What Is OpenClaw?

### One-Liner
OpenClaw is a **free, open-source AI assistant that lives on a computer you control** and talks to you through messaging apps you already use (Telegram, WhatsApp, Slack, Discord, iMessage, and more). Think of it as a really smart employee you can text tasks to — works 24/7 without breaks, holidays, or benefits.

### Name History
The project has been renamed twice — all three names refer to the same thing:

| Name | Period | Notes |
|------|--------|-------|
| **ClawdBot** | November 2025 | Original name, found in older tutorials/videos |
| **MoltBot** | January 2026 | Brief transition, ~one week |
| **OpenClaw** | Late January 2026 | Current official name |

> The terminal command is now `openclaw`. If an old guide says `clawdbot` or `moltbot`, just replace it with `openclaw`.

### What Agents Can Do
- Draft and send emails on your behalf
- Monitor and manage social media accounts
- Research competitors, markets, and trends
- Write content and SEO-optimised articles
- Build and deploy simple websites and landing pages
- Manage your calendar and daily schedule
- Run outbound sales sequences with personalised scripts
- Monitor code, servers, and scheduled tasks
- Pull analytics and create reports
- Manage inbox and flag what needs attention

### How It Differs from ChatGPT / Claude Web
| Feature | ChatGPT / Claude Web | OpenClaw |
|---------|---------------------|----------|
| Memory across sessions | No | Yes |
| Can send emails | No | Yes |
| Checks calendar | No | Yes |
| Browses web autonomously | No | Yes |
| Runs scheduled tasks | No | Yes |
| Always-on | No | Yes |

OpenClaw is **persistent** (remembers), **connected** (accesses your tools), and **proactive** (checks things on a schedule).

---

## Hardware Setup

### The Big Decision: Local Machine vs Cloud VPS

| Factor | Local Machine (Mac Mini) | Cloud Server (VPS) |
|--------|--------------------------|-------------------|
| Monthly cost | $0 after purchase (~$3-5/mo electricity) | $5-50/mo |
| Setup difficulty | Slightly harder (remote access setup) | Slightly easier |
| Performance | Excellent (dedicated hardware) | Good (shared resources) |
| Privacy | Maximum — stays in your home | Data passes through cloud provider |
| Local AI models | Yes — saves huge money long-term | Limited unless expensive GPU servers |
| Reliability | Depends on home internet/power | 99.9% uptime guaranteed |

**Community consensus:** A Mac Mini at home is the best long-term option for most people — one-time purchase, draws 20-40 watts, completely silent, can run local AI models for $0/query.

### Which Mac Mini?

#### Mac Mini M4 with 24GB RAM (~$800) — Good to Start
- Can run OpenClaw and basic local AI models
- Handles 7-8 billion parameter models
- Will hit memory limits with multiple heavy tasks
- *Think: one part-time employee who can't multitask well*

#### Mac Mini M4 Pro with 64GB RAM (~$2,000) — Community Favorite
- Runs 30-32 billion parameter models comfortably
- Handles multiple agents simultaneously
- Future-proof as AI models improve
- *Think: a small team working at the same time*

> **What does "RAM" mean?** Your computer's short-term working memory. A 32B parameter model needs ~20-40GB RAM. With 24GB you're maxed out with one medium model. With 64GB you can run a smart model AND have room for OpenClaw, browser, and other processes.

### VPS Options (If No Home Hardware)
- **Hetzner** — Best value. Servers from ~$5/month
- **DigitalOcean** — Extremely easy to set up ("Took 2 mins" per community)
- **Railway** — Good for developers, easy deployment

---

## Communication Channels

OpenClaw connects to your messaging apps so you can chat with your AI employee the same way you'd text a human team member.

| Channel | Best For | Setup | Key Notes |
|---------|----------|-------|-----------|
| **Telegram** | Most popular choice | Medium | Create via @BotFather. Multiple bots easily |
| **WhatsApp** | Personal assistant feel | Easy | QR code pairing. Feels like texting a human |
| **Slack** | Business/team environments | Medium | Perfect if team already uses Slack |
| **Discord** | Tech-savvy teams | Medium | Requires Developer Portal setup |
| **iMessage** | Apple ecosystem users | Easy | Only works if OpenClaw runs on a Mac |

### Which to Pick
- **Solo use:** Start with Telegram or WhatsApp
  - WhatsApp feels like texting a real assistant
  - Telegram is community favourite — create multiple bots for free, supports group chats
- **Team:** Slack if you already use it — add bot to specific channels per department

### Multi-Channel Setup
You can connect the **same** OpenClaw instance to **multiple channels simultaneously**:
- Telegram for personal quick tasks
- Slack for team collaboration
- WhatsApp for executive assistant functions

All running through the same brain, same memory and context.

### Team "Departments" Pattern
Create separate chat groups per business function, each with its own AI agent:
- Telegram group "SEO Research" → research agent
- Telegram group "Content Pipeline" → writing agent
- Telegram group "Sales Outreach" → outbound agent

---

## AI Models & Strategies

OpenClaw itself is free and open-source. It needs an AI model as its "brain" — you choose which brain to give each employee.

### Strategy 1: Claude Max Subscription — Simplest to Start
- **Cost:** $100-200/month
- **Setup:** Run `claude setup-token` and paste into OpenClaw
- **Pros:** Simple. No per-message billing. Predictable cost.
- **Cons:** Will hit rate limits with heavy use
- **Best for:** Getting started, light-to-moderate usage

### Strategy 2: API Keys — Most Flexible, Pay-Per-Use
- **Cost:** $50-$3,000+/month depending on usage
- **Where:** console.anthropic.com (Claude), platform.openai.com (GPT)
- **Pros:** Much higher rate limits. Can switch between models.
- **Cons:** Costs can balloon quickly
- **Best for:** Serious business use, heavy automation

### Strategy 3: Local Models via Ollama — Free After Hardware
- **Cost:** $0 per query, forever
- **How:** Install Ollama and download AI models that run on your machine
- **Pros:** Completely free. Maximum privacy. No rate limits ever.
- **Cons:** Less capable than Claude/GPT for complex tasks
- **Best for:** Routine tasks, heartbeats, cost-conscious operations

### The Smart Hybrid Approach (What Power Users Do)

| Tier | Model | Cost | Use For |
|------|-------|------|---------|
| Tier 1 | Local (Ollama) | $0/query | Heartbeats, simple lookups, memory search |
| Tier 2 | Claude Haiku / GPT-4o-mini | Fractions of a cent | Email drafting, summaries, basic research |
| Tier 3 | Claude Sonnet / GPT-4o | Few cents | Complex analysis, strategy, code writing |
| Tier 4 | Claude Opus | Most expensive | Critical decisions, high-stakes content |

> **The #1 Cost Trap: Heartbeats** — A heartbeat wakes your AI every 30 mins to check for tasks. If it uses Claude Opus, you're paying premium prices to check "anything new? nope." all day and night ($50-150+/month just for checking nothing). **Fix:** Run heartbeats on a free local model. Only escalate to Claude when it finds something important.

### Model Comparison

| Model | Where | Cost | Best For |
|-------|-------|------|---------|
| Qwen 2.5 (3B) | Local via Ollama | Free | Heartbeats, monitoring, memory |
| Qwen 2.5 (14B) | Local via Ollama | Free | More capable local tasks |
| GLM-4.7-Flash (9B) | Local via Ollama | Free | Good at tool calling, 128K context |
| Claude Haiku | Cloud API | Very cheap | Quick tasks, drafting |
| Claude Sonnet 4.5 | Cloud API | Moderate | Most business tasks, content |
| Claude Opus | Cloud API | Expensive | Complex strategy, critical decisions |

---

## Installation

### Prerequisites
- A computer that will stay on (Mac Mini, laptop, or VPS)
- A Claude API key OR Claude Max subscription
- Node.js version 22 or newer
- A Telegram account (easiest first channel)
- About 20-30 minutes

### Step 1: Install Node.js

**On Mac:**
```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.0/install.sh | bash
# Close and reopen Terminal, then:
nvm install 22
node --version  # Should show v22.x.x
```

**On Windows:**
1. Open PowerShell as Administrator
2. Run: `wsl --install`
3. Restart your computer
4. Open the Ubuntu app
5. Run the same Mac commands above

### Step 2: Install OpenClaw

**Option A — One-line installer (recommended):**
```bash
curl -fsSL https://openclaw.ai/install.sh | bash
```

**Option B — Manual via npm:**
```bash
npm install -g openclaw@latest
openclaw onboard --install-daemon
```

> **What's a Daemon?** A program that runs silently in the background. The `--install-daemon` flag makes OpenClaw start automatically when your computer boots.

### Step 3: Run the Setup Wizard
```bash
openclaw onboard
```
The wizard will ask you to:
1. Choose your AI model provider — pick "Anthropic Claude" and paste your API key
2. Connect a messaging channel — choose Telegram
3. Set up the workspace — default location is fine
4. Install default skills — accept the defaults

### Step 4: Set Up Telegram
1. Open Telegram → search for **@BotFather** (blue verified checkmark)
2. Send: `/newbot`
3. Give it a name (e.g., "My Business Assistant")
4. Give it a username ending in "bot" (e.g., `mybiz_assistant_bot`)
5. BotFather gives you a **token** — copy this long string
6. Paste the token when the OpenClaw wizard asks
7. Send any message to your new bot in Telegram (e.g., "hello")
8. In your terminal, you'll see a pairing code. Run:
```bash
openclaw pairing approve telegram <CODE>
```

### Step 5: Verify Everything Works
```bash
openclaw doctor
```
This checks: AI connection, messaging channel pairing, gateway running, configuration issues.

To see real-time activity:
```bash
openclaw logs --follow
```

### Step 6: Set Up Automatic Backups (DO THIS NOW)
> Your AI builds up memory, conversation history, custom skills, and configuration over time. Losing this is like losing months of an employee's institutional knowledge.

Send this to your AI via Telegram:
> "Please set up a cron job to backup your home directory ~/.openclaw into a zip file every night at 2 AM. Save backups to ~/Documents/openclaw-backups. Keep the last 14 days of backups and automatically delete anything older."

For extra safety, sync backups to cloud storage (iCloud, Dropbox, Google Drive).

### Step 7: Set Up Remote Access (Mac Mini at Home)
Use **Tailscale** for secure remote access:
1. Go to tailscale.com → create a free account
2. Download and install Tailscale on your Mac Mini
3. Download Tailscale on your phone/laptop
4. Sign in with the same account on both devices

Your devices are now connected through a private, encrypted tunnel. SSH into your Mac Mini from anywhere, securely. No router configuration needed.

---

## Agent Profiles

Instead of one generic assistant, create **specialised agents** — each with their own personality, skills, knowledge, and area of responsibility.

### What Each Agent Gets
- **Name and persona** — "Sarah the SEO Analyst" or "Chris the Content Writer"
- **System instructions** — What they know, how they behave, their responsibilities
- **Skills** — Which tools they can use (browser, email, file system, APIs)
- **Workspace** — Their own private folder of files and memory
- **Channel binding** — Which chat conversations they respond in
- **Model assignment** — Which AI brain they use

### Example: 3-Employee AI Team

**Employee 1: "Alex" — Research & Analytics**
- Role: Market research, competitor monitoring, SEO analysis, weekly reports
- Connected to: Web browser, Google Search, analytics tools, file system
- Model: Claude Sonnet
- Channel: Telegram group "Research Team"

Setup command to send your main bot:
> "Create a new agent profile called Alex. Alex is a research and analytics specialist. Their job is to monitor our market, track competitors, research trends, and produce weekly analysis reports. They should be thorough, data-driven, and proactive about surfacing important insights."

**Employee 2: "Maya" — Content Writer**
- Role: Blog posts, social media content, email newsletters, landing page copy
- Connected to: File system, web browser, Alex's keyword outputs
- Model: Claude Sonnet for final content, Haiku for drafts
- Channel: Telegram group "Content Team"

**Employee 3: "Jordan" — Operations & Email**
- Role: Email drafting, inbox management, calendar, daily briefings
- Connected to: Email (read-only at first), calendar, file system
- Model: Claude Haiku for routine, escalates to Sonnet for complex
- Channel: WhatsApp

### The Agent Chain — Real Magic
The most powerful setup is agents that **pass work to each other automatically**:
> "My content writer gets keywords from my SEO analytics agent... who pulls revenue trends from my reporting agent. SEO girl finishes her keyword research and posts it which fires a webhook to the content girl to write it."

---

## Use Cases

### Tier 1: Highest ROI — Start Here

**1. Outbound Sales & Lead Generation**
- Pulls leads from databases, researches each prospect's company, writes personalised outreach scripts, manages follow-up sequences
- Community: "Got clawdbot to code me an outbound AI agent flow for cold calling shopify CEOs... she pulls leads from apollo, researches the company and customizes each outbound script"
- Potential savings: Replaces/augments a $3,000-5,000/month SDR

**2. Email Management & Response Drafting**
- Scans incoming emails on schedule, drafts responses in your voice, flags urgent items, handles routine inquiries autonomously
- Potential savings: 1-2 hours/day of inbox management time back

**3. Content Creation Pipeline**
- Keyword research → content briefs → article drafting → editing → publishing
- Community: "100k content pages with content alone."
- Potential savings: Replaces $2,000-4,000/month content writer for routine production

**4. Rapid MVP & Website Building**
- Describe a product idea via chat, get a working website or application
- Community: "Spun up new online venture in 10 minutes" / "Fully baked MVP, built and launched in an hour"

### Tier 2: High ROI — Set Up Next

**5. Social Media Monitoring & Content** — Monitors timelines, summarises trends, tracks competitors, drafts posts, learns from successful content

**6. SEO Analysis & Optimisation** — Pulls data from Google Search Console, identifies underperforming pages, generates recommendations, creates content briefs

**7. Calendar & Scheduling Intelligence** — Creates personalised weekly briefings, manages scheduling conflicts, integrates with health data for energy-aware scheduling

### Tier 3: Creative & Experimental

**8. Ad Creative Generation & Testing** — Generate ad copy variations, create image prompts, A/B test concepts before spending ad budget

**9. Automated Code Testing & QA** — "One guy has his ClawdBot control a Claude instance and it runs through his app testing things and then instructs Claude to fix the changes"

**10. Personal Knowledge Management** — "You can just forward it stuff in telegram or slack and tell it to put it in the vault" — gets organised into Obsidian knowledge base automatically

**11. Voice-Activated Office Assistant** — "A python script that listens to my mac's mic and triggers clawdbot whenever I say 'jarvis'"

---

## Scaling Strategy

### When One Computer Is Enough (Most People)
- Running 1-5 agents with moderate workloads
- Agents aren't all doing heavy tasks simultaneously
- Have a Mac Mini M4 Pro with 64GB RAM
- Total monthly AI API usage is under $500

**For most small business operations, one well-configured Mac Mini handles everything. Don't over-engineer.**

### When You Need Multiple Computers
- Many agents needing simultaneous heavy tasks
- Security isolation: sensitive operations on a separate machine
- Reliability: if one goes down, others keep working
- Geographic distribution: bots in different regions

### Practical Scaling Path
1. Start with one machine running all agents
2. If you hit performance limits, add a second for heaviest-workload agents
3. If you need isolation, separate by trust level — public-facing on one machine, sensitive ops on another
4. Multiple VPS instances (e.g., 3 Hetzner servers at $10/mo each) can be cheaper and more flexible than one powerful machine

### Security Argument for Separation
> **Community's #1 Security Recommendation:** Run OpenClaw on its own dedicated machine, NOT your personal computer.

- OpenClaw has deep access — files, browser, potentially messages and email
- A specially crafted malicious email could theoretically instruct the AI to take unwanted actions
- The $500 cost of a Mac Mini is cheap insurance for keeping your personal machine safe

---

## Skills & MCP Servers

### What Are Skills?
Skills are pre-built abilities you install for your AI employees. Like hiring a human who "knows Excel" vs one who doesn't.

| Skill | What It Does |
|-------|-------------|
| Browser | Navigate websites, fill out forms, scrape data, take screenshots |
| File system | Read, create, edit, and organise files |
| Email | Send, read, and manage emails |
| Calendar | Create events, check availability, send invites |
| Page Cloner QA | Compare website designs for visual quality assurance |
| Reddit Reader | Monitor and scrape Reddit for research |
| Agent Swarm Workflow | Coordinate multiple agents on complex tasks |

Browse community-built skills: https://github.com/VoltAgent/awesome-openclaw-skills

### What Are MCP Servers?
MCP (Model Context Protocol) servers are **plugins that connect your AI employee to external tools and services**. Think of them as apps on a phone — each one gives the AI a new capability.

Examples:
- MCP server for your CRM → AI can look up and update customer records
- MCP server for Google Sheets → AI can read and write spreadsheets
- MCP server for Fireflies.ai → AI can access meeting transcripts

> **Mind-Blowing Feature:** You can ask OpenClaw to **build its own MCP servers**: "Clawdbot accomplished writing an entire private MCP server for an API I use frequently... scraped the docs, and created custom skills." Tell your AI to read documentation for a tool you use, and it will build its own integration. No coding required from you.

### How Many Skills/MCP Servers to Run
Be selective — each running MCP server uses about **200MB of RAM**. 10 running = 2GB RAM just for plugins.

**Recommendation:**
- Enable 3-5 core skills used constantly (browser, file system, email)
- Enable additional skills only when needed for specific tasks
- Configure different sessions with different skills: research agent gets browser + scraping, email agent gets email + calendar

### Creating Custom Skills
1. **Ask OpenClaw to create them:** "I need you to be able to interact with [tool/service]. Here's their API documentation: [link]." OpenClaw reads the docs and builds its own integration.
2. **Install community skills:** Browse the awesome-openclaw-skills repo.

---

## Cost Optimization

### Understanding the Cost Problem
AI models charge by "tokens" (~3/4 of a word). Every interaction costs tokens:
- Every message you send
- Every response generated
- Every document or email the AI reads
- Every webpage the AI browses
- The entire conversation history re-read with each new message

An always-on AI employee can burn through $100-3,000+/month in API costs.

### Tiered Model Architecture (Biggest Single Cost Saver)
Configure agents with **fallback models** in priority order:
```
1st: Local Ollama model (Qwen 2.5) — $0 per query
2nd: Claude Haiku — very cheap
3rd: Claude Sonnet — moderate cost
4th: Claude Opus — expensive, only when needed
```
OpenClaw tries the first model. If it fails or can't handle the task, it falls to the next. Automatic.

### Complete Cost-Saving Playbook

| Strategy | Estimated Savings |
|----------|-----------------|
| Run heartbeats on local models | $50-150/month |
| Session resets (daily at 3 AM, after 2hr inactivity) | 20-40% of token costs |
| Cron jobs instead of heartbeats for predictable tasks | Up to 90% of monitoring costs |
| Pull data into files instead of querying through AI | Significant for email/data-heavy workflows |
| Spawn fresh sub-agents per task (clean context) | 30-50% on complex workflows |
| Venice.ai as a router | Routes to cheapest capable model automatically |

> **Community approach on email:** "What I'm doing is running a cron to pull latest emails into a context file for it to review so it's not baked into the LLM heartbeat"

### Realistic Monthly Cost Estimates

| Setup Level | Description | Estimated Monthly Cost |
|-------------|-------------|----------------------|
| Free tier | Local models only via Ollama on Mac Mini | $0 (hardware cost only) |
| Budget | Claude Max subscription + local heartbeats | $100-200 |
| Moderate | Mixed API usage (mostly Haiku, some Sonnet) | $50-300 |
| Professional | Multiple Sonnet agents, regular use | $300-1,000 |
| Power user | Multiple Opus agents, heavy automation | $1,000-5,000 |

**Sweet spot for most small business owners:** Budget to Moderate range — Claude Max subscription for AI brain, local models handling routine tasks.

---

## OpenClaw vs Alternatives

### OpenClaw vs Claude Cowork

| Feature | OpenClaw | Claude Cowork |
|---------|----------|---------------|
| Talk via Telegram/WhatsApp/Slack | Yes | No |
| Runs on your own hardware | Yes | No (cloud only) |
| Custom skills & MCP servers | Extensive | Limited |
| Persistent 24/7 employee | Yes | Partially |
| Local AI models (free) | Yes | No |
| Setup difficulty | Medium | Easy |

- **Choose OpenClaw if:** You want a full AI employee accessible via messaging apps, running 24/7 on your own hardware, with deep customisation
- **Choose Claude Cowork if:** You primarily need a coding assistant with safer built-in permissions, and don't need messaging app integration

### OpenClaw vs N8N / Make / Zapier
These are workflow automation tools ("if this, then that") — not AI employees.

**They're complementary, not competing:**
- N8N/Make/Zapier: connect apps and trigger automated workflows
- OpenClaw: adds the "thinking" and "decision-making" layer
- **Best combination:** OpenClaw agents trigger N8N workflows via webhooks. The AI decides *what* to do, N8N handles the *execution plumbing*.

---

## Security

### The Non-Negotiable Rules

**1. Run on a dedicated machine (Critical)**
Not your personal laptop. Not the computer with your bank logins. A $500-800 Mac Mini is cheap insurance.

**2. Create fresh, separate accounts**
New Apple ID. New Gmail address. New accounts for everything. Don't give it YOUR personal logins.

**3. Start with read-only access and expand gradually**
Give permission to READ email but not SEND. READ calendar but not CREATE events. Verify behaviour over a few days, then expand permissions incrementally.

**4. Enable explicit consent mode**
In your OpenClaw configuration, set `exec.ask: "on"` — the AI must ask your permission before running commands on your computer.

**5. Never put API keys or backups in public repositories**
> "I have a backup script that zips to icloud, I would not put this in a repo, very danger." — Your backups may contain API keys, conversation history, and personal data.

**6. Be cautious with third-party skills**
Review skills before installing. Don't enable auto-update from unknown sources.

**7. Use Docker sandbox mode for maximum isolation**
Run OpenClaw inside a Docker container — limits what it can access on your computer. Set `sandbox.mode: "all"` in your config.

**8. Protect your Control UI with Tailscale**
Don't expose OpenClaw's web interface to the public internet. Use Tailscale so only your devices can access the management interface.

### The Email Attack Vector (The Scariest Real Risk)
Someone sends a specially crafted email with embedded instructions. When your AI reads the email, it could be tricked into following those instructions.

**Mitigations:**
- Don't give the AI direct email API access — have a cron job pull emails into a text file
- Use explicit consent mode so the AI asks before taking any action
- Start with read-only email access
- Be especially cautious about automated email replies

### Realistic Middle Ground
Dedicated Mac Mini, separate email account, read-only access initially, consent mode for file modifications and sending messages. Start cautious — you can always open up access later. You can't un-send an email or un-delete a file.

---

## Local Memory System

### Why This Matters
By default, every time your AI recalls information, it costs API tokens. With a **local memory system** using Ollama, your AI gets searchable long-term memory — completely free, running on your own hardware.

### How It Works
1. When your AI has a conversation or learns something, that information gets saved as a file on your computer
2. A local AI model (running free via Ollama) processes these files and creates searchable "embeddings" — like an index for meaning, not just keywords
3. When your AI needs to recall past information, it searches this local index — instantly, for free

> Community implementation: "Every 30 mins on a cron it goes through the JSONL of my conversations, sends it to qwen, then embeds it into vector DB for daily summaries."

> "Agent Zero-inspired memory architecture using 100% local resources. Background processor extracts typed memories from sessions via Qwen, hybrid vector+BM25 search via Ollama embeddings — zero API cost."

### What Your AI Employee Remembers
- Past decisions and the reasoning behind them
- Your preferences and working style
- Project history, milestones, and context
- Customer information and interaction history
- What worked and what didn't in previous tasks
- Your business processes and SOPs

All stored locally on your Mac Mini. All searchable. All at zero ongoing cost. Completely private.

---

## Ollama Setup

### Step 1: Install Ollama

**On Mac:**
```bash
brew install ollama
```
Or visit https://ollama.com and download the Mac installer.

**On Linux/VPS:**
```bash
curl -fsSL https://ollama.com/install.sh | sh
```

### Step 2: Pull Your First Model

**For heartbeats and simple tasks (runs on any Mac):**
```bash
ollama pull qwen2.5:3b
```
*Why Qwen 2.5 3B: Small enough to run on any Mac, smart enough for routine monitoring, memory processing, and simple tasks. $0, forever.*

**For more capable local tasks (needs 64GB RAM Mac):**
```bash
ollama pull qwen2.5-coder:32b
```

**For good tool-calling ability (recommended for OpenClaw):**
```bash
ollama pull glm-4.7-flash
```
*Why GLM-4.7-Flash: 9B parameter model with excellent tool-calling ability and 128K context window.*

### Step 3: Connect Ollama to OpenClaw
```bash
export OLLAMA_API_KEY="ollama-local"
```

To make this permanent (works after restart):
```bash
echo 'export OLLAMA_API_KEY="ollama-local"' >> ~/.zshrc
```

### Step 4: Verify the Connection
```bash
ollama list                    # Shows your downloaded models
openclaw models list           # Shows what OpenClaw can see
```
Both should show the same models.

### Step 5: Configure as Heartbeat/Fallback Model
In your `openclaw.json`, set model priority:
- Heartbeats and routine checks: local model (free)
- Email drafting and basic tasks: Claude Haiku (cheap)
- Complex reasoning and important work: Claude Sonnet/Opus (premium)

---

## Troubleshooting

| Problem | What's Happening | Solution |
|---------|-----------------|----------|
| "Rate limited" errors | Too many messages too fast | Switch to API keys, set up model fallbacks, use Venice.ai, or wait for limit reset |
| AI stops responding | Gateway crashed or connection lost | Run `openclaw doctor` then `openclaw gateway restart` |
| Telegram bot not pairing | Pairing code wasn't approved | Run `openclaw pairing approve telegram <CODE>` |
| "XCode out of date" | Mac needs updated developer tools | Update XCode from the App Store |
| High token costs | Heartbeats using expensive models | Switch heartbeats to Ollama, implement session resets, use cron schedules |
| AI taking dangerous actions | Insufficient guardrails | Enable `exec.ask: "on"`, run in Docker sandbox, limit tool access |
| Can't access from outside home | No remote access configured | Install Tailscale on both machines |
| VPS running out of memory | Not enough RAM | Set up a 4GB swap file |
| Lost configuration/memory | No backups | Restore from backup — then set up backups! |
| Port 18789 conflict | Another program using the same port | Run `sudo lsof -i :18789` to find what's using it |
| Models not showing up | Ollama not running or not connected | Make sure Ollama is running (`ollama list`), check OLLAMA_API_KEY is set |
| Browser automation failing | Virtual displays don't work right | Use a physical machine with a "dummy HDMI plug" |

### The Nuclear Option
If everything is broken:
```bash
openclaw gateway stop
openclaw doctor --fix
openclaw gateway restart
```

If still broken, check `openclaw logs --follow` for error messages and share in the community.

---

## Quick-Start Path

### Week 1: Foundation
1. **Get hardware ready** — Mac Mini M4 Pro 64GB (best), or your existing laptop (plugged in, sleep disabled), or DigitalOcean/Hetzner VPS
2. **Install OpenClaw** using the one-line installer
3. **Connect Telegram** as your first channel
4. **Use Claude Max subscription** to start ($100-200/month, simplest option)
5. **Set up daily backups** — do this before anything else
6. **Install Tailscale** for remote access if using a Mac Mini at home

### Week 2: Your First AI Employee
1. **Create first agent profile** — start with email/calendar assistant (simplest, most immediate value)
2. **Set up heartbeats** on 30-minute schedule so it proactively checks for new items
3. **Give it read-only access** to a dedicated email account (not your main personal one)
4. **Observe for a few days** before expanding any permissions — watch what it does, build trust

### Week 3: Optimise Costs
1. **Install Ollama** and pull Qwen 2.5 3B
2. **Switch heartbeats** to local model — immediate cost savings
3. **Configure session resets** so conversations don't grow infinitely expensive
4. **Set up cron jobs** for predictable tasks (email at 9 AM and 5 PM instead of checking constantly)

### Week 4: Scale to a Team
1. **Create second agent** — content writer or market researcher (whatever delivers more value)
2. **Set up agent chains** — have agent 1 automatically pass work to agent 2
3. **Create dedicated Telegram groups** per "department" (Research, Content, Operations)
4. **Consider switching to API keys** if hitting subscription rate limits regularly

### Month 2+: Advanced Operations
1. **Build custom MCP servers** for tools specific to your business
2. **Set up local vector memory system** for zero-cost long-term recall
3. **Explore multi-agent orchestration** for complex workflows
4. **Add more communication channels** (Slack for team, WhatsApp for personal)
5. **Consider Venice.ai** as LLM router if managing multiple model providers
6. **Evaluate whether you need a second machine** for security isolation or performance

---

## Resources

### Official
- **OpenClaw Official Site:** https://openclaw.ai
- **OpenClaw Documentation:** https://docs.openclaw.ai
- **OpenClaw GitHub:** https://github.com/openclaw/openclaw

### Setup Guides
- PromptLayer Installation Guide: https://blog.promptlayer.com/how-to-install-openclaw-step-by-step-guide-formerly-clawdbot-moltbot/
- Complete Mac Mini Guide: https://www.marc0.dev/en/blog/openclaw-mac-mini-the-complete-guide-to-running-your-own-ai-agent-in-2026-1770057455419
- BitLaunch Multi-Platform Guide: https://bitlaunch.io/blog/install-configure-openclaw/
- Creator Economy Tutorial: https://creatoreconomy.so/p/full-tutorial-set-up-your-247-ai-employee-clawd-molt
- Codecademy Setup Tutorial: https://www.codecademy.com/article/open-claw-tutorial-installation-to-first-chat-setup
- MacStories Review: https://www.macstories.net/stories/clawdbot-showed-me-what-the-future-of-personal-ai-assistants-looks-like/

### Skills & Extensions
- Community Skills Collection: https://github.com/VoltAgent/awesome-openclaw-skills
- Agent Swarm Workflow Skill: https://github.com/Dicklesworthstone/agent_flywheel_clawdbot_skills_and_integrations

### Tools Referenced
- Ollama (local AI models): https://ollama.com
- Tailscale (secure remote access): https://tailscale.com
- Venice.ai (LLM router): https://venice.ai
- BMAD Agent Method: https://github.com/aj-geddes/claude-code-bmad-skills
- Beads (memory management): https://github.com/steveyegge/beads

### Configuration Reference
- OpenClaw Configuration Guide: https://moltfounders.com/openclaw-configuration
- Ollama Provider Docs: https://docs.openclaw.ai/providers/ollama

---

## Glossary

| Term | What It Actually Means |
|------|----------------------|
| **API Key** | A password-like code that lets one piece of software talk to another. You get these from AI providers like Anthropic or OpenAI. |
| **Token** | A small chunk of text (~3/4 of a word). AI models charge per token processed. A single email might be ~500 tokens. |
| **RAM** | Your computer's short-term working memory. More RAM = can juggle more tasks and run bigger AI models simultaneously. Not the same as storage. |
| **Heartbeat** | A scheduled check-in where the AI wakes up and looks for new work. Like an employee who checks their inbox every 30 minutes. |
| **Cron Job** | A task scheduled to run automatically at specific times. Like setting an alarm — "check emails at 9 AM and 5 PM every weekday." |
| **SSH** | Secure Shell — a way to remotely control another computer by typing commands. Like remote desktop, but text-based. |
| **VPS** | Virtual Private Server — a computer in the cloud you rent monthly. Always on, always connected to the internet. |
| **Ollama** | Free, open-source software that runs AI models directly on your own computer. No internet needed, no per-query cost. |
| **MCP Server** | Model Context Protocol server — a plugin that connects your AI to an external service. Each MCP server gives the AI a new capability. |
| **Vector Memory** | A way to store information so AI can search by *meaning*, not just exact keywords. Find "colour of the atmosphere" when you stored "the sky is blue." |
| **Webhook** | An automatic notification sent from one system to another when something happens. "When the research agent finishes, automatically tell the content writer." |
| **Daemon** | A program that runs silently in the background, always ready. OpenClaw runs as a daemon so it's always available even when you're not using the terminal. |
| **WSL2** | Windows Subsystem for Linux — a feature that lets Windows computers run Linux software. Needed because OpenClaw is built for Mac/Linux. |
| **Headless** | Running a computer without a monitor, keyboard, or mouse attached. You control it entirely from another device over the network. |
| **Context Window** | How much text the AI can "see" and process at one time. Bigger context windows handle longer conversations but cost more tokens. |
| **Sandbox** | A restricted environment that limits what software can access. Like a playpen for programs — the AI can work inside but can't reach outside. |
| **Fallback** | A backup option that kicks in automatically when the primary option fails. "If Claude is rate-limited, automatically switch to GPT." |
| **Gateway** | The core OpenClaw service that manages connections between your AI, messaging channels, and tools. The receptionist that routes messages. |
| **Embedding** | A mathematical representation of text that captures its meaning. Used by vector memory to find related information. |
| **OAuth** | A secure way to grant an app limited access to your accounts without giving it your password. |

---

## Quick Reference Card

### Essential Commands
```bash
# Installation
curl -fsSL https://openclaw.ai/install.sh | bash

# Setup wizard
openclaw onboard

# Health check
openclaw doctor

# View logs
openclaw logs --follow

# Restart gateway
openclaw gateway restart

# List connected models
openclaw models list

# Install Ollama models
ollama pull qwen2.5:3b
ollama pull glm-4.7-flash
ollama list
```

### Essential Configuration (openclaw.json)
```json
{
  "agent": {
    "model": "anthropic/claude-sonnet-4-5",
    "heartbeat": { "every": "30m", "target": "last" }
  },
  "session": {
    "reset": { "mode": "daily", "hour": 3 }
  },
  "tools": {
    "elevated": { "ask": "on" }
  },
  "sandbox": {
    "mode": "non-main"
  }
}
```

### Daily Checklist
- [ ] Check `openclaw doctor` — all systems healthy?
- [ ] Review any flagged items from your AI employees
- [ ] Approve or deny any pending actions (if consent mode is on)
- [ ] Check backup ran successfully
- [ ] Review token/API usage for cost awareness
- [ ] Give new tasks or adjust priorities as needed

---

*Guide compiled from https://openclaw-wiki.vercel.app/ — February 2026. OpenClaw is actively developed — commands and features may evolve. Check https://docs.openclaw.ai for the latest.*

*Sources: "Built With AI - Advanced" community discussions (January–February 2026), OpenClaw official documentation, community setup guides from PromptLayer, marc0.dev, Creator Economy, BitLaunch, and Codecademy.*
