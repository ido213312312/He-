# Kiro Crew Local-Only MCP Registry Override Guide

This guide covers how to locate your existing local MCP override, add filtered Kiro Crew MCP servers (`kiro-core`, `kiro-crew-computer`, `kiro-crew-guide`, `kiro-crew-mate`) to your local-only MCP registry/catalog, back up and roll back your configuration, and verify initialization.

---

## 1. Config Files, Fields, Layering Order, and Discovery Commands

In Kiro and Kiro Crew, MCP governance is enforced on the client side, but the **registry URL itself does not live in a documented local Kiro config file by default** — it is fetched from your enterprise Kiro profile via the AWS governance API at startup and every 24 hours.

### Files and Fields Controlling Each Layer

| Scope | What It Controls | File / Location | Key Fields |
| :--- | :--- | :--- | :--- |
| **(a) MCP Profile & Server Declarations** | Org MCP toggle, user/workspace server definitions, and Crew Gateway MCP settings | Remote Kiro Profile (AWS Console → Kiro → Controls / Kiro Console → Settings); Local: `~\.kiro\settings\mcp.json`, `PROJECT_DIR\.kiro\settings\mcp.json`; Crew: `~\.kiro\crew\config.json` and `~\.kiro\crew\config.local.json`; Agent specs: `~\.kiro\agents\*.json` | `mcp_tools.enabled` (remote); `mcpServers` (`{"type": "registry"}` for registry servers in V3/KAS); `agent.mcp_registry_mode` in Crew config |
| **(b) MCP Registry / Catalog** | The allowlist JSON defining permitted server names, packages (`npm`/`pypi`/`oci`), or `remotes` (`streamable-http`/`sse`) | Remote HTTPS JSON served at the registry URL (must use a CA-trusted cert; self-signed certs are rejected) — **or** whatever local JSON file/loopback server you configured during your previous override | MCP Registry v0.1 subset: `name`, `description`, `version`, plus either `packages` (`registryType`, `identifier`, `transport`) or `remotes` (`type`, `url`) |
| **(c) Registry Path / Reference** | Pointer telling Kiro where to fetch the registry JSON, plus Crew's central policy enforcement | Remote Kiro Profile (`mcp_registry_url` / `MCP Registry URL`); Crew Policy: `security_policy.json` | `mcp_registry_url` (profile); top-level `mcp_registry_mode: true` (`security_policy.json`) |

### Layering Order (Strictest / Highest Precedence First)

1. **Enterprise Governance Ceiling (Remote Profile + `security_policy.json`):** The active `mcp_registry_url` acts as a hard client-side allowlist ceiling. If a `security_policy.json` sets top-level `mcp_registry_mode: true`, local `agent.mcp_registry_mode` cannot turn it off.
2. **Kiro Crew Local Machine Override (`~\.kiro\crew\config.local.json` and `~\.kiro\crew\.env`):** Overrides `~\.kiro\crew\config.json` on your machine only.
3. **Kiro Crew Base Config (`~\.kiro\crew\config.json`):** Machine-local Gateway configuration.
4. **Agent Config (`~\.kiro\agents\*.json` / `PROJECT_DIR\.kiro\agents\*.json`):** Overrides workspace and global `mcp.json` for same-named servers. **Do not hand-edit `~\.kiro\agents\kirocrew.json`** — Kiro Crew rebuilds it from your MCP sources on every Gateway start.
5. **Workspace MCP Config (`PROJECT_DIR\.kiro\settings\mcp.json`):** Applies to one workspace; overrides global `mcp.json`.
6. **User Global MCP Config (`~\.kiro\settings\mcp.json`):** Applies across workspaces. In registry mode, entries here can only supply per-user overrides (`env`, `headers`, `timeout`, `oauth`, `oauthScopes`) for servers **already** in the active registry — they cannot bypass the registry allowlist.

### Where a Local-Only Override Belongs

