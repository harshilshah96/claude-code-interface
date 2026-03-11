# Claude Code Platform -- Implementation Plan

## Context

Claude Code is a powerful CLI tool with sub-agents, agent teams, skills, MCP servers, hooks, plugins, plan mode, and more -- but all configuration is file-system-based and all monitoring happens in the terminal. There is no unified visual interface to see what's running, browse configuration, or manage sessions across projects. This platform fills that gap by providing a web dashboard that connects to Claude Code via the **Agent SDK** (`@anthropic-ai/claude-agent-sdk`) for session management and **HTTP hooks** for observing external sessions.

---

## Phase 1: Project Scaffolding & Core Backend

**Goal**: Monorepo setup, SDK integration, basic WebSocket streaming, minimal conversation UI.

### Steps

1. **Initialize monorepo**
   - `pnpm init` + `pnpm-workspace.yaml` with `packages/*` and `app`
   - Add `turbo.json` for build orchestration
   - TypeScript config with strict mode, path aliases

2. **`packages/db`** -- SQLite + Drizzle ORM
   - Install `better-sqlite3`, `drizzle-orm`, `drizzle-kit`
   - Define schema: `projects`, `sessions`, `hook_events`, `config_cache` tables
   - Generate migrations, seed script for dev
   - **File**: `packages/db/src/schema.ts`

3. **`packages/shared`** -- Shared types
   - WebSocket message types (`ClientMessage`, `ServerMessage`)
   - Session status enums, config type enums
   - Zod schemas for runtime validation
   - **File**: `packages/shared/src/types.ts`

4. **`packages/sdk-manager`** -- Agent SDK wrapper
   - `SDKManager` class with `Map<string, ManagedSession>`
   - `createSession(cwd, options)` -- calls `query()` with `includePartialMessages: true`
   - `sendPrompt(sessionId, prompt)` -- uses `streamInput()` for multi-turn
   - `interrupt(sessionId)` -- calls `Query.interrupt()`
   - `closeSession(sessionId)` -- calls `Query.close()`
   - Each session's async generator is consumed in a loop that emits events
   - **Files**: `packages/sdk-manager/src/SDKManager.ts`, `packages/sdk-manager/src/ManagedSession.ts`

5. **`packages/server`** -- Express + WebSocket
   - Express app on port 3100
   - `ws` WebSocket server on same port (upgrade handler)
   - WebSocket handler: routes `subscribe`, `send_prompt`, `create_session`, `interrupt`
   - Broadcasts `sdk_message` to subscribers per session
   - REST endpoints: `GET /api/sessions`, `POST /api/sessions`, `GET /api/sessions/:id`
   - **Files**: `packages/server/src/index.ts`, `packages/server/src/ws-handler.ts`, `packages/server/src/routes/sessions.ts`

6. **Frontend: Minimal conversation viewer**
   - `npx create-next-app@latest app` with App Router, TypeScript, Tailwind
   - Install shadcn/ui, Zustand, TanStack Query
   - WebSocket provider context
   - Single page: `app/sessions/[id]/page.tsx` -- renders streamed `SDKMessage` types
   - Prompt input at bottom, messages above, real-time text deltas
   - **Files**: `app/providers/websocket.tsx`, `app/sessions/[id]/page.tsx`, `app/stores/session.ts`

### Verification
- Start backend (`pnpm dev`), open browser, create a session via UI
- Type a prompt, see streaming response with real-time text deltas
- Interrupt mid-response, see it stop

---

## Phase 2: Session Management & History

**Goal**: Full session lifecycle, multi-project support, session history browsing.

### Steps

1. **Session registry in SDK Manager**
   - `listSessions(dir?)` -- delegates to Agent SDK's `listSessions()`
   - `getSessionMessages(sessionId, dir?)` -- delegates to `getSessionMessages()`
   - `resumeSession(sessionId, cwd)` -- calls `query()` with `resume: sessionId`
   - Track session metadata (model, status, cost, turns) from `SDKResultMessage`
   - **File**: `packages/sdk-manager/src/SessionRegistry.ts`

