# mymux -- Technical Specification

This document contains every implementation detail required to build mymux from scratch. It is written for an AI agent using speckit to one-shot implement the entire application. Every gotcha discovered during development is marked with **CRITICAL**.

---

## 1. System Architecture

### 1.1 Process Model

```
mymux server (Node.js process)
  |
  +-- Express HTTP server (serves web UI + REST API)
  |
  +-- WebSocket server (ws) — one connection per active terminal in the browser
  |     |
  |     +-- node-pty instance (attached to tmux session PTY)
  |           |
  |           +-- tmux session: "mymux-<worktree-name>"
  |                 |
  |                 +-- claude <flags>  (or user shell for shell panels)
  |                       |
  |                       +-- mymux-mcp-server.mjs (Node.js, spawned by claude as MCP subprocess)
  |                             |
  |                             +-- UDS connection --> /tmp/mymux-ipc.sock
  |
  +-- IPCServer (Node.js net.createServer on /tmp/mymux-ipc.sock)
  |     |
  |     +-- Per-client NDJSON stream (MCP server connections)
  |
  +-- SessionManager (tracks active terminals, tmux sessions, node-pty instances)
  +-- SQLiteStore (better-sqlite3 at ~/.mymux/mymux.db)
  +-- GitStatusChecker (setInterval, polls every 10s)
  +-- NotificationBroadcaster (pushes events to browser via WebSocket)
```

### 1.2 Data Flow: Claude --> App --> Browser

```
Claude Code
  --> stdio --> MCP Server (Node.js subprocess)
    --> UDS (NDJSON) --> IPCServer
      --> IPCMessageHandler
        --> SQLiteStore (persist activity log, title changes)
        --> NotificationBroadcaster --> WebSocket --> Browser
        --> SessionManager (working directory updates)
```

### 1.3 Data Flow: Browser --> App --> tmux

```
Browser (xterm.js keypress)
  --> WebSocket --> mymux server
    --> node-pty.write() --> tmux PTY
      --> claude (stdin)
```

### 1.4 Data Flow: tmux --> App --> Browser

```
tmux PTY output
  --> node-pty 'data' event --> mymux server
    --> PTYOutputMonitor (status detection, ring buffer)
    --> WebSocket --> Browser (xterm.js renders)
```

### 1.5 Component List

| Component | Role |
|-----------|------|
| `server/index.ts` | Entry point, creates Express app, WebSocket server, wires everything |
| `server/http-routes.ts` | REST API routes for tracks, terminals, CRUD operations |
| `server/websocket-handler.ts` | Handles WebSocket connections, relays PTY I/O to browser |
| `server/session-manager.ts` | Spawns/restarts/removes tmux sessions, manages node-pty instances |
| `server/sqlite-store.ts` | better-sqlite3 wrapper, migrations, CRUD operations |
| `server/pty-output-monitor.ts` | Ring buffer, timer, ANSI stripping, state machine |
| `server/ipc-server.ts` | Unix domain socket server for MCP communication |
| `server/ipc-message-handler.ts` | Routes IPC messages to appropriate handlers |
| `server/claude-command-builder.ts` | Builds tmux + claude CLI commands + environment variables |
| `server/mcp-config-generator.ts` | Writes per-terminal MCP config JSON files |
| `server/git-status-checker.ts` | Polls git status for terminals with known working dirs |
| `server/notification-broadcaster.ts` | Pushes status changes and notifications to browser via WebSocket |
| `server/tmux-manager.ts` | Wrapper around tmux CLI commands (create, attach, list, kill sessions) |
| `server/ring-buffer.ts` | Fixed-capacity circular byte buffer |
| `server/ansi-stripper.ts` | Regex-based ANSI escape sequence removal |
| `server/string-utils.ts` | `toKebabCase()` and shell escaping utilities |
| `client/index.html` | Main HTML page, loads JS and CSS |
| `client/app.ts` | Main client app, manages xterm.js instances and WebSocket connections |
| `client/sidebar.ts` | Sidebar tree view component |
| `client/terminal-area.ts` | Terminal container, shell panel, activity panel |
| `client/status-dot.ts` | CSS/JS status indicator component |
| `client/new-track-modal.ts` | Modal form for creating a new work track |
| `client/user-input-modal.ts` | Modal dialog for `request_user_input` responses |

---

## 2. Terminal Rendering Layer

### 2.1 xterm.js Integration (Client Side)

xterm.js is loaded in the browser. Install via npm and bundle with esbuild:

```bash
npm install xterm @xterm/addon-fit @xterm/addon-web-links
```

Create a terminal instance:

```typescript
import { Terminal } from 'xterm';
import { FitAddon } from '@xterm/addon-fit';
import { WebLinksAddon } from '@xterm/addon-web-links';

const terminal = new Terminal({
  cursorBlink: true,
  fontSize: 13,
  fontFamily: "'SF Mono', 'Menlo', 'Monaco', 'Courier New', monospace",
  theme: {
    background: '#1e1e1e',
    foreground: '#d4d4d4',
  },
  scrollback: 10000,
});

const fitAddon = new FitAddon();
terminal.loadAddon(fitAddon);
terminal.loadAddon(new WebLinksAddon());

terminal.open(containerElement);
fitAddon.fit();
```

**CRITICAL**: Call `fitAddon.fit()` after the container element is visible and has dimensions. Calling it on a hidden or zero-size element produces cols=0 rows=0, which breaks tmux.

### 2.2 WebSocket Connection (Client Side)

Each terminal connects to the server via WebSocket:

```typescript
const ws = new WebSocket(`ws://${location.host}/terminals/${terminalId}`);

// Server --> Browser: terminal output
ws.onmessage = (event) => {
  terminal.write(event.data);
};

// Browser --> Server: user input
terminal.onData((data) => {
  ws.send(JSON.stringify({ type: 'input', data }));
});

// Browser --> Server: resize
terminal.onResize(({ cols, rows }) => {
  ws.send(JSON.stringify({ type: 'resize', cols, rows }));
});
```

### 2.3 WebSocket Handler (Server Side)

```typescript
import { WebSocketServer } from 'ws';
import { IPty } from 'node-pty';

wss.on('connection', (ws, req) => {
  const terminalId = extractTerminalId(req.url); // e.g., /terminals/<id>
  const pty = sessionManager.getPty(terminalId);

  if (!pty) {
    ws.close(4004, 'Terminal not found');
    return;
  }

  // tmux --> Browser
  pty.onData((data: string) => {
    if (ws.readyState === WebSocket.OPEN) {
      ws.send(data);
    }
  });

  // Browser --> tmux
  ws.on('message', (msg: string) => {
    const parsed = JSON.parse(msg);
    if (parsed.type === 'input') {
      pty.write(parsed.data);
    } else if (parsed.type === 'resize') {
      pty.resize(parsed.cols, parsed.rows);
    }
  });

  ws.on('close', () => {
    // Do NOT kill the tmux session — it continues running
    // Just detach the PTY relay
  });
});
```

### 2.4 node-pty Attachment to tmux

**CRITICAL**: We do NOT use `node-pty` to spawn claude directly. We use it to attach to an existing tmux session. The tmux session is created separately via `child_process.execSync`.

```typescript
import * as pty from 'node-pty';

