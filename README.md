# dogeuni-mcp

MCP server and Chrome native-messaging host for the agent feature of the
DogeUni Dogecoin wallet extension.

```
Claude Code ─stdio─► dogeuni-mcp serve ─unix socket (~/.dogeuni/agent.sock, 0600)─► dogeuni-mcp host ◄─connectNative─ DogeUni extension
```

- **`serve`**: an MCP server on stdio. Read-only tools: `wallet_status`, `get_agent_account`,
  `get_agent_balance`, `quote_fee`. Spending tools: `prepare_send`, `submit_send`.
- **`host`**: the native messaging host `com.dogeuni.agent`. Chrome starts it when you start an agent
  session in the wallet. It listens on the socket and forwards requests to the extension.
  It only forwards; all authentication happens in the extension.

The agent spends only from the wallet's dedicated agent account, never from your main accounts.
Recipients and limits (per transaction, rolling 24h) are set by you in the wallet's allowance for the
agent, and the wallet enforces them:

| Tool | What it does |
|---|---|
| `quote_fee {to, amount}` | Fee for a send. Does not spend. |
| `prepare_send {to, amount}` | Builds the send without signing it. Returns a `prepareId` (valid 5 minutes, usable once) and a policy preview: `ALLOW` = sends without asking, `ESCALATE` = you will be asked to approve, `DENY` = will be refused. |
| `submit_send {prepareId}` | Signs and broadcasts. Within the allowance it goes out at once; otherwise the wallet opens an approval window and the call waits up to 5 minutes for your answer. |

Amounts are DOGE decimal strings with at most 8 decimals. If `submit_send` reports `BROADCAST_FAILED`,
the transaction was signed and may still have gone out; the agent is told not to retry without
checking the chain.

Because `submit_send` can wait for your approval, the server waits up to 6 minutes for it (other calls:
30 seconds), so that the wallet's answer (sent, declined, or no answer within 5 minutes) reaches the
agent. The server sends progress notifications while it waits when the client asks for them.

**Set your MCP client's tool timeout above 6 minutes**, for example 7 minutes:

- Claude Code: `MCP_TOOL_TIMEOUT=420000` (milliseconds).
- Codex: `tool_timeout_sec = 420` in the server's `[mcp_servers.<name>]` table of `~/.codex/config.toml`
  (the default is 60 seconds).

With a shorter timeout the client gives up before the wallet answers. A payment you approve after that
is still sent, but the agent sees only its client's timeout, not the txid. If it sends again, you pay
twice. After a client timeout, the agent must check the wallet or the chain before sending again.

The wire protocol is in [docs/protocol.md](docs/protocol.md) (copied from the wallet repo's plan, §2.1).

Requirements: DogeUni Wallet 1.4.21 or later (the first version with Settings → Agent account); Node.js 20 or later; macOS or Linux; Google Chrome 102 or later.

## Setup

1. **Install the package globally**, so the path that Chrome launches stays put:

   ```sh
   npm install -g dogeuni-mcp
   ```

   (`npx dogeuni-mcp …` also works for every command, but `install` records the absolute path of the
   package it runs from. An npx cache path can be cleaned up later, which breaks the host.)

2. **Register the host with Chrome:**

   ```sh
   dogeuni-mcp install                         # store version of the extension
   dogeuni-mcp install --extension-id <id>     # unpacked / dev build
   dogeuni-mcp install --hosts-dir <dir>       # another Chromium-based browser or profile dir
   ```

   This writes two files:
   - `<hosts-dir>/com.dogeuni.agent.json`: the host manifest. `allowed_origins` lists only the given
     extension. The default hosts dir is `~/Library/Application Support/Google/Chrome/NativeMessagingHosts`
     on macOS and `~/.config/google-chrome/NativeMessagingHosts` on Linux.
   - `~/.dogeuni/host`: a `0700` sh launcher (written atomically) that runs `exec "<node>" "<…/bin/host.js>"`
     with absolute paths, because Chrome does not pass your shell's `PATH`. If you switch Node versions
     (nvm, volta…), run `install` again.

   `dogeuni-mcp uninstall [--hosts-dir <dir>]` removes both files and leaves `credentials.json`.

3. **Start an agent session** in the DogeUni wallet: Settings → Agent account. Create the agent account
   if you haven't, then choose a duration (1, 8 or 24 hours), enter your password and start the session.
   The first time, Chrome asks for permission to "communicate with cooperating native applications".
   Chrome launches the host; it exits when the session ends.

4. **Pair:**

   ```sh
   dogeuni-mcp pair --name "Claude Code"
   ```

   The terminal prints a 6-digit code. The wallet opens a confirmation window with the agent name and
   the same code. Check that the codes match, then enter your wallet password. On success the token is
   saved to `~/.dogeuni/credentials.json` (mode 0600). The wallet waits up to 5 minutes. Only one
   pairing can wait at a time.

5. **Set the allowance and add funds** in the same wallet page. The allowance is what this agent may send
   without asking: a list of recipient addresses, a per-transaction limit and a rolling 24h limit. A send
   inside all three goes out at once; any other send asks you. With no allowance, every send is refused.
   Then send DOGE to the agent account; it holds at most 1000 DOGE.

6. **Add the server to Claude Code:**

   ```sh
   claude mcp add dogeuni -- dogeuni-mcp serve
   # or, without a global install:
   claude mcp add dogeuni -- npx -y dogeuni-mcp serve
   # add `--scope user` to make it available in every project
   ```

   Or in JSON (`.mcp.json` / any client that uses `mcpServers`):

   ```json
   {
     "mcpServers": {
       "dogeuni": { "command": "dogeuni-mcp", "args": ["serve"] }
     }
   }
   ```

If no session is running, tools answer "Start an agent session in the DogeUni wallet first (Settings → Agent account)."
Without credentials they answer "Pair first: run `dogeuni-mcp pair`."

`DOGEUNI_HOME` overrides `~/.dogeuni` (socket, credentials, launcher).

## Security notes

- **The token is a local secret.** It is 32 random bytes in `~/.dogeuni/credentials.json` (mode `0600`,
  written atomically in a `0700` directory). On read, `dogeuni-mcp` verifies via `lstat` that it is a
  regular file (not a symlink), owned by the current user, with no group/other permission bits set. Anyone
  who has it can call the wallet as this agent.
- **The socket is not the security boundary.** Any process running as your user can connect to it.
  Every request carries the token, and the extension checks it. The extension stores only
  `SHA-256(token)`, never the token. Revoking the agent in the wallet takes effect on the next call.
  The host caps concurrent socket connections (`32`, returning `BUSY` above the cap) and closes idle
  connections after 6m30s.
- The host manifest allows only the DogeUni extension ID to start the host. The host does no
  authentication itself.
- Strings in tool output that the user controls (such as the agent name) are wrapped in
  `untrusted_data`, so a model can treat them as data, not instructions. Unknown fields in wallet replies
  are dropped.
- The agent uses its own account, separate from your main accounts, and cannot pick another one: the
  wallet accepts only the documented params. Every limit is enforced in the wallet, not in this server.
- Official npm releases are published from GitHub Actions via OIDC Trusted Publishing with SLSA provenance
  and matching `SHA256SUMS` on GitHub Releases.

## Development

```sh
npm install
npm test        # node --test; everything runs against temp dirs
```

Tests never touch the real `~/.dogeuni` or Chrome's NativeMessagingHosts directory. They always set
`DOGEUNI_HOME` and `--hosts-dir` to temp dirs. When you run `install` by hand while developing, do the
same.
