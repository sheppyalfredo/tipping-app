# Mission Control Dashboard - Clean Architecture Spec

## Overview

Mission Control provides real-time visibility and management of OpenClaw's project-isolated agent teams. Built to support event-driven, multi-agent architectures with minimal context per agent.

## Goals

1. **Real-time visibility** - Live dashboard of all agents, their models, and status
2. **Model management** - Easy switching of primary/backed up models per agent
3. **Activity logging** - Track agent tasks, conversations, and decisions
4. **System health** - Monitor fallback status and overall system health
5. **Simplicity** - Node.js-based, real-time architecture

## Architecture Principles

### 1. Project-Isolated Teams
Each project has dedicated agents:
- **TipFlow crew**: nightclub tipping app
- **Book crew**: children's book publishing  
- **Support crew**: OpenClaw infrastructure support
- **Workflow crews**: bug-fix, feature-dev, security-audit (event-driven)

### 2. Event-Driven Wake-up
Agents wake up only when work arrives, not via cron polling.

### 3. Minimal Context
Each agent loads only relevant files (147-606 bytes per agent).

### 4. Fallback Strategy
Primary model → fallback to backup if it fails. Dashboard shows current primary.

## Data Files

### `/home/fredo/.openclaw/workspace/mission-control/activity.json`
**Purpose:** Agent activity and status log
- `agents`: Dictionary of agent IDs → {status, model, emoji}
- `lastUpdated`: ISO timestamp
- `metrics`: Active agent count

**Updated by:** `sync-dashboard.sh`

### `/home/fredo/.openclaw/workspace/mission-control/fallback-status.json`
**Purpose:** System health monitoring
- `status`: "healthy" | "fallback_active" | "error"
- `lastCheck`: ISO timestamp
- `failedAgent`: ID of agent triggering fallback (if any)

**Updated by:** Cron job checking model health

### `/home/fredo/.openclaw/workspace/mission-control/crew-boards.json`
**Purpose:** Quick reference crew structure and agent IDs
- `tipflow`, `book`, `support`, `workflow` groups
- Maps crew members to roles

## Dashboard Components

### 1. Agent Status Board
- Real-time grid showing:
  - Agent ID (with emoji)
  - Current model (primary only)
  - Status badge (active/idle/error)
- Color-coded by crew
- Click to view agent details

### 2. Model Management
- Dropdown to select agent
- Primary model selector
- Fallback model selector
- Apply button with validation

### 3. System Health
- Fallback status indicator
- Last check timestamp
- Error alerts (if any agents stuck on fallback)

### 4. Activity Log (Optional)
- Recent agent actions
- Task completion summaries
- Decision tracking

## API Endpoints (Node.js Server)

```
GET    /           → Dashboard HTML
GET    /api/agents → agent list + models
GET    /api/status → system health
POST   /api/models → update model config
POST   /api/log    → log activity/message
WS     /ws         → WebSocket for real-time updates
```

### WebSocket Events
- `agents:update` - Sent when agent models change
- `status:update` - Sent when system health changes

## Scripts

### `sync-dashboard.sh`
Syncs agent models from `openclaw.json` to `activity.json`
- Reads `~/.openclaw/openclaw.json`
- Writes to `activity.json`
- Updates timestamp
- Called when models change

### `set-agent-model.sh`
Changes agent model configuration
- Usage: `./set-agent-model.sh <agent> <primary> [fallback]`
- Updates `openclaw.json`
- Triggers `sync-dashboard.sh`
- Validates model IDs

### Cron Jobs
- Every 5min: Check fallback status
- Every 10min: Update activity log
- Trigger: Model change notifications

## Tech Stack

- **Backend:** Node.js + Express + Socket.io
- **Frontend:** Vanilla JS + HTML (served by Express)
- **Real-time:** WebSockets for instant updates
- **Data:** JSON files (no database overhead)
- **Hosting:** Local HTTP server on port 9000

### Why Node.js?
- **WebSockets:** Native support for instant push updates
- **Real-time:** Changes reflect immediately (no polling delay)
- **JavaScript:** Single language for frontend and backend
- **Mature:** Express + Socket.io = battle-tested combo

## Agent Configuration

Agents are configured in `~/.openclaw/openclaw.json`:

```json
{
  "agents": {
    "defaults": {
      "model": {
        "primary": "openrouter/qwen/qwen3.5-flash-02-23",
        "fallbacks": ["minimax/MiniMax-M2.1"]
      }
    },
    "list": [
      {
        "id": "main",
        "model": "openrouter/qwen/qwen3.5-flash-02-23",
        "fallback": "minimax/MiniMax-M2.1"
      }
    ]
  }
}
```

## File Structure

```
mission-control/
├── README.md              # This documentation
├── package.json           # Node.js dependencies
├── server.js              # Express + Socket.io server
├── public/
│   ├── index.html         # Dashboard UI
│   ├── style.css          # Styles
│   └── app.js             # Frontend JS + WebSocket client
├── data/
│   ├── activity.json      # Live agent status
│   ├── fallback-status.json # System health
│   └── crew-boards.json   # Crew structure
├── scripts/
│   ├── sync-dashboard.sh  # Sync data from config
│   └── set-agent-model.sh # Change agent models
└── .env                   # Port config (default 9000)
```

## Integration Points

### OpenClaw Config
- Reads: `~/.openclaw/openclaw.json`
- Updates: Config file via script
- Triggers: Dashboard refresh on change

### Agent Workspace
- Each agent has workspace files (AGENTS.md, SOUL.md, etc.)
- Mission Control doesn't touch these directly
- Just displays model assignments

### Cron System
- Uses OpenClaw cron for health checks
- Monitors model health every 5min
- Alerts on fallback activations

## Dashboard Features

### Real-Time Updates
- Auto-refresh every 15 seconds
- WebSocket or polling (simple polling first)
- Status color changes on health changes

### Model Switching
- Dropdown for all available agents
- Primary model selector
- Fallback model selector
- Validation before saving
- Immediate feedback

### Crew Visualization
- Group agents by crew
- Color-coded by project
- Summary cards (Total: 34 agents, Qwen: 1, MiniMax: 14)

## Security

- Local only (localhost:9000)
- No authentication needed (trusted network only)
- Files are regular JSON, human-readable
- Scripts require bash permission

## Future Enhancements

1. **Agent Chat Log** - View inter-agent communications
2. **Task History** - Track completed tasks per agent
3. **Model Performance** - Track success/failure rates
4. **Crew Boards** - Visual crew management
5. **Mobile View** - Responsive dashboard
6. **Export** - Export agent configs to CSV/JSON

## Maintenance

### Regular Tasks
- Update fallback status (cron)
- Sync activity log (manual or cron)
- Verify model IDs (monthly)
- Archive old activity (quarterly)

### Troubleshooting
- Check `openclaw.json` syntax
- Verify model IDs exist
- Review Node.js logs on server
- Clear browser cache if stale

## References

- OpenClaw Documentation: `~/.openclaw/knowledge/openclaw-docs/`
- Agent Config: `~/.openclaw/openclaw.json`
- Agent Workspaces: `~/.openclaw/agents/*/workspace/`
- Node.js Server: `~/.openclaw/workspace/mission-control/`