function attachToTmuxSession(sessionName: string, cols: number, rows: number): IPty {
  const ptyProcess = pty.spawn('tmux', ['attach-session', '-t', sessionName], {
    name: 'xterm-256color',
    cols,
    rows,
    cwd: process.env.HOME,
    env: {
      ...process.env,
      TERM: 'xterm-256color',
      COLORTERM: 'truecolor',
    },
  });
  return ptyProcess;
}
```

### 2.5 Terminal Resize Flow

```
Browser: xterm.js onResize({cols, rows})
  --> WebSocket message: {type: "resize", cols, rows}
    --> Server: pty.resize(cols, rows)
      --> tmux receives SIGWINCH, adjusts pane size
```

**CRITICAL**: Always send an initial resize after attaching to the tmux session. The tmux session may have been created with default dimensions that don't match the browser terminal.

---

## 3. tmux Management

### 3.1 tmux Session Naming

All mymux-managed tmux sessions use the prefix `mymux-`:
- Claude terminals: `mymux-<worktree-name>` (e.g., `mymux-auth-refactor`)
- Shell terminals: `mymux-shell-<terminal-id>-<index>` (e.g., `mymux-shell-abc123-1`)

### 3.2 Creating a tmux Session

```typescript
import { execSync } from 'child_process';

function createTmuxSession(sessionName: string, command: string, env: Record<string, string>): void {
  // Build env string for tmux
  const envPrefix = Object.entries(env)
    .map(([k, v]) => `${k}=${shellEscape(v)}`)
    .join(' ');

  const fullCommand = `${envPrefix} ${command}`;

  execSync(
    `tmux new-session -d -s ${shellEscape(sessionName)} -x 120 -y 30 ${shellEscape(fullCommand)}`,
    { stdio: 'ignore' }
  );
}
```

**CRITICAL**: Use `-x` and `-y` flags to set initial tmux window size. Without them, tmux defaults to 80x24, which may not match the browser terminal and causes display issues until the first resize.

### 3.3 Listing tmux Sessions

```typescript
function listTmuxSessions(): string[] {
  try {
    const output = execSync('tmux list-sessions -F "#{session_name}"', {
      encoding: 'utf8',
      stdio: ['pipe', 'pipe', 'pipe'],
    });
    return output.trim().split('\n').filter(Boolean);
  } catch {
    // tmux returns error if no sessions exist
    return [];
  }
}
```

### 3.4 Killing a tmux Session

```typescript
function killTmuxSession(sessionName: string): void {
  try {
    execSync(`tmux kill-session -t ${shellEscape(sessionName)}`, { stdio: 'ignore' });
  } catch {
    // Session may already be dead
  }
}
```

### 3.5 Session Reconciliation on Startup

On server start, reconcile database state with actual tmux sessions:

```typescript
function reconcileSessions(): void {
  const liveTmuxSessions = new Set(listTmuxSessions());
  const dbTerminals = sqliteStore.getAllLiveTerminals();

  for (const terminal of dbTerminals) {
    const tmuxName = `mymux-${terminal.worktreeName}`;
    if (liveTmuxSessions.has(tmuxName)) {
      // tmux session still alive — re-attach
      const ptyInstance = attachToTmuxSession(tmuxName, 120, 30);
      sessionManager.registerPty(terminal.id, ptyInstance);
    } else {
      // tmux session gone — mark as suspended
      sqliteStore.updateTerminalStatus(terminal.id, 'suspended');
    }
  }
}
```

---

## 4. Data Layer

### 4.1 SQLite Schema

5 tables across 3 migrations:

#### Migration 001: Base Schema

```sql
CREATE TABLE work_tracks (
    id          TEXT PRIMARY KEY,
    name        TEXT NOT NULL,
    repoPath    TEXT NOT NULL,
    branch      TEXT NOT NULL,
    contextNotes TEXT DEFAULT '',
    status      TEXT NOT NULL DEFAULT 'active',
    createdAt   TEXT NOT NULL,
    updatedAt   TEXT NOT NULL
);

CREATE TABLE terminals (
    id              TEXT PRIMARY KEY,
    trackId         TEXT NOT NULL REFERENCES work_tracks(id) ON DELETE CASCADE,
    name            TEXT NOT NULL,
    runtimeStatus   TEXT NOT NULL DEFAULT 'live',
    createdAt       TEXT NOT NULL,
    lastAccessedAt  TEXT
);
CREATE INDEX idx_terminals_track ON terminals(trackId);
CREATE INDEX idx_terminals_status ON terminals(runtimeStatus);

CREATE TABLE reference_files (
    id          TEXT PRIMARY KEY,
    trackId     TEXT NOT NULL REFERENCES work_tracks(id) ON DELETE CASCADE,
    filePath    TEXT NOT NULL,
    description TEXT DEFAULT '',
    sortOrder   INTEGER NOT NULL DEFAULT 0
);

CREATE TABLE activity_log (
    id          TEXT PRIMARY KEY,
    terminalId  TEXT NOT NULL REFERENCES terminals(id) ON DELETE CASCADE,
    message     TEXT NOT NULL,
    createdAt   TEXT NOT NULL
);
CREATE INDEX idx_activity_log_terminal ON activity_log(terminalId);
```

#### Migration 002: Track Keywords

```sql
CREATE TABLE track_keywords (
    id       TEXT PRIMARY KEY,
    trackId  TEXT NOT NULL REFERENCES work_tracks(id) ON DELETE CASCADE,
    keyword  TEXT NOT NULL
);
```

#### Migration 003: Worktree Name

```sql
ALTER TABLE terminals ADD COLUMN worktreeName TEXT NOT NULL DEFAULT '';
```

### 4.2 better-sqlite3 Configuration

```typescript
import Database from 'better-sqlite3';
import path from 'path';
import fs from 'fs';
import os from 'os';

const dbDir = path.join(os.homedir(), '.mymux');
fs.mkdirSync(dbDir, { recursive: true });
const dbPath = path.join(dbDir, 'mymux.db');

const db = new Database(dbPath);
db.pragma('journal_mode = WAL');
db.pragma('foreign_keys = ON');
```

**CRITICAL**: Enable `foreign_keys` pragma. SQLite has foreign keys disabled by default. Without this, CASCADE DELETE on tracks won't delete child terminals.

### 4.3 Migration Runner

```typescript
const MIGRATIONS: Array<{ id: string; sql: string }> = [
  { id: '001_baseSchema', sql: `/* ... */` },
  { id: '002_trackKeywords', sql: `/* ... */` },
  { id: '003_worktreeName', sql: `/* ... */` },
];

function runMigrations(db: Database.Database): void {
  db.exec(`CREATE TABLE IF NOT EXISTS migrations (
    id TEXT PRIMARY KEY,
    appliedAt TEXT NOT NULL
  )`);

  const applied = new Set(
    db.prepare('SELECT id FROM migrations').all().map((r: any) => r.id)
  );

  for (const migration of MIGRATIONS) {
    if (!applied.has(migration.id)) {
      db.transaction(() => {
        db.exec(migration.sql);
        db.prepare('INSERT INTO migrations (id, appliedAt) VALUES (?, ?)').run(
          migration.id,
          new Date().toISOString()
        );
      })();
    }
  }
}
```

### 4.4 Models (TypeScript Interfaces)

```typescript
interface WorkTrack {
  id: string;          // UUID
  name: string;
  repoPath: string;
  branch: string;
  contextNotes: string;
  status: 'active' | 'archived';
  createdAt: string;   // ISO 8601
  updatedAt: string;
}

