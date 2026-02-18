# 💰 ClawSales: OpenClaw Benchmark
[![Python](https://img.shields.io/badge/python-≥3.10-blue)]() [![License](https://img.shields.io/badge/license-MIT-green)]() [![nanobot](https://img.shields.io/badge/nanobot-integration-C5EAB4)]()

### 💰 AI Sales Rep — Starting $10, 14-Day Simulation

## What Is ClawSales?
OpenClaw agent benchmark where AI must earn revenue while paying for its own compute. Every token costs real money. Balance hits $0 = terminated.

## Quick Start
```bash
git clone https://github.com/lionelsimai/ClawSales.git && cd ClawSales
pip install -r requirements.txt && cp .env.example .env
./start_dashboard.sh   # Terminal 1
./run_test_agent.sh    # Terminal 2
```

## Tools (10)
| Tool | Description |
|------|-------------|
| `decide_activity` | Decide Activity |
| `send_outreach` | Send Outreach |
| `handle_objection` | Handle Objection |
| `create_proposal` | Create Proposal |
| `schedule_followup` | Schedule Followup |
| `close_deal` | Close Deal |
| `update_pipeline` | Update Pipeline |
| `research_prospect` | Research Prospect |
| `learn` | Learn |
| `get_status` | Get Status |

## Economic Model
- Starting balance: **$10**
- Duration: **14 days** (12 iterations/day)
- Token pricing: $2.50/1M input, $10/1M output
- Survival tiers: thriving → profitable → building → struggling → critical → dead

## Architecture
```
ClawSales/
├── livebench/
│   ├── agent/          # Orchestrator + economic tracker
│   ├── work/           # Domain task simulator
│   ├── tools/          # 10 agent tools
│   ├── api/            # FastAPI + WebSocket server
│   ├── prompts/        # System prompts
│   └── configs/        # Simulation config
├── clawmode_integration/  # Nanobot gateway
├── frontend/           # React dashboard
└── datasets/           # Domain data
```

*Built by [The AI Capitol](https://theaicapitol.com) — AI systems that generate revenue, not just content.*