2. **Project registration**
   - REST: `POST /api/projects` (register directory), `GET /api/projects`
   - Validate directory exists and is a git repo (or has `.claude/` directory)
   - Scan `~/.claude/projects/<encoded-cwd>/` for existing sessions
   - Store in `projects` table
   - **File**: `packages/server/src/routes/projects.ts`

3. **Active sessions dashboard**
   - `app/sessions/page.tsx` -- grid of session cards
   - Each card: session name, model, status badge, token count, last message preview
   - Click to open conversation viewer
   - "New Session" button with project selector and model picker
   - **File**: `app/sessions/page.tsx`, `app/components/session-card.tsx`

4. **Session history page**
   - `app/history/page.tsx` -- table of past sessions with search, pagination
   - Filter by project, date range, model
   - Resume and fork buttons per session
   - Click to view read-only transcript
   - **File**: `app/history/page.tsx`

5. **Sidebar navigation**
   - Global layout with sidebar: Dashboard, Sessions, History, Projects, Settings
   - Project selector in sidebar header
   - **File**: `app/layout.tsx`, `app/components/sidebar.tsx`

### Verification
- Register a project, see its past sessions in history
- Resume a past session, continue the conversation
- Fork a session, verify new session ID

---

## Phase 3: Hook Integration & External Session Monitoring

**Goal**: Receive lifecycle events from external Claude Code sessions, display real-time activity feed.

### Steps

1. **`packages/hook-receiver`** -- Express routes
   - `POST /api/hooks/:eventName` -- receives all 18 hook event types
   - Parse JSON body (contains `session_id`, `cwd`, `hook_event_name`, `tool_name`, `tool_input`, etc.)
   - Upsert session in DB (source: `hook`) on `SessionStart`
   - Store event in `hook_events` table
   - Broadcast via WebSocket
   - For `PreToolUse`: optionally return `{ permissionDecision: "deny" }` based on dashboard rules
   - **Files**: `packages/hook-receiver/src/routes.ts`, `packages/hook-receiver/src/event-processor.ts`

2. **Setup wizard**
   - `app/settings/hooks-setup/page.tsx`
   - Generate JSON snippet for user to add to `~/.claude/settings.json`
   - Covers: SessionStart, PreToolUse, PostToolUse, Stop, SessionEnd, SubagentStart, SubagentStop, Notification
   - "Copy to clipboard" button
   - Verify connectivity: test endpoint that confirms hooks are reaching the platform

3. **Hook event feed component**
   - `app/components/hook-event-feed.tsx` -- real-time scrolling feed
   - Filter by event type, session, project
   - Each event expandable to show full JSON payload
   - Color-coded by event type (green=success, yellow=permission, red=blocked)
   - Integrated into session detail page as a tab alongside conversation