interface Terminal {
  id: string;
  trackId: string;
  name: string;
  worktreeName: string;        // Derived from name via toKebabCase()
  runtimeStatus: 'live' | 'suspended' | 'completed';
  createdAt: string;
  lastAccessedAt: string | null;
}

interface ActivityLogEntry {
  id: string;
  terminalId: string;
  message: string;
  createdAt: string;
}

interface ReferenceFile {
  id: string;
  trackId: string;
  filePath: string;
  description: string;
  sortOrder: number;
}

interface TrackKeyword {
  id: string;
  trackId: string;
  keyword: string;
}
```

### 4.5 Enums

```typescript
type DisplayStatus = 'active' | 'thinking' | 'waiting' | 'suspended' | 'completed';
type RuntimeStatus = 'live' | 'suspended' | 'completed';
type TrackStatus = 'active' | 'archived';
```

### 4.6 Reactive Updates via WebSocket

The server pushes state changes to the browser via WebSocket (real-time reactivity):

```typescript
// Server broadcasts state changes to all connected browser clients
function broadcastStateChange(event: {
  type: 'sidebar_update' | 'activity_update' | 'status_change' | 'git_status_update';
  payload: any;
}): void {
  const message = JSON.stringify(event);
  for (const client of browserClients) {
    if (client.readyState === WebSocket.OPEN) {
      client.send(message);
    }
  }
}
```

The browser listens on a dedicated control WebSocket (`ws://host/control`) for state updates and re-renders the sidebar, activity panel, etc.

### 4.7 Startup Reconciliation

On app launch, mark all previously-live terminals as suspended (unless their tmux session is still running):

```typescript
function markOrphanedTerminalsAsSuspended(): void {
  const liveSessions = new Set(listTmuxSessions());
  const liveTerminals = db.prepare(
    "SELECT id, worktreeName FROM terminals WHERE runtimeStatus = 'live'"
  ).all() as Terminal[];

  for (const terminal of liveTerminals) {
    const tmuxName = `mymux-${terminal.worktreeName}`;
    if (!liveSessions.has(tmuxName)) {
      db.prepare("UPDATE terminals SET runtimeStatus = 'suspended' WHERE id = ?").run(terminal.id);
    }
  }
}
```

---

## 5. IPC System

### 5.1 Socket Implementation

The IPC server uses Node.js `net.createServer` to listen on a Unix domain socket. This receives connections from the MCP server subprocesses running inside each Claude Code session.

### 5.2 Socket Path and Permissions

```
/tmp/mymux-ipc.sock
```

Permissions: `fs.chmodSync(socketPath, 0o600)` -- owner read/write only.

Always `fs.unlinkSync(socketPath)` before `server.listen()` to remove stale socket files from previous runs (wrapped in try/catch).

### 5.3 Server Setup (Complete Code)

```typescript
import net from 'net';
import fs from 'fs';

class IPCServer {
  private server: net.Server | null = null;
  private socketPath = '/tmp/mymux-ipc.sock';
  private connections = new Map<string, net.Socket>();  // terminalId -> socket
  private buffers = new Map<net.Socket, string>();       // per-client read buffer
  public onMessage: ((terminalId: string, msg: Record<string, any>) => Record<string, any> | null) | null = null;

  start(): void {
    try { fs.unlinkSync(this.socketPath); } catch {}

    this.server = net.createServer((socket) => {
      this.buffers.set(socket, '');
      this.handleClient(socket);
    });

    this.server.listen(this.socketPath, () => {
      fs.chmodSync(this.socketPath, 0o600);
    });
  }

  stop(): void {
    for (const socket of this.connections.values()) {
      socket.destroy();
    }
    this.connections.clear();
    this.buffers.clear();
    this.server?.close();
    try { fs.unlinkSync(this.socketPath); } catch {}
  }

  private handleClient(socket: net.Socket): void {
    let terminalId: string | null = null;

    socket.on('data', (chunk) => {
      let buffer = (this.buffers.get(socket) || '') + chunk.toString();

      while (true) {
        const newlineIndex = buffer.indexOf('\n');
        if (newlineIndex === -1) break;

        const line = buffer.substring(0, newlineIndex);
        buffer = buffer.substring(newlineIndex + 1);

        if (line.trim()) {
          const msg = JSON.parse(line);

          if (msg.type === 'hello') {
            terminalId = msg.terminal_id;
            // Only register if no existing MCP connection
            if (!this.connections.has(terminalId)) {
              this.connections.set(terminalId, socket);
            }
            this.writeJSON(socket, { type: 'hello_ack', status: 'ok' });
          } else if (terminalId && this.onMessage) {
            const response = this.onMessage(terminalId, msg);
            if (response) {
              this.writeJSON(socket, response);
            }
          }
        }
      }

      this.buffers.set(socket, buffer);
    });

    socket.on('close', () => {
      this.buffers.delete(socket);
      if (terminalId) {
        // Only remove if this is the registered socket
        if (this.connections.get(terminalId) === socket) {
          this.connections.delete(terminalId);
        }
      }
    });

    socket.on('error', () => {
      socket.destroy();
    });
  }

  sendResponse(terminalId: string, message: Record<string, any>): void {
    const socket = this.connections.get(terminalId);
    if (socket) {
      this.writeJSON(socket, message);
    }
  }

  private writeJSON(socket: net.Socket, obj: Record<string, any>): void {
    socket.write(JSON.stringify(obj) + '\n');
  }
}
```

### 5.4 NDJSON Protocol

All messages are newline-delimited JSON (one JSON object per line, terminated by `\n`).

#### Handshake

Client sends:
```json
{"type":"hello","terminal_id":"<uuid>","version":1}
```

Server responds:
```json
{"type":"hello_ack","status":"ok"}
```

**CRITICAL**: The `hello` message associates a client socket with a terminal ID. Do NOT overwrite an existing MCP server connection with a hook's ephemeral connection:

```typescript
if (!this.connections.has(terminalId)) {
  this.connections.set(terminalId, socket);
}
```

#### Request/Response Pattern

All post-handshake messages include a `req_id` for correlation:

Client sends:
```json
{"type":"log_activity","message":"Completed auth refactor","req_id":"r1","terminal_id":"abc-123"}
```

Server responds:
```json
{"type":"ack","req_id":"r1","status":"ok"}
```

#### Message Types

| type | Direction | Fields | Response |
|------|-----------|--------|----------|
| `hello` | client->server | `terminal_id`, `version` | `hello_ack` |
| `log_activity` | client->server | `message`, `req_id` | `ack` |
| `set_terminal_title` | client->server | `title`, `req_id` | `ack` |
| `set_working_directory` | client->server | `path`, `req_id` | `ack` |
| `notify_user` | client->server | `message`, `urgency`, `req_id` | `ack` |
| `request_user_input` | client->server | `question`, `options?`, `req_id` | `user_input_response` (async) |

#### Async Response for request_user_input

The `request_user_input` handler does NOT return a synchronous response. Instead, it broadcasts a `user_input_request` event to the browser via WebSocket. When the user responds in the browser, the browser sends the answer back via WebSocket, and the server calls `ipcServer.sendResponse(terminalId, message)`.

Response format:
```json
{"type":"user_input_response","req_id":"r5","answer":"Yes, proceed"}
```

Or on timeout:
```json
{"type":"user_input_response","req_id":"r5","error":"timeout","message":"User did not respond within 5 minutes"}
```

