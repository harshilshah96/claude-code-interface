# Claude Code Platform

A web-based dashboard for managing, monitoring, and configuring Claude Code instances. Provides a visual interface on top of Claude Code's file-system-based configuration and CLI-driven workflow.

## Project Overview

This platform connects to local Claude Code sessions via the **Claude Agent SDK** (`@anthropic-ai/claude-agent-sdk`) and receives lifecycle events via **HTTP hooks**. It surfaces all Claude Code features in an intuitive web UI:

- **Active Sessions Dashboard**: View running sessions, status, token usage, current activity
- **Conversation Viewer**: Real-time streaming of agent conversations with tool call visualization
- **Agent Management**: Start/stop agents, view subagent trees, monitor agent teams
- **Configuration Explorer**: Browse CLAUDE.md files, settings, rules, and auto-memory across all scopes
- **Skills Browser**: List available skills with descriptions, invoke them
- **MCP Server Manager**: View configured MCP servers, status, add/remove/toggle
- **Hooks Viewer**: See configured hooks across all scopes, real-time hook event feed
- **Plugin Manager**: View installed plugins, enable/disable
- **Session History**: Browse past sessions, resume/fork
- **Plan Mode Viewer**: See saved plans

## Tech Stack

- **Runtime**: Node.js 22+ with TypeScript 5.5+
- **Monorepo**: pnpm workspaces + turborepo
- **Backend**: Express 5 + `ws` WebSocket server
- **Database**: SQLite via `better-sqlite3` + Drizzle ORM
- **Frontend**: Next.js 15 (App Router) + shadcn/ui + Tailwind CSS
- **State**: Zustand (global) + TanStack Query (server state)
- **Agent SDK**: `@anthropic-ai/claude-agent-sdk`
- **File watching**: chokidar

## Architecture

### Two Integration Patterns

1. **SDK-managed sessions**: Platform calls `query()` from the Agent SDK to create/resume/manage sessions. Full lifecycle control.
2. **Hook-observed sessions**: External Claude Code sessions (CLI, IDE) send HTTP hook events to the platform. Observe-only, with optional tool-call blocking via `PreToolUse` hook responses.

### Key Packages

```
packages/
  server/           -- Express + WebSocket server (port 3100)
  sdk-manager/      -- Wraps @anthropic-ai/claude-agent-sdk, manages sessions
  hook-receiver/    -- Express routes for Claude Code HTTP hooks
  config-reader/    -- Reads CLAUDE.md, settings, MCP configs from disk
  db/               -- SQLite schema + Drizzle ORM
  shared/           -- Shared TypeScript types
app/                -- Next.js 15 frontend (App Router)
```

### Data Flow

```
Agent SDK query() --yields SDKMessage--> sdk-manager --stores in SQLite + broadcasts via WS--> browser
Claude Code HTTP hooks --POST--> hook-receiver --stores in SQLite + broadcasts via WS--> browser
chokidar file watcher --config changes--> config-reader --broadcasts via WS--> browser
```

### WebSocket Protocol

Client sends: `subscribe`, `unsubscribe`, `send_prompt`, `create_session`, `interrupt`, `close_session`
Server sends: `sdk_message`, `hook_event`, `session_list_update`, `config_change`, `error`

## Key Claude Code Integration Points

### Agent SDK (`@anthropic-ai/claude-agent-sdk`)
- `query()` returns `AsyncGenerator<SDKMessage>` -- primary session interface
- `includePartialMessages: true` for real-time text streaming (StreamEvent messages)
- `Query` object methods: `interrupt()`, `setModel()`, `stopTask()`, `streamInput()`, `close()`
- Introspection: `mcpServerStatus()`, `supportedModels()`, `supportedAgents()`, `supportedCommands()`
- History: `listSessions()`, `getSessionMessages()`
- Session management: `resume`, `forkSession`, `sessionId` options

### HTTP Hook Events (18 lifecycle events)
SessionStart, UserPromptSubmit, PreToolUse, PermissionRequest, PostToolUse, PostToolUseFailure, Notification, SubagentStart, SubagentStop, Stop, TeammateIdle, TaskCompleted, InstructionsLoaded, ConfigChange, WorktreeCreate, WorktreeRemove, PreCompact, SessionEnd

### Configuration File Paths
| Config | Paths |
|--------|-------|
| User settings | `~/.claude/settings.json` |
| Project settings | `<project>/.claude/settings.json` |
| Local settings | `<project>/.claude/settings.local.json` |
| CLAUDE.md (user) | `~/.claude/CLAUDE.md` |
| CLAUDE.md (project) | `<project>/CLAUDE.md`, `<project>/.claude/CLAUDE.md` |
| Rules | `<project>/.claude/rules/*.md`, `~/.claude/rules/*.md` |
| MCP config | `<project>/.mcp.json`, `~/.claude.json` |
| Skills (project) | `<project>/.claude/skills/*/SKILL.md` |
| Skills (user) | `~/.claude/skills/*/SKILL.md` |
| Agents (project) | `<project>/.claude/agents/*.md` |
| Agents (user) | `~/.claude/agents/*.md` |
| Auto-memory | `~/.claude/projects/<encoded-cwd>/memory/` |
| Session transcripts | `~/.claude/projects/<encoded-cwd>/*.jsonl` |

### Session Discovery
Sessions are stored at `~/.claude/projects/<encoded-cwd>/` where `<encoded-cwd>` replaces every non-alphanumeric character in the absolute project path with `-`.

## Implementation Plan

See [PLAN.md](./PLAN.md) for the full 6-phase implementation plan covering scaffolding, session management, hook integration, configuration explorer, agent visualization, and polish.

## Development

```bash
pnpm install
pnpm dev          # starts backend (port 3100) + frontend (port 3000)
pnpm build        # production build
pnpm test         # run tests
```

## Coding Conventions

- Use TypeScript strict mode everywhere
- Use Drizzle ORM for all database operations (no raw SQL in application code)
- Use Zod for runtime validation of WebSocket messages and API inputs
- Prefer `async/await` over callbacks
- Use `ws` library for WebSocket (not socket.io) -- we need low-level control
- Frontend components go in `app/` following Next.js App Router conventions
- Shared UI components go in `components/ui/` (shadcn/ui)
- All Agent SDK interactions go through `packages/sdk-manager` -- never call the SDK directly from routes or components