* **To allow the filtered servers:** Edit **your local-only registry/catalog JSON** (wherever your earlier override is hosted/intercepted), **not** the org-level registry.
* **For local Crew Gateway or server parameter overrides:** Put them in `~\.kiro\crew\config.local.json` and `~\.kiro\settings\mcp.json`.

### Exact Discovery Commands (Locate Your Previous Override on Disk)

Because Kiro has no single built-in local `registry.json` path, run these PowerShell commands first to pinpoint your Kiro Crew version, active governance state, and exact files from your earlier working override (substitute `~` / `$HOME` if running inside WSL, Linux, or macOS).

#### 1. Inspect Kiro Crew governance status, active policy, and config
```powershell
kirocrew --version
kirocrew doctor
kirocrew policy show
kirocrew config get agent.mcp_registry_mode
```
*Verification:* `kirocrew doctor` prints an `MCP Governance (enterprise)` section showing whether registry mode is active and the probe status of every configured MCP server.

#### 2. List all Kiro / Kiro Crew config files on disk
```powershell
Get-ChildItem -Path "$env:USERPROFILE\.kiro" -Recurse -File -ErrorAction SilentlyContinue |
  Select-Object FullName, LastWriteTime
```
*Verification:* Confirms exact paths for `config.json`, `config.local.json`, `.env`, `settings\mcp.json`, and `agents\kirocrew.json`.

#### 3. Find where your previously overridden server and any local registry/proxy references live
Replace `PREVIOUS_SERVER_NAME` with the server name you previously unblocked:
```powershell
$searchRoots = @(
  "$env:USERPROFILE\.kiro",
  "$env:APPDATA\Kiro",
  "$env:LOCALAPPDATA\Kiro",
  "$env:LOCALAPPDATA\kirocrew"
) | Where-Object { Test-Path $_ }

Get-ChildItem -Path $searchRoots -Recurse -Include *.json,*.yaml,*.yml,*.env,*.toml -ErrorAction SilentlyContinue |
  Select-String -Pattern "PREVIOUS_SERVER_NAME|mcp_registry|mcpRegistry|registry|kiro-core|kirocrew-core" |
  Select-Object Path, LineNumber, Line
```

Also check local DNS/proxy/cert overrides that could be serving a local registry JSON:
```powershell
Get-Content "C:\Windows\System32\drivers\etc\hosts" | Select-String -NotMatch "^\s*#|^\s*$"
Get-ChildItem Env: | Where-Object { $_.Name -match "KIRO|PROXY|SSL_CERT|MCP|REGISTRY" }
if (Test-Path "$env:USERPROFILE\.kiro\crew\.env") {
  Select-String -Path "$env:USERPROFILE\.kiro\crew\.env" -Pattern "PROXY|CERT|REGISTRY|URL"
}
```
*Verification:* Identifies the exact file path of your working local registry JSON (or local proxy/hosts mapping) and confirms how `PREVIOUS_SERVER_NAME` is declared.

#### 4. Check the exact server names and launch specs Kiro Crew is passing to the engine
```powershell
Get-Content "$env:USERPROFILE\.kiro\agents\kirocrew.json" | ConvertFrom-Json |
  Select-Object -ExpandProperty mcpServers | ConvertTo-Json -Depth 6
```
*Verification:* Check two critical details in this output:
* **Exact naming:** Your error reports `kiro-core`, `kiro-crew-computer`, `kiro-crew-guide`, and `kiro-crew-mate`, whereas upstream Kiro Crew commonly names its managed servers `kirocrew-core`, `kirocrew-computer`, `kirocrew-guide`, and `kirocrew-mate`. The registry `name` field must match the **exact string** reported in the error and agent spec.
* **Duplicate `kiro-core`:** Seeing `kiro-core` listed twice usually means it is declared in two active scopes (for example, both `~\.kiro\settings\mcp.json` and the agent spec or workspace `.kiro\settings\mcp.json`). Run the search in Step 3 for `kiro-core` to see both locations.

---

## 2. Recommended Change (Option A vs. Option B)