### 5.5 Timeout for request_user_input

```typescript
const pendingInputRequests = new Map<string, NodeJS.Timeout>();

function handleUserInputRequest(terminalId: string, msg: any): void {
  const reqId = msg.req_id;

  // Set 5-minute timeout
  const timeout = setTimeout(() => {
    pendingInputRequests.delete(reqId);
    ipcServer.sendResponse(terminalId, {
      type: 'user_input_response',
      req_id: reqId,
      error: 'timeout',
      message: 'User did not respond within 5 minutes',
    });
  }, 5 * 60 * 1000);

  pendingInputRequests.set(reqId, timeout);

  // Broadcast to browser
  broadcastStateChange({
    type: 'user_input_request',
    payload: { terminalId, question: msg.question, options: msg.options, reqId },
  });
}
```

---

## 6. MCP Server

### 6.1 Technology

TypeScript, compiled with esbuild into a single `.mjs` file.

**CRITICAL**: Must use `--format=esm` because the MCP SDK uses top-level `await`. CommonJS (`--format=cjs`) will fail with a syntax error at the `await server.connect(transport)` line.

### 6.2 Build Command

```bash
cd mcp-server && npx esbuild src/index.ts --bundle --platform=node --target=node20 --format=esm --outfile=../resources/mymux-mcp-server.mjs
```

Output file: `resources/mymux-mcp-server.mjs`

### 6.3 package.json

```json
{
  "name": "mymux-mcp-server",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "build": "esbuild src/index.ts --bundle --platform=node --target=node20 --format=esm --outfile=../resources/mymux-mcp-server.mjs"
  },
  "dependencies": {
    "@modelcontextprotocol/sdk": "^1.0.0",
    "zod": "^3.22.0"
  },
  "devDependencies": {
    "esbuild": "^0.19.0",
    "typescript": "^5.0.0"
  }
}
```

### 6.4 Environment Variables

The MCP server reads two env vars:
- `MYMUX_TERMINAL_ID` -- UUID of the terminal session
- `MYMUX_SOCKET_PATH` -- path to UDS socket (`/tmp/mymux-ipc.sock`)

### 6.5 IPC Connection with Reconnection

```typescript
import net from 'net';

let reconnectAttempts = 0;

function connectIPC(): void {
  const ipcSocket = net.createConnection(SOCKET_PATH!, () => {
    reconnectAttempts = 0;
    sendIPC({ type: 'hello', terminal_id: TERMINAL_ID, version: 1 });
  });

  // NDJSON buffered read
  let buffer = '';
  ipcSocket.on('data', (data) => {
    buffer += data.toString();
    const lines = buffer.split('\n');
    buffer = lines.pop()!;
    for (const line of lines) {
      if (!line.trim()) continue;
      const msg = JSON.parse(line);
      if (msg.req_id && pendingRequests.has(msg.req_id)) {
        const pending = pendingRequests.get(msg.req_id)!;
        clearTimeout(pending.timeout);
        pendingRequests.delete(msg.req_id);
        pending.resolve(msg);
      }
    }
  });

  ipcSocket.on('error', () => scheduleReconnect());
  ipcSocket.on('close', () => scheduleReconnect());
}

function scheduleReconnect(): void {
  const delay = Math.min(1000 * Math.pow(2, reconnectAttempts++), 10000);
  setTimeout(connectIPC, delay);
}
```

### 6.6 MCP Tools (5 total)

#### `set_working_directory`
- Parameter: `path` (string, required) -- absolute path to current working directory
- Purpose: Reports Claude's cwd to the app for git status checking
- This should be called FIRST by Claude on every session start

#### `log_activity`
- Parameter: `message` (string, required) -- activity description
- Purpose: Creates timestamped entry in activity_log table, visible in activity panel

#### `set_terminal_title`
- Parameter: `title` (string, required) -- new terminal name
- Purpose: Updates terminal.name in database, reflected in sidebar

#### `notify_user`
- Parameters: `message` (string, required), `urgency` (enum: "low"|"normal"|"critical", optional, default "normal")
- Purpose: Sends browser notification
- `low` = sidebar only (no browser notification), `normal` = browser notification, `critical` = browser notification + audio alert

#### `request_user_input`
- Parameters: `question` (string, required), `options` (string array, optional)
- Purpose: Shows modal dialog in browser, blocks up to 5 minutes for user response
- If `options` provided: buttons for each option. If omitted: text input field.
- 5-minute timeout returns error to Claude

### 6.7 Request/Response with Timeout

```typescript
function sendIPCAndWait(msg: Record<string, unknown>, timeoutMs = 30000): Promise<any> {
  return new Promise((resolve, reject) => {
    const req_id = `r${++reqCounter}`;
    msg.req_id = req_id;
    msg.terminal_id = TERMINAL_ID;
    const timeout = setTimeout(() => {
      pendingRequests.delete(req_id);
      reject(new Error('IPC timeout'));
    }, timeoutMs);
    pendingRequests.set(req_id, { resolve, reject, timeout });
    sendIPC(msg);
  });
}
```

### 6.8 MCP Config Generation

Per-terminal config files at `/tmp/mymux-mcp/mcp-{terminalId}.json`:

```json
{
  "mcpServers": {
    "mymux": {
      "command": "node",
      "args": ["/path/to/resources/mymux-mcp-server.mjs"],
      "env": {
        "MYMUX_TERMINAL_ID": "<terminal-uuid>",
        "MYMUX_SOCKET_PATH": "/tmp/mymux-ipc.sock"
      }
    }
  }
}
```

File permissions: `0o600`.

The MCP server path is resolved by searching (in order):
1. `resources/mymux-mcp-server.mjs` relative to the server entry point
2. `./resources/mymux-mcp-server.mjs` relative to cwd
3. `../resources/mymux-mcp-server.mjs` relative to cwd

---

## 7. Claude Code Launch Command

### 7.1 Command Construction

```typescript
function buildClaudeCommand(track: WorkTrack, terminal: Terminal, isRestart: boolean, mcpConfigPath: string): string {
  let parts = [`cd ${shellEscape(track.repoPath)} && claude`];

  if (isRestart) {
    parts.push('--continue');
  }

  if (terminal.worktreeName) {
    parts.push(`--worktree ${shellEscape(terminal.worktreeName)}`);
  }

  parts.push(`--mcp-config ${shellEscape(mcpConfigPath)}`);
  parts.push('--allowedTools "mcp__mymux__*"');

  const systemPrompt = buildSystemPrompt(track, terminal);
  if (systemPrompt) {
    parts.push(`--system-prompt ${shellEscape(systemPrompt)}`);
  }

  return parts.join(' ');
}
```

### 7.2 tmux Session Creation for Claude

