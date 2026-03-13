# The Colonel Protocol

**An AI-assisted personal productivity system powered by Claude Code and Obsidian.**

The Colonel Protocol turns Claude into your AI project manager, daily coach, and attention allocator. It's built on a simple insight: you have **one human attention thread**, and most productivity systems ignore that constraint.

Instead of a static task list, the Colonel actively manages your attention across multiple projects - surfacing starving tasks, enforcing anti-procrastination policies, tracking prediction accuracy, and challenging your decisions when they conflict with what actually matters to you.

## What You Get

- **Daily coaching** - Start each day with clear priorities, calibrated to your energy
- **Weekly planning** - Monday reviews with prediction tracking (what you planned vs what happened)
- **Anti-starvation enforcement** - Tasks that sit too long get escalated, not forgotten
- **Cross-project balancing** - No project silently starves while you hyperfocus on another
- **Decision challenging** - Claude pushes back when you're sacrificing health, joy, or relationships for short-term urgency
- **Optional health protocols** - Circadian rhythm reset and supplement tracking templates

## How It Works

The system lives in an [Obsidian](https://obsidian.md) vault with structured markdown files. Claude Code reads and writes to these files directly, acting as your project manager through natural conversation.

You talk to Claude like you'd talk to a good manager:
- "What should I work on?"
- "I finished the API refactor"
- "I'm low energy today"
- "Should I take on this new project?"

Claude responds with context from your task database, applies the protocol's rules, and updates your vault.

## Quick Start

### Prerequisites
- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) installed
- [Obsidian](https://obsidian.md) installed

### Setup

```bash
# Clone the repo
git clone https://github.com/YOUR_USERNAME/colonel-protocol.git
cd colonel-protocol

# Run the guided setup
claude
```

When you start Claude Code in this directory, it will read the `CLAUDE.md` file and walk you through a personalized setup:

1. **Get to know you** - Your projects, roles, priorities, and what matters to you beyond work
2. **Configure your vault** - Set up Obsidian with the right structure and plugins
3. **Customize the protocol** - Adjust thresholds, cadences, and policies to fit your life
4. **Optional integrations** - Notion, time tracking, health protocols

The setup takes about 15 minutes and produces a fully personalized system.

## Protocol Overview

### The Core Loop

```
Daily Start (5 min)     Weekly Planning (30 min)     Monthly Review (60 min)
     |                        |                            |
  Priorities              Cross-project               Project health
  Energy check            balance check                Pattern analysis
  Stale tasks             Prediction review            Archive/prune
  Overdue items           Goal setting                 Celebrate wins
```

### Anti-Starvation Policies

Tasks don't just sit in a list. They have escalation thresholds:

| Condition | Action |
|-----------|--------|
| Untouched 2 weeks | Flag in daily review |
| Untouched 4 weeks | Force decision: prioritize, deprioritize, or drop |
| Untouched 8 weeks | Must act this week or explicitly shelve/drop |
| Project inactive 2 weeks | Flag in weekly review |

**Dropping is valid.** It means "I'm being honest about what matters right now."

### Task Types

- **Standard tasks** - Normal priority/effort workflow
- **`[ASYNC]` tasks** - Send-and-wait tasks (emails, applications). Prioritized early because calendar time is fixed
- **`[WEEKLY]`/`[MONTHLY]` tasks** - Recurring tasks that auto-reset when completed
- **Shotgun sessions** - 25-min sprints to clear small task backlogs

### Decision Challenging

You define what matters most to you (health, relationships, purpose, joy - whatever your values are). When your decisions conflict with those values, the Colonel flags the tradeoff honestly.

## File Structure

```
colonel-protocol/
  CLAUDE.md                         # Claude's instructions + guided setup
  README.md                         # This file
  protocol/
    PROTOCOL.md                     # The core protocol specification
    circadian-protocol.md           # Optional: sleep/wake reset protocol
    health-protocol.md              # Optional: supplement tracking template
  templates/
    task.md                         # Obsidian task template
    daily-log.md                    # Daily log template
    weekly-review.md                # Weekly review template
  vault-setup/
    .obsidian/                      # Pre-configured Obsidian settings
      app.json
      community-plugins.json
      plugins/dataview/manifest.json
      plugins/dataview/data.json
```

## Philosophy

The Colonel Protocol is opinionated about a few things:

1. **Capture != Process.** New items go to Inbox. Processing happens in batch.
2. **Buffer time is mandatory.** Never plan 100% of your time. 20-30% buffer.
3. **Prediction tracking matters.** You can't improve what you don't measure.
4. **Dropping tasks is honest prioritization, not failure.**
5. **Health and relationships are infrastructure, not luxuries.** They sustain the person doing the work.
6. **Two-minute rule.** If it takes less than 2 minutes, do it now.

## Customization

The protocol is a starting point. The guided setup helps you customize:

- **Domains** - Your active projects and their priorities
- **Thresholds** - How long before tasks escalate (default: 2/4/8 weeks)
- **Cadences** - Daily, weekly, monthly review schedules
- **Values** - What matters to you, so Claude knows when to push back
- **Integrations** - Notion, time tracking, health protocols (all optional)

## Optional: Health Protocols

The repo includes templates for:

- **Circadian rhythm reset** - Evidence-based protocol for fixing sleep schedules (morning light, low-dose melatonin, evening light management)
- **Supplement tracking** - Template for tracking daily supplements with timing and dosing

These are templates, not prescriptions. Customize them with your own research or healthcare provider's guidance.

## Contributing

This started as a personal system. If you find it useful and have improvements, PRs are welcome. Keep the core philosophy: simple, opinionated, and focused on honest prioritization over productivity theater.

## License

MIT