**Recommendation: Option A — Append the four filtered servers to your existing local registry/catalog JSON.**

* **Why Option A is cleaner:** It preserves your existing working override additively in one file, keeps your existing HTTPS/CA trust chain intact (Kiro rejects self-signed certs), and keeps the allowlist active for all other unapproved MCP servers.
* **Why Option B (repointing Kiro to a new registry) is riskier:** Kiro does not expose a native local `mcp_registry_url` config key to override an IAM Identity Center profile. Repointing locally requires setting up a new local HTTPS endpoint + CA-trusted certificate + hostname/proxy routing, which can easily break your previously working server if you don't merge it cleanly.

> **WARNING: Keep This Strictly Local and Keep TLS Verification Intact**
> Do **not** edit the MCP Registry URL in the AWS Kiro Console / Enterprise Controls (that changes policy for everyone on the profile), and do **not** disable TLS certificate verification globally. Serve any local catalog strictly on loopback (`127.0.0.1` / `localhost`) with a locally trusted CA certificate in the OS trust store.

### Option A (Recommended): Add the Filtered Servers to Your Existing Local Registry JSON

Open the local registry JSON file you located in Step 1 (`LOCAL_REGISTRY.json`). Match the exact top-level structure (`servers` array or object wrapper) and transport type (`packages` vs. `remotes`) already used by your previously working server.

#### Before (`LOCAL_REGISTRY.json`)
```json
{
  "servers": [
    {
      "name": "PREVIOUS_SERVER_NAME",
      "description": "Previously overridden server (KEEP UNCHANGED)",
      "version": "1.0.0",
      "remotes": [
        {
          "type": "streamable-http",
          "url": "http://127.0.0.1:PORT/mcp"
        }
      ]
    }
  ]
}
```

#### After (`LOCAL_REGISTRY.json` — additive only, preserving existing entries)