```typescript
function spawnClaudeSession(track: WorkTrack, terminal: Terminal, isRestart: boolean): void {
  const mcpConfigPath = mcpConfigGenerator.generateConfig(terminal.id);
  const command = buildClaudeCommand(track, terminal, isRestart, mcpConfigPath);
  const sessionName = `mymux-${terminal.worktreeName}`;

  // Build environment variables to pass through tmux
  const env: Record<string, string> = {
    MYMUX_TERMINAL_ID: terminal.id,
    MYMUX_SOCKET_PATH: '/tmp/mymux-ipc.sock',
    TERM: 'xterm-256color',
    COLORTERM: 'truecolor',
  };

  // Inherit key env vars
  for (const key of ['HOME', 'PATH', 'LANG', 'USER', 'SHELL']) {
    if (process.env[key]) env[key] = process.env[key]!;
  }

  const envPrefix = Object.entries(env)
    .map(([k, v]) => `export ${k}=${shellEscape(v)}`)
    .join(' && ');

  const fullCommand = `${envPrefix} && ${command}`;

  execSync(`tmux new-session -d -s ${shellEscape(sessionName)} -x 120 -y 30 ${shellEscape(fullCommand)}`, {
    stdio: 'ignore',
  });

  // Attach node-pty to the tmux session
  const ptyInstance = attachToTmuxSession(sessionName, 120, 30);
  sessionManager.registerPty(terminal.id, ptyInstance);
  sessionManager.registerMonitor(terminal.id, new PTYOutputMonitor(ptyInstance));
}
```

**CRITICAL**: `MYMUX_TERMINAL_ID` and `MYMUX_SOCKET_PATH` are exported in the tmux session's shell environment, which means the Claude process, the MCP server subprocess, AND the SessionStart hook all have access to them automatically.

### 7.3 System Prompt Template

```
You are working on: <track.name>
Terminal purpose: <terminal.name>

Context:
<track.contextNotes>  (if non-empty)

IMPORTANT -- Mymux Tools:
You have access to Mymux MCP tools. Use them proactively:
- set_working_directory: CALL THIS FIRST -- report your current working directory (pwd) immediately on startup
- log_activity: Log milestones frequently (features done, tests passing, blockers hit)
- set_terminal_title: Update your terminal name to reflect current task
- notify_user: Alert the user when you finish major work or hit a blocker
- request_user_input: Ask the user when you need a decision you cannot make from context

Begin by calling set_working_directory with your current working directory, then start working on this task.
```

### 7.4 Shell Escaping

```typescript
function shellEscape(str: string): string {
  return "'" + str.replace(/'/g, "'\\''") + "'";
}
```

### 7.5 Worktree Name Derivation

Terminal names are converted to kebab-case for `--worktree` and tmux session names:

```typescript
function toKebabCase(str: string): string {
  return str
    .toLowerCase()
    .replace(/[^a-z0-9]+/g, '-')
    .replace(/^-|-$/g, '');
}
```

Examples: "Auth Refactor" -> "auth-refactor", "Test Runner 2" -> "test-runner-2"

---

## 8. PTY Output Monitoring

### 8.1 Architecture

Each terminal has one `PTYOutputMonitor` instance on the server that:
1. Receives raw data from the node-pty `onData` callback
2. Writes bytes to a 4096-byte ring buffer
3. Updates `lastOutputTimestamp` on every data event
4. Runs a setInterval timer (every 500ms) that evaluates state transitions
5. Emits `onStatusChanged` callback when state changes

### 8.2 State Machine

```
                  data received
                      |
                      v
ANY STATE --------> ACTIVE
                      |
                 1s silence
                      |
                      v
                   THINKING
                      |
                 3s silence
                      |
           +----------+----------+
           |                     |
     prompt detected      no prompt detected
           |                     |
           v                     v
        WAITING              THINKING (stays)

tmux session ended --> SUSPENDED
```

Transitions:
- Any `onData` event -> `.active`
- 1-3 seconds of silence -> `.thinking`
- >3 seconds silence + prompt pattern detected -> `.waiting`
- >3 seconds silence + no prompt pattern -> `.thinking`
- Process terminated -> `.suspended`

### 8.3 Prompt Detection

After 3+ seconds of silence, the monitor reads the last 512 bytes from the ring buffer, strips ANSI codes, and checks the last non-empty line against these patterns:

```typescript
const PROMPT_PATTERNS: RegExp[] = [
  /^>\s*$/m,                // Claude Code standard prompt
  /^❯\s*$/m,               // Unicode prompt
  /^\$\s*$/m,              // Shell prompt
  /\(y\/n\)/,              // Confirmation dialog
  /\[Y\/n\]/,              // Yes/no with default
  /Do you want to/,        // Prose confirmation
  /Allow .+\?/,            // Claude Code tool approval
  /Press Enter/,           // Continue prompt
];
```

### 8.4 ANSI Stripping

```typescript
const CSI_PATTERN = /\x1b\[[0-9;]*[a-zA-Z]/g;
const OSC_BEL_PATTERN = /\x1b\][^\x07]*\x07/g;
const OSC_ST_PATTERN = /\x1b\][^\x1b]*\x1b\\/g;

function stripAnsi(input: string): string {
  return input
    .replace(CSI_PATTERN, '')
    .replace(OSC_BEL_PATTERN, '')
    .replace(OSC_ST_PATTERN, '');
}
```

### 8.5 Ring Buffer

```typescript
class RingBuffer {
  private buffer: Buffer;
  private writeIndex = 0;
  private count = 0;
  readonly capacity: number;

  constructor(capacity = 4096) {
    this.capacity = capacity;
    this.buffer = Buffer.alloc(capacity);
  }

  write(data: Buffer | string): void {
    const buf = typeof data === 'string' ? Buffer.from(data) : data;
    for (const byte of buf) {
      this.buffer[this.writeIndex] = byte;
      this.writeIndex = (this.writeIndex + 1) % this.capacity;
      if (this.count < this.capacity) this.count++;
    }
  }

  lastBytes(n: number): Buffer {
    const bytesToRead = Math.min(n, this.count);
    if (bytesToRead === 0) return Buffer.alloc(0);
    const result = Buffer.alloc(bytesToRead);
    const startIndex = (this.writeIndex - bytesToRead + this.capacity) % this.capacity;
    for (let i = 0; i < bytesToRead; i++) {
      result[i] = this.buffer[(startIndex + i) % this.capacity];
    }
    return result;
  }
}
```

### 8.6 Complete PTYOutputMonitor

```typescript
class PTYOutputMonitor {
  private ringBuffer = new RingBuffer(4096);
  private lastOutputTimestamp = Date.now();
  private currentStatus: DisplayStatus = 'active';
  private timer: NodeJS.Timeout | null = null;

  onStatusChanged: ((status: DisplayStatus) => void) | null = null;

  constructor(ptyInstance: IPty) {
    ptyInstance.onData((data: string) => {
      this.ringBuffer.write(data);
      this.lastOutputTimestamp = Date.now();
      if (this.currentStatus !== 'active') {
        this.setStatus('active');
      }
    });

    ptyInstance.onExit(() => {
      this.setStatus('suspended');
      this.stop();
    });
  }

  start(): void {
    this.timer = setInterval(() => this.evaluateState(), 500);
  }

  stop(): void {
    if (this.timer) {
      clearInterval(this.timer);
      this.timer = null;
    }
  }

  private evaluateState(): void {
    const silenceMs = Date.now() - this.lastOutputTimestamp;

    if (silenceMs < 1000) {
      // Recent output — active
      return;
    }

    if (silenceMs < 3000) {
      this.setStatus('thinking');
      return;
    }

    // 3+ seconds of silence — check for prompt
    const tail = this.ringBuffer.lastBytes(512).toString('utf8');
    const stripped = stripAnsi(tail);
    const lastLine = stripped.split('\n').filter(l => l.trim()).pop() || '';

    const isPrompt = PROMPT_PATTERNS.some(pattern => pattern.test(lastLine));
    this.setStatus(isPrompt ? 'waiting' : 'thinking');
  }

  private setStatus(status: DisplayStatus): void {
    if (status !== this.currentStatus) {
      this.currentStatus = status;
      this.onStatusChanged?.(status);
    }
  }
}
```

