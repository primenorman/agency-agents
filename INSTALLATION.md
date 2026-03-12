# Installation Record

## Claude Code Installation

All agency agents have been installed and activated for Claude Code.

**Date:** 2026-03-12
**Installed to:** `~/.claude/agents/`
**Agent count:** 106 agents

### Installed Agent Categories

- **Design** (7 agents): Brand Guardian, Image Prompt Engineer, Inclusive Visuals Specialist, UI Designer, UX Architect, UX Researcher, Visual Storyteller, Whimsy Injector
- **Engineering** (15 agents): AI Engineer, Autonomous Optimization Architect, Backend Architect, Data Engineer, DevOps Automator, Embedded Firmware Engineer, Frontend Developer, Incident Response Commander, Mobile App Builder, Rapid Prototyper, Security Engineer, Senior Developer, Solidity Smart Contract Engineer, Technical Writer, Threat Detection Engineer, WeChat Mini Program Developer
- **Game Development** (5 agents): Audio Engineer, Designer, Level Designer, Narrative Designer, Technical Artist
- **Marketing** (17 agents): App Store Optimizer, Baidu SEO Specialist, Bilibili Content Strategist, Carousel Growth Engine, China Ecommerce Operator, Content Creator, Growth Hacker, Instagram Curator, Kuaishou Strategist, LinkedIn Content Creator, Reddit Community Builder, SEO Specialist, Social Media Strategist, TikTok Strategist, Twitter Engager, WeChat Official Account, Xiaohongshu Specialist, Zhihu Strategist
- **Paid Media** (7 agents): Auditor, Creative Strategist, Paid Social Strategist, PPC Strategist, Programmatic Buyer, Search Query Analyst, Tracking Specialist
- **Product** (4 agents): Behavioral Nudge Engine, Feedback Synthesizer, Sprint Prioritizer, Trend Researcher
- **Project Management** (6 agents): Experiment Tracker, Jira Workflow Steward, Project Shepherd, Studio Operations, Studio Producer, Senior Project Manager
- **Sales** (9 agents): Account Strategist, Coach, Data Extraction Agent, Deal Strategist, Discovery Coach, Engineer, Outbound Strategist, Pipeline Analyst, Proposal Strategist
- **Specialized** (3 agents): Cultural Intelligence Strategist, Developer Advocate, Model QA
- **Spatial Computing** (5 agents): macOS Spatial Metal Engineer, VisionOS Spatial Engineer, XR Cockpit Interaction Specialist, XR Immersive Developer, XR Interface Architect
- **Support** (6 agents): Analytics Reporter, Executive Summary Generator, Finance Tracker, Infrastructure Maintainer, Legal Compliance Checker, Support Responder
- **Testing** (8 agents): Accessibility Auditor, API Tester, Evidence Collector, Performance Benchmarker, Reality Checker, Test Results Analyzer, Tool Evaluator, Workflow Optimizer
- **Other** (14 agents): Accounts Payable Agent, Agentic Identity Trust, Agents Orchestrator, Blockchain Security Auditor, Compliance Auditor, Data Consolidation Agent, Identity Graph Operator, LSP Index Engineer, Report Distribution Agent, Terminal Integration Specialist, ZK Steward, and more

### Activation

All agents are fully activated. To use any agent in Claude Code, reference it by name in your session prompt, for example:

```
Use the Frontend Developer agent to help me build a React component.
```

Or use the `@agent-name` syntax if supported by your Claude Code version.

### Installation Method

Agents were installed by copying all `.md` files with YAML frontmatter from the following category directories directly to `~/.claude/agents/`:

```
design/ engineering/ game-development/ marketing/ paid-media/ sales/
product/ project-management/ testing/ support/ spatial-computing/ specialized/
```