* **If your local registry uses `remotes` (loopback HTTP/SSE endpoints for Kiro Crew's managed servers):**
```json
{
  "servers": [
    {
      "name": "PREVIOUS_SERVER_NAME",
      "description": "Previously overridden server (KEEP UNCHANGED)",
      "version": "1.0.0",
      "remotes": [
        {
          "type": "streamable-http",
          "url": "http://127.0.0.1:PORT/mcp"
        }
      ]
    },
    {
      "name": "kiro-core",
      "description": "Kiro Crew core MCP server",
      "version": "1.0.0",
      "remotes": [
        {
          "type": "streamable-http",
          "url": "http://127.0.0.1:PORT_CORE/mcp"
        }
      ]
    },
    {
      "name": "kiro-crew-computer",
      "description": "Kiro Crew computer use MCP server",
      "version": "1.0.0",
      "remotes": [
        {
          "type": "streamable-http",
          "url": "http://127.0.0.1:PORT_COMPUTER/mcp"
        }
      ]
    },
    {
      "name": "kiro-crew-guide",
      "description": "Kiro Crew guide MCP server",
      "version": "1.0.0",
      "remotes": [
        {
          "type": "streamable-http",
          "url": "http://127.0.0.1:PORT_GUIDE/mcp"
        }
      ]
    },
    {
      "name": "kiro-crew-mate",
      "description": "Kiro Crew mate MCP server",
      "version": "1.0.0",
      "remotes": [
        {
          "type": "streamable-http",
          "url": "http://127.0.0.1:PORT_MATE/mcp"
        }
      ]
    }
  ]
}
```

* **If your local registry uses `packages` (`stdio` via `npm`, `pypi`, or `oci`):** Replace each `remotes` block above with a single-element `packages` array using the exact package identifier and arguments discovered in Step 1.4:
```json
    {
      "name": "kiro-core",
      "description": "Kiro Crew core MCP server",
      "version": "1.0.0",
      "packages": [
        {
          "registryType": "pypi",
          "identifier": "PACKAGE_IDENTIFIER_FROM_STEP_1_4",
          "version": "1.0.0",
          "transport": {
            "type": "stdio"
          }
        }
      ]
    }
```
*(Note: Kiro's registry schema only accepts `"npm"`, `"pypi"`, or `"oci"` for `registryType`, and `"streamable-http"` or `"sse"` for `remotes[].type`. Do not hardcode secrets in `headers` or `environmentVariables` — reference stored secrets via `secret://NAME` or `${ENV_VAR}`.)*

### Check Local `mcp.json` Declaration (Required in CLI V3 / KAS Registry Mode)

In registry mode, Kiro's V3/KAS engine skips entries in `~\.kiro\settings\mcp.json` that supply their own `command` or `url` instead of declaring `{"type": "registry"}`. If `kiro-core` (or any of the four servers) is also defined in `~\.kiro\settings\mcp.json` with a raw `command`/`url`, update only those entries to registry pointers (leaving your other working entries untouched):

#### Before (`~\.kiro\settings\mcp.json`)
```json
{
  "mcpServers": {
    "PREVIOUS_SERVER_NAME": {
      "type": "registry"
    },
    "kiro-core": {
      "command": "...",
      "args": ["..."]
    }
  }
}
```

#### After (`~\.kiro\settings\mcp.json`)
```json
{
  "mcpServers": {
    "PREVIOUS_SERVER_NAME": {
      "type": "registry"
    },
    "kiro-core": {
      "type": "registry"
    }
  }
}
```

*(Note on a known KAS bug: In some Kiro Crew versions running on KAS, wire-injected `customAgents` entries stripped `"type": "registry"` before registry resolution — tracked in `kirodotdev/Kiro#12231` and `kirodotdev/KiroCrew#34920`. If all four servers are listed in your local registry JSON and still show up in `accessModeFilteredServers`, check your Kiro Crew version and logs in Step 4.)*

### Option B (Only If You Do Not Have a Local Registry File Yet)

If Step 1 shows you do not yet serve a local registry JSON (meaning your earlier override used a different mechanism), repointing locally requires:
1. Downloading your organization's current registry JSON to a local file (e.g., `~\.kiro\local-registry.json`) and appending the four servers above so all org-approved servers remain intact.
2. Serving `local-registry.json` over HTTPS on `127.0.0.1` using a certificate signed by a local CA trusted in the Windows certificate store (or pointed to by `SSL_CERT_FILE`).
3. Routing **only** the registry hostname to `127.0.0.1` locally (via `hosts` or a local reverse proxy + `HTTPS_PROXY` in `~\.kiro\crew\.env`), leaving all AWS governance API endpoints untouched.

---

## 3. Backup and Rollback

### Backup Before Editing

Create a timestamped backup of your local registry file and Kiro / Kiro Crew config files before modifying anything:

```powershell
$ts = Get-Date -Format "yyyyMMdd-HHmmss"
$backupDir = "$env:USERPROFILE\.kiro-backup-$ts"
New-Item -ItemType Directory -Path $backupDir -Force | Out-Null

# Replace with the exact path discovered in Step 1.3
$localRegistryPath = "C:\PATH\TO\YOUR\LOCAL_REGISTRY.json"

$filesToBackup = @(
  $localRegistryPath,
  "$env:USERPROFILE\.kiro\settings\mcp.json",
  "$env:USERPROFILE\.kiro\crew\config.json",
  "$env:USERPROFILE\.kiro\crew\config.local.json"
)

foreach ($f in $filesToBackup) {
  if (Test-Path $f) {
    $dest = Join-Path $backupDir (Split-Path $f -Leaf)
    Copy-Item -Path $f -Destination $dest -Force
  }
}

Get-ChildItem $backupDir
```
*Verification:* `Get-ChildItem $backupDir` lists every backed-up JSON file with a non-zero file size. You can also take a full Crew archive backup from the dashboard under **Settings → General → Import / Export**.

### Rollback Procedure

If anything breaks or your previously working server stops initializing, restore the exact pre-edit files and restart the Gateway:

```powershell
# Set to your exact backup folder path and registry path
$backupDir = "$env:USERPROFILE\.kiro-backup-YYYYMMDD-HHMMSS"
$localRegistryPath = "C:\PATH\TO\YOUR\LOCAL_REGISTRY.json"

Copy-Item (Join-Path $backupDir (Split-Path $localRegistryPath -Leaf)) $localRegistryPath -Force
if (Test-Path "$backupDir\mcp.json")          { Copy-Item "$backupDir\mcp.json"          "$env:USERPROFILE\.kiro\settings\mcp.json" -Force }
if (Test-Path "$backupDir\config.json")       { Copy-Item "$backupDir\config.json"       "$env:USERPROFILE\.kiro\crew\config.json" -Force }
if (Test-Path "$backupDir\config.local.json") { Copy-Item "$backupDir\config.local.json" "$env:USERPROFILE\.kiro\crew\config.local.json" -Force }
```
Then restart Kiro Crew (Step 4) and run `kirocrew doctor` to confirm your original state is restored.

---

## 4. Reload / Restart, Verification, and Log Inspection

Kiro fetches the MCP registry at startup and every 24 hours, and a server that failed in an existing chat stays failed for that chat — so you must **fully restart the Gateway** and test in a **new chat**.

### 1. Validate JSON Syntax Before Restarting
```powershell
Get-Content "C:\PATH\TO\YOUR\LOCAL_REGISTRY.json" -Raw | ConvertFrom-Json | Out-Null
Get-Content "$env:USERPROFILE\.kiro\settings\mcp.json" -Raw | ConvertFrom-Json | Out-Null
```
*Verification:* Both commands exit silently with no JSON parse errors.

### 2. Restart Kiro Crew
* **Kiro Crew Desktop App (Windows):** Open **Settings → About → Restart gateway**, or fully quit the desktop app (including the system tray icon) and relaunch it. *(Note: `kirocrew restart` exits with a refusal on Windows or when the desktop app supervises the Gateway.)*
* **WSL / Linux / macOS service:**
```bash
kirocrew restart
```
* **Foreground Gateway (manual):** Stop the running process (`Ctrl+C`) and start again with `kirocrew gateway`.

*Verification:* Wait up to 60 seconds on first startup for MCP server initialization to settle.

### 3. Verify Server Initialization
1. Run the built-in health probe:
```powershell
kirocrew doctor
```
*Verification:* The `MCP Governance (enterprise)` and MCP server sections report `kiro-core`, `kiro-crew-computer`, `kiro-crew-guide`, `kiro-crew-mate`, and your previously working server without filtered/error states.

2. In the Kiro Crew dashboard, open **Customize → MCP Servers** (or **Agent Capabilities → Integrations (MCP)** on versions before 0.13.0) and click **Probe All**.
*Verification:* Each server shows **Connected** / **Online** (or passes when called in chat for registry pointers that the dashboard does not probe directly).

3. Open a **new chat session** and trigger a Crew tool (for example, listing tasks/skills or checking cron/mate tools) to confirm the tools actually execute.

### 4. Read Logs If Any Server Still Fails
* **Tail Kiro Crew Gateway logs:**
```powershell
kirocrew logs -n 500
kirocrew logs -f
```
Filter specifically for registry filtering decisions:
```powershell
kirocrew logs -n 500 | Select-String -Pattern "filtered by this MCP registry|accessModeFilteredServers|unresolvedRegistryServers|mcp\.registry|kiro-core|kiro-crew"
```
* **Verbose foreground debug output** (if you stop the app/service and run manually):
```powershell
kirocrew gateway -vv
```
* **Kiro IDE logs** (if you also inspect MCP from Kiro IDE): Open the **Kiro panel → Output tab → Kiro - MCP Logs**.
* **Export a redacted diagnostic bundle** if you need to inspect crash/startup logs together:
```powershell
kirocrew doctor --bundle
```