### 8.7 Timer Configuration

The monitoring timer runs via Node.js `setInterval` at 500ms intervals. This is simple and sufficient — Node.js's event loop handles the timer scheduling.

---

## 9. SessionStart Hook

### 9.1 Purpose

Detects Claude's working directory on startup/resume and reports it to the app via IPC. This is a backup mechanism -- the MCP `set_working_directory` tool is the primary path, but the hook fires earlier (before Claude processes the system prompt).

### 9.2 Hook Script (resources/hooks/session-start.sh)

```bash
#!/bin/bash
# mymux -- SessionStart hook
# Reads the cwd from Claude Code's stdin JSON and sends it to the app
# via the IPC Unix domain socket. Runs on both startup and resume.

INPUT=$(cat)

CWD=$(echo "$INPUT" | python3 -c "import sys,json; print(json.load(sys.stdin).get('cwd',''))" 2>/dev/null)

if [ -z "$CWD" ] || [ -z "$MYMUX_TERMINAL_ID" ] || [ -z "$MYMUX_SOCKET_PATH" ]; then
    exit 0
fi

python3 -c "
import socket, json
sock = socket.socket(socket.AF_UNIX, socket.SOCK_STREAM)
try:
    sock.connect('$MYMUX_SOCKET_PATH')
    hello = json.dumps({'type':'hello','terminal_id':'$MYMUX_TERMINAL_ID','version':1}) + '\n'
    sock.sendall(hello.encode())
    sock.recv(4096)
    msg = json.dumps({'type':'set_working_directory','terminal_id':'$MYMUX_TERMINAL_ID','path':'$CWD','req_id':'hook-1'}) + '\n'
    sock.sendall(msg.encode())
    sock.recv(4096)
    sock.close()
except Exception as e:
    pass
" 2>/dev/null
exit 0
```

### 9.3 Hook Installation

**CRITICAL**: MERGE with existing hooks in `~/.claude/settings.json`. Do NOT overwrite the entire file.

```typescript
import fs from 'fs';
import path from 'path';
import os from 'os';

function installSessionStartHook(hookScriptPath: string): void {
  const settingsPath = path.join(os.homedir(), '.claude', 'settings.json');

  let settings: Record<string, any> = {};
  try {
    settings = JSON.parse(fs.readFileSync(settingsPath, 'utf8'));
  } catch {}

  const hookEntry = {
    type: 'command',
    command: hookScriptPath,
    timeout: 10,
  };

  const startupMatcher = { matcher: 'startup', hooks: [hookEntry] };
  const resumeMatcher = { matcher: 'resume', hooks: [hookEntry] };

  // Merge — preserve other hook types
  if (!settings.hooks) settings.hooks = {};
  settings.hooks.SessionStart = [startupMatcher, resumeMatcher];

  fs.mkdirSync(path.dirname(settingsPath), { recursive: true });
  fs.writeFileSync(settingsPath, JSON.stringify(settings, null, 2));
}
```

### 9.4 How the Hook Gets Environment Variables

The hook inherits `MYMUX_TERMINAL_ID` and `MYMUX_SOCKET_PATH` from the Claude process environment, which were exported in the tmux session's shell. Claude Code passes these through to hook subprocesses.

### 9.5 Matchers

Both `"startup"` and `"resume"` matchers are required. The hook must fire on initial Claude startup AND when resuming a `--continue` session.

---

## 10. Git Status Checker

### 10.1 Architecture

Runs on a `setInterval` timer. Polls every 10 seconds.

```typescript
import { execFile } from 'child_process';
import { promisify } from 'util';

const execFileAsync = promisify(execFile);

class GitStatusChecker {
  private timer: NodeJS.Timeout | null = null;
  private terminals: Array<{ id: string; repoPath: string }> = [];
  onStatusesUpdated: ((statuses: Map<string, GitStatus>) => void) | null = null;

  start(intervalMs = 10000): void {
    this.timer = setInterval(() => this.checkAll(), intervalMs);
    this.checkAll(); // Immediate first check
  }

  stop(): void {
    if (this.timer) {
      clearInterval(this.timer);
      this.timer = null;
    }
  }

  updateTerminals(terminals: Array<{ id: string; repoPath: string }>): void {
    this.terminals = terminals;
  }

  private async checkAll(): Promise<void> {
    const statuses = new Map<string, GitStatus>();
    for (const terminal of this.terminals) {
      const status = await this.checkOne(terminal.repoPath);
      statuses.set(terminal.id, status);
    }
    this.onStatusesUpdated?.(statuses);
  }

  private async checkOne(repoPath: string): Promise<GitStatus> {
    // ... (see 10.3)
  }
}
```

### 10.2 Only Check Terminals with Known Working Directory

The checker only polls terminals that have a known worktree directory (set by the hook or MCP tool). Terminals without a known cwd are skipped.

```typescript
function updateGitCheckerTerminals(): void {
  const terminals: Array<{ id: string; repoPath: string }> = [];
  for (const [terminalId, cwd] of sessionManager.workingDirectories) {
    if (cwd) {
      terminals.push({ id: terminalId, repoPath: cwd });
    }
  }
  gitStatusChecker.updateTerminals(terminals);
}
```

### 10.3 Git Commands

For each terminal:

```typescript
private async checkOne(repoPath: string): Promise<GitStatus> {
  try {
    // 1. Is it a git repo?
    await execFileAsync('git', ['rev-parse', '--git-dir'], { cwd: repoPath });

    // 2. Dirty working tree?
    const { stdout: porcelain } = await execFileAsync('git', ['status', '--porcelain'], { cwd: repoPath });
    const isDirty = porcelain.trim().length > 0;

    // 3. Lines changed vs HEAD
    let linesAdded = 0, linesRemoved = 0;
    try {
      const { stdout: numstat } = await execFileAsync('git', ['diff', '--numstat', 'HEAD'], { cwd: repoPath });
      for (const line of numstat.trim().split('\n').filter(Boolean)) {
        const [added, removed] = line.split('\t');
        linesAdded += parseInt(added) || 0;
        linesRemoved += parseInt(removed) || 0;
      }
    } catch {}

    // 4. Commits ahead of remote
    let commitsAhead = 0;
    try {
      const { stdout: ahead } = await execFileAsync('git', ['rev-list', '--count', '@{u}..HEAD'], { cwd: repoPath });
      commitsAhead = parseInt(ahead.trim()) || 0;
    } catch {}

    return { isDirty: isDirty || commitsAhead > 0, linesAdded, linesRemoved, commitsAhead };
  } catch {
    return { isDirty: false, linesAdded: 0, linesRemoved: 0, commitsAhead: 0 };
  }
}
```

### 10.4 GitStatus Interface

```typescript
interface GitStatus {
  isDirty: boolean;
  linesAdded: number;
  linesRemoved: number;
  commitsAhead: number;
}
```

`isDirty` is true if there are uncommitted changes OR commits ahead of origin.

### 10.5 Display in Sidebar

Dirty terminals show:
- Terminal name in amber/orange color
- Git info label: `+42 -7  2↑` (lines added, lines removed, commits ahead)

---

## 11. Shell Terminal Panel

### 11.1 Purpose

Provides plain shell terminals (not Claude sessions) at the bottom of the terminal area for running commands like `git log`, `npm test`, etc.