4. **External session cards on dashboard**
   - Sessions discovered via hooks appear on the dashboard with a "hook-observed" badge
   - Show tool calls in progress, subagent spawns, session status
   - Limited interaction (can't send prompts, but can view activity)

### Verification
- Add HTTP hooks to `~/.claude/settings.json` pointing to `http://localhost:3100/api/hooks`
- Start a Claude Code CLI session, see it appear on the dashboard
- Run a tool, see `PreToolUse` and `PostToolUse` events in the feed
- Spawn a subagent, see `SubagentStart`/`SubagentStop` events

---

## Phase 4: Configuration Explorer

**Goal**: Read and display all Claude Code configuration files with live updates.

### Steps

1. **`packages/config-reader`** -- Filesystem reader + watcher
   - Read functions for each config type:
     - `readClaudeMd(projectPath)` -- reads from all scopes (user, project, managed)
     - `readSettings(projectPath)` -- reads and merges settings from all scopes
     - `readRules(projectPath)` -- reads `.claude/rules/*.md` with frontmatter parsing
     - `readMcpConfig(projectPath)` -- reads `.mcp.json` and MCP entries from `~/.claude.json`
     - `readSkills(projectPath)` -- reads `.claude/skills/*/SKILL.md` and `~/.claude/skills/*/SKILL.md`, parses YAML frontmatter
     - `readAgents(projectPath)` -- reads `.claude/agents/*.md` and `~/.claude/agents/*.md`, parses YAML frontmatter
     - `readAutoMemory(projectPath)` -- reads `~/.claude/projects/<encoded-cwd>/memory/`
   - Watch all paths with chokidar, emit change events
   - **Files**: `packages/config-reader/src/index.ts`, `packages/config-reader/src/watchers.ts`, `packages/config-reader/src/parsers.ts`

2. **REST endpoints for config**
   - `GET /api/projects/:id/config/claude-md` -- returns all CLAUDE.md files with scope labels
   - `GET /api/projects/:id/config/settings` -- merged settings with precedence indicators
   - `GET /api/projects/:id/config/rules` -- all rule files with path scope info
   - `GET /api/projects/:id/config/mcp` -- MCP server list with scope
   - `GET /api/projects/:id/config/skills` -- skills with metadata
   - `GET /api/projects/:id/config/agents` -- agent definitions with metadata
   - `GET /api/projects/:id/config/hooks` -- configured hooks across all scopes
   - `GET /api/projects/:id/config/memory` -- auto-memory files
   - **File**: `packages/server/src/routes/config.ts`

3. **Configuration Explorer UI**
   - `app/projects/[id]/config/page.tsx` -- tabbed interface
   - **CLAUDE.md tab**: Cards for each scope (User, Project, Managed), rendered as markdown, edit button opens in-browser editor
   - **Settings tab**: JSON tree viewer with search, shows which scope each setting comes from, highlights overrides
   - **Rules tab**: List of rule files with path-scope badges, rendered markdown content
   - **Memory tab**: MEMORY.md + topic files, rendered as markdown

4. **Skills browser**
   - `app/projects/[id]/skills/page.tsx`
   - Card grid: skill name, description, source (project/user/plugin), invocation control (user-invocable, model-invocable)
   - Click to expand: full SKILL.md content, frontmatter fields, supporting files
   - "Invoke" button that sends `/skill-name` as a prompt to an active session

5. **MCP Server manager**
   - `app/projects/[id]/mcp/page.tsx`
   - Table: server name, transport type, scope, status (from `Query.mcpServerStatus()`)
   - Status badges: connected (green), failed (red), disabled (gray)
   - Actions: reconnect, toggle enable/disable (via `Query.toggleMcpServer()`)
   - Tool listing per server (expandable row showing available tools)

6. **Hooks viewer**
   - `app/projects/[id]/hooks/page.tsx`
   - Table grouped by event type, showing configured hooks across all scopes
   - For each hook: type (command/http/prompt/agent), matcher pattern, source scope

### Verification
- Register a project, navigate to config explorer
- See all CLAUDE.md files from different scopes
- Modify a settings file externally, see it update live in the UI
- View skills with correct metadata from frontmatter
- Check MCP server status matches `claude mcp list` output

---

## Phase 5: Agent Management & Visualization

**Goal**: Subagent tree visualization, agent team monitoring, new agent creation.

### Steps

1. **Agent tree view**
   - `app/components/agent-tree.tsx`
   - Build tree from `SubagentStart`/`SubagentStop` hook events + `parent_tool_use_id` from SDK messages
   - Each node: agent name/type, status, model, duration, token usage
   - Expand node to see that agent's conversation
   - Visual: tree layout with connecting lines, status-colored nodes

2. **Start new agent from UI**
   - Modal: select agent definition (from config reader), set model, cwd, custom prompt
   - Creates session via SDK Manager with `agents` option
   - Appears in dashboard immediately

3. **Agent team monitoring** (if `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`)
   - Detect team sessions from hook events or SDK introspection
   - Show team lead + teammates as a visual graph
   - Display shared task list with status (pending/in-progress/completed)
   - Show inter-teammate messages (mailbox activity)

4. **Cost & usage dashboard**
   - `app/components/usage-dashboard.tsx`
   - Per-session: cost, tokens (input/output/cache), turns, duration
   - Aggregate: daily/weekly cost chart, model usage breakdown
   - Data from `SDKResultMessage` (SDK sessions) and hook event payloads

5. **Plan mode viewer**
   - Detect plan-mode sessions (`permissionMode: 'plan'`)
   - Show plan files from `plansDirectory` setting
   - Rendered as markdown with edit capability

### Verification
- Start a session that spawns subagents, see the agent tree build in real-time
- Start a new agent from the UI, verify it runs correctly
- Check cost tracking matches `SDKResultMessage` values

---

## Phase 6: Polish & Developer Experience

**Goal**: Production-ready UI, error handling, documentation.

### Steps

1. **Error handling & reconnection**
   - WebSocket auto-reconnect with exponential backoff
   - Toast notifications for errors (session failures, hook receiver issues)
   - Graceful degradation when SDK Manager loses a session

2. **Dark mode & theming**
   - Toggle via shadcn/ui theme provider
   - Respect system preference

3. **Responsive layout**
   - Sidebar collapses on mobile
   - Session cards stack vertically
   - Conversation viewer full-width on small screens

4. **Keyboard shortcuts**
   - `Cmd+K` -- quick session search
   - `Cmd+N` -- new session
   - `Cmd+Enter` -- send prompt
   - `Escape` -- interrupt current session

5. **Dev tooling**
   - ESLint + Prettier config
   - Vitest for unit tests (sdk-manager, config-reader, hook-receiver)
   - Playwright for E2E tests (create session, send prompt, see response)

---

## Critical Files Summary

| File | Purpose |
|------|---------|
| `packages/sdk-manager/src/SDKManager.ts` | Core: wraps Agent SDK `query()`, manages session lifecycle |
| `packages/sdk-manager/src/ManagedSession.ts` | Wraps a single `Query` object with state tracking |
| `packages/server/src/index.ts` | Express + WebSocket server entry point |
| `packages/server/src/ws-handler.ts` | WebSocket message routing and session subscription |
| `packages/hook-receiver/src/routes.ts` | HTTP hook endpoints for all 18 lifecycle events |
| `packages/config-reader/src/index.ts` | Reads all Claude Code config files from disk |
| `packages/config-reader/src/watchers.ts` | chokidar file watchers for live config updates |
| `packages/db/src/schema.ts` | SQLite schema (projects, sessions, hook_events, config_cache) |
| `packages/shared/src/types.ts` | Shared TypeScript types + Zod schemas |
| `app/layout.tsx` | Root layout with sidebar navigation |
| `app/sessions/page.tsx` | Active sessions dashboard |
| `app/sessions/[id]/page.tsx` | Conversation viewer with real-time streaming |
| `app/history/page.tsx` | Session history browser |
| `app/projects/[id]/config/page.tsx` | Configuration explorer (tabbed) |
| `app/projects/[id]/skills/page.tsx` | Skills browser |
| `app/projects/[id]/mcp/page.tsx` | MCP server manager |

## Key Reusable Patterns

- **Agent SDK `query()` with `includePartialMessages: true`** for all session streaming
- **`Query` object introspection methods** (`mcpServerStatus()`, `supportedModels()`, `supportedAgents()`, `supportedCommands()`) for populating UI panels
- **`listSessions()` / `getSessionMessages()`** for session history
- **HTTP hooks** for observing external sessions without requiring SDK control
- **YAML frontmatter parsing** (via `gray-matter`) for skills and agent definitions
- **Encoded-cwd** (`path.replace(/[^a-zA-Z0-9]/g, '-')`) for locating session files on disk