### 11.2 Architecture

The shell panel is a section of the web UI containing:
- A tab bar at top (28px height)
- A content area below showing the active xterm.js instance

Each shell tab corresponds to:
- A tmux session on the server (named `mymux-shell-<terminalId>-<index>`)
- A node-pty instance attached to that tmux session
- A WebSocket connection relaying I/O to the browser
- An xterm.js Terminal instance in the browser

### 11.3 Spawning Shell Terminals

```typescript
function spawnShellSession(terminalId: string, repoPath: string, index: number): string {
  const shellPath = process.env.SHELL || '/bin/bash';
  const sessionName = `mymux-shell-${terminalId}-${index}`;

  const command = repoPath
    ? `cd ${shellEscape(repoPath)} && exec ${shellPath} -l`
    : `exec ${shellPath} -l`;

  execSync(`tmux new-session -d -s ${shellEscape(sessionName)} -x 120 -y 30 ${shellEscape(command)}`, {
    stdio: 'ignore',
    env: {
      ...process.env,
      TERM: 'xterm-256color',
      COLORTERM: 'truecolor',
    },
  });

  return sessionName;
}
```

### 11.4 Tab Naming

First tab: shell basename (e.g., "bash")
Subsequent tabs: "bash (2)", "bash (3)", etc.

### 11.5 Tab Close Behavior

When all tabs are closed, the shell panel collapses. The browser sends a message to close the shell, and the server kills the corresponding tmux session.

### 11.6 Shell Panel Only Opens When Working Directory is Known

The shell panel button does nothing until a terminal has reported its working directory.

---

## 12. UI Layout

### 12.1 HTML Structure

```html
<!DOCTYPE html>
<html>
<head>
  <title>mymux</title>
  <link rel="stylesheet" href="/styles.css">
  <link rel="stylesheet" href="/node_modules/xterm/css/xterm.css">
</head>
<body>
  <div id="app">
    <aside id="sidebar">
      <div id="sidebar-header">
        <button id="new-track-btn">+ New Track</button>
      </div>
      <div id="track-tree"></div>
    </aside>

    <main id="terminal-area">
      <div id="toolbar">
        <button id="shell-toggle-btn">Shell</button>
        <button id="activity-toggle-btn">Activity</button>
      </div>
      <div id="terminal-container"></div>
      <div id="shell-panel" class="collapsed">
        <div id="shell-tab-bar"></div>
        <div id="shell-container"></div>
      </div>
    </main>

    <aside id="activity-panel" class="collapsed">
      <div id="activity-header">Activity</div>
      <div id="activity-log"></div>
    </aside>
  </div>

  <script type="module" src="/app.js"></script>
</body>
</html>
```

### 12.2 CSS Layout

```css
#app {
  display: flex;
  height: 100vh;
  overflow: hidden;
}

#sidebar {
  width: 280px;
  min-width: 220px;
  max-width: 500px;
  resize: horizontal;
  overflow-y: auto;
  border-right: 1px solid #333;
  background: #1e1e1e;
}

#terminal-area {
  flex: 1;
  display: flex;
  flex-direction: column;
  min-width: 400px;
}

#terminal-container {
  flex: 1;
  position: relative;
}

#shell-panel {
  border-top: 1px solid #333;
  height: 250px;
  display: flex;
  flex-direction: column;
}

#shell-panel.collapsed {
  height: 0;
  overflow: hidden;
}

#activity-panel {
  width: 250px;
  border-left: 1px solid #333;
  overflow-y: auto;
  background: #1e1e1e;
  transition: width 0.2s ease;
}

#activity-panel.collapsed {
  width: 0;
  overflow: hidden;
}
```

### 12.3 Status Dot CSS

```css
.status-dot {
  display: inline-block;
  width: 12px;
  height: 12px;
  border-radius: 50%;
  margin-right: 6px;
  vertical-align: middle;
}

.status-dot.active { background-color: #4caf50; }
.status-dot.thinking {
  background-color: #2196f3;
  animation: pulse 1s ease-in-out infinite;
}
.status-dot.waiting { background-color: #ff9800; }
.status-dot.suspended {
  background-color: transparent;
  border: 2px solid #888;
}
.status-dot.completed {
  /* Render as a checkmark instead */
  background: none;
  color: #888;
  font-size: 12px;
  line-height: 12px;
}
.status-dot.completed::after { content: '✓'; }

@keyframes pulse {
  0%, 100% { opacity: 0.4; }
  50% { opacity: 1; }
}
```

### 12.4 Window / Page Configuration

The web app is a single HTML page served by Express at the root URL (`/`). The server runs on a configurable port (default: 3000).

```typescript
const PORT = parseInt(process.env.MYMUX_PORT || '3000', 10);

app.listen(PORT, () => {
  console.log(`mymux running at http://localhost:${PORT}`);
});
```

---

## 13. Notification System

### 13.1 Browser Notifications

The client requests notification permission on page load:

```typescript
if ('Notification' in window) {
  Notification.requestPermission();
}
```

### 13.2 Sending Notifications

```typescript
function sendBrowserNotification(title: string, body: string, terminalId: string): void {
  if (Notification.permission === 'granted') {
    const notification = new Notification(title, { body, tag: `waiting-${terminalId}` });
    notification.onclick = () => {
      window.focus();
      focusTerminal(terminalId);
    };
  }
}
```

### 13.3 Favicon Badge

Update the favicon to show a count badge when terminals are waiting:

```typescript
function updateFaviconBadge(count: number): void {
  const canvas = document.createElement('canvas');
  canvas.width = 32;
  canvas.height = 32;
  const ctx = canvas.getContext('2d')!;

  // Draw base icon
  ctx.fillStyle = '#1e1e1e';
  ctx.fillRect(0, 0, 32, 32);
  ctx.fillStyle = '#4caf50';
  ctx.font = 'bold 18px sans-serif';
  ctx.textAlign = 'center';
  ctx.fillText('M', 16, 22);

  if (count > 0) {
    // Draw badge
    ctx.fillStyle = '#ff9800';
    ctx.beginPath();
    ctx.arc(26, 8, 8, 0, Math.PI * 2);
    ctx.fill();
    ctx.fillStyle = '#fff';
    ctx.font = 'bold 10px sans-serif';
    ctx.fillText(String(count), 26, 11);
  }

  const link = document.querySelector<HTMLLinkElement>('link[rel="icon"]') || document.createElement('link');
  link.rel = 'icon';
  link.href = canvas.toDataURL();
  document.head.appendChild(link);
}
```

### 13.4 Debounce

One notification per waiting cycle. Track with two sets:
- `waitingTerminals: Set<string>` -- currently waiting terminal IDs
- `notifiedTerminals: Set<string>` -- terminals that have already fired a notification this cycle

When a terminal becomes waiting:
1. Insert into `waitingTerminals`
2. If NOT in `notifiedTerminals`: fire notification, insert into `notifiedTerminals`

When a terminal stops waiting:
1. Remove from both `waitingTerminals` and `notifiedTerminals`

### 13.5 Critical Urgency

For `notify_user` with urgency "critical": play an audio alert:

```typescript
function playAlertChime(): void {
  const audio = new Audio('/alert.mp3');
  audio.play().catch(() => {});
}
```

---

## 14. REST API

### 14.1 Endpoints

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/tracks` | List all tracks with their terminals |
| POST | `/api/tracks` | Create a new work track |
| PUT | `/api/tracks/:id` | Update a work track |
| DELETE | `/api/tracks/:id` | Delete a track and all its terminals |
| POST | `/api/tracks/:trackId/terminals` | Create a new terminal in a track |
| DELETE | `/api/terminals/:id` | Delete a terminal (kills tmux session) |
| POST | `/api/terminals/:id/restart` | Restart a suspended terminal |
| GET | `/api/terminals/:id/activity` | Get activity log for a terminal |
| POST | `/api/user-input/:reqId` | Submit user input response |

### 14.2 WebSocket Events (Server → Browser)

| Event Type | Payload | Description |
|------------|---------|-------------|
| `sidebar_update` | `{ tracks, terminals }` | Full sidebar state refresh |
| `status_change` | `{ terminalId, status }` | Terminal status changed |
| `activity_update` | `{ terminalId, entry }` | New activity log entry |
| `git_status_update` | `{ statuses }` | Git status for all terminals |
| `user_input_request` | `{ terminalId, question, options, reqId }` | Claude is requesting user input |
| `notification` | `{ terminalId, message, urgency }` | notify_user from Claude |

---

## 15. File Structure

```
mymux/
  package.json
  tsconfig.json
  server/
    index.ts                          # Entry point
    http-routes.ts                    # REST API routes
    websocket-handler.ts              # WebSocket connection handling
    session-manager.ts                # tmux session + node-pty lifecycle
    tmux-manager.ts                   # tmux CLI wrapper
    sqlite-store.ts                   # Database operations
    pty-output-monitor.ts             # Ring buffer, timer, state machine
    ipc-server.ts                     # Unix domain socket server
    ipc-message-handler.ts            # Routes IPC messages
    claude-command-builder.ts         # Builds tmux + claude CLI commands
    mcp-config-generator.ts           # Per-terminal MCP config JSON
    git-status-checker.ts             # Polls git status
    notification-broadcaster.ts       # Pushes events to browser via WebSocket
    ring-buffer.ts                    # Fixed-capacity circular buffer
    ansi-stripper.ts                  # ANSI escape sequence removal
    string-utils.ts                   # toKebabCase(), shellEscape()
    types.ts                          # TypeScript interfaces and types
  client/
    index.html                        # Main HTML page
    styles.css                        # CSS layout and components
    app.ts                            # Main client app
    sidebar.ts                        # Sidebar tree view
    terminal-area.ts                  # Terminal container, shell panel
    status-dot.ts                     # Status indicator component
    new-track-modal.ts                # New track creation form
    user-input-modal.ts               # User input dialog
  resources/
    hooks/
      session-start.sh                # SessionStart hook script
    mymux-mcp-server.mjs              # Built MCP server (from mcp-server/)
    alert.mp3                         # Audio alert for critical notifications
  mcp-server/
    package.json
    tsconfig.json
    src/
      index.ts
```

### 15.1 package.json

```json
{
  "name": "mymux",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "build": "npm run build:server && npm run build:client && npm run build:mcp",
    "build:server": "esbuild server/index.ts --bundle --platform=node --target=node20 --format=esm --outfile=dist/server.mjs --external:better-sqlite3 --external:node-pty",
    "build:client": "esbuild client/app.ts --bundle --format=esm --outfile=dist/public/app.js",
    "build:mcp": "cd mcp-server && npm run build",
    "start": "node dist/server.mjs",
    "dev": "tsx server/index.ts"
  },
  "dependencies": {
    "better-sqlite3": "^11.0.0",
    "express": "^4.18.0",
    "node-pty": "^1.0.0",
    "ws": "^8.16.0",
    "xterm": "^5.3.0",
    "@xterm/addon-fit": "^0.10.0",
    "@xterm/addon-web-links": "^0.11.0"
  },
  "devDependencies": {
    "@types/better-sqlite3": "^7.6.0",
    "@types/express": "^4.17.0",
    "@types/ws": "^8.5.0",
    "esbuild": "^0.19.0",
    "tsx": "^4.0.0",
    "typescript": "^5.0.0"
  }
}
```

**CRITICAL**: `better-sqlite3` and `node-pty` must be marked as `--external` in the esbuild command because they contain native Node.js addons that cannot be bundled.

### 15.2 tsconfig.json

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "node",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "outDir": "./dist",
    "rootDir": "."
  },
  "include": ["server/**/*", "client/**/*"]
}
```

### 15.3 MCP Server tsconfig.json

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "ESNext",
    "moduleResolution": "node",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "outDir": "./dist"
  },
  "include": ["src/**/*"]
}
```

---

## 16. Security

### 16.1 IPC Socket

- Path: `/tmp/mymux-ipc.sock`
- Permissions: `0o600` (owner read/write only)
- `unlink()` before `listen()` to prevent binding to stale sockets
- `unlink()` on shutdown via process exit handler

### 16.2 MCP Config Files

- Path: `/tmp/mymux-mcp/mcp-{terminalId}.json`
- Created with `0o600` permissions (`fs.writeFileSync` + `fs.chmodSync`)
- Removed per-terminal on terminal delete
- All removed on shutdown

### 16.3 Cleanup on Shutdown

```typescript
function setupCleanupHandlers(): void {
  const cleanup = () => {
    ipcServer.stop();
    mcpConfigGenerator.removeAllConfigs();
    // Shell tmux sessions are killed; Claude tmux sessions are left running
    sessionManager.killAllShellSessions();
  };

  process.on('SIGTERM', () => { cleanup(); process.exit(0); });
  process.on('SIGINT', () => { cleanup(); process.exit(0); });
  process.on('exit', cleanup);
}
```

---

## 17. Wiring Summary (Server Entry Point)

The server entry point (`server/index.ts`) is the central wiring point. Here is the complete initialization order:

1. Initialize `SQLiteStore` (create database, run migrations)
2. Run `markOrphanedTerminalsAsSuspended()` to reconcile state
3. Run `reconcileSessions()` to re-attach to surviving tmux sessions
4. Create `IPCServer`
5. Create `SessionManager`
6. Create `IPCMessageHandler` with references to `sqliteStore`, `notificationBroadcaster`
7. Wire `ipcServer.onMessage` to `ipcMessageHandler.handleMessage`
8. Create Express app, mount REST API routes
9. Create HTTP server, attach WebSocket server
10. Start `IPCServer`
11. Start `GitStatusChecker`
12. Call `installSessionStartHook()`
13. Start HTTP server on configured port
14. Setup cleanup handlers for graceful shutdown

---

## 18. Naming Conventions

All references throughout the codebase use the "mymux" branding:

| Item | Value |
|------|-------|
| npm package name | `mymux` |
| `MYMUX_TERMINAL_ID` | env var for terminal UUID |
| `MYMUX_SOCKET_PATH` | env var for IPC socket path |
| `/tmp/mymux-ipc.sock` | IPC socket path |
| `/tmp/mymux-mcp/` | MCP config directory |
| `~/.mymux/` | Database directory |
| `mymux.db` | Database filename |
| `mymux-mcp-server.mjs` | MCP server bundle |
| `mymux` (MCP server name in config) | MCP server identifier |
| `mcp__mymux__*` (allowedTools) | MCP tool pattern |
| `mymux-` (tmux session prefix) | tmux session naming |
| Page title "mymux" | Browser tab title |
| `MYMUX_PORT` | env var for server port |
