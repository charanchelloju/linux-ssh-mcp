# linux-ssh-mcp

A Model Context Protocol (MCP) server that gives AI assistants like Claude Desktop or VS Code Copilot Chat secure SSH access to any Linux server.

Built on top of the [`ssh2`](https://github.com/mscdex/ssh2) library, so it works with any standards-compliant SSH server (Ubuntu, RHEL, Debian, Alpine, Amazon Linux, *BSD, macOS, Windows OpenSSH).

## Features

- **Password or key-based authentication** (with optional passphrase)
- **Run any shell command** on the remote server (`apt`, `systemctl`, `tail`, anything)
- **SFTP file transfer** — upload, download, and list remote directories
- **Multiple concurrent connections** via named connection IDs
- **Configurable timeouts** for long-running commands
- **Works with Claude Desktop, VS Code Copilot, Cursor, and any MCP-compatible client**

## Prerequisites

- Node.js 18 or higher
- npm
- Network access and SSH credentials for the target server(s)

## Installation

```bash
git clone <repo-url> linux-ssh-mcp
cd linux-ssh-mcp
npm install
npm run build
```

This produces `build/index.js` — the MCP server entry point.

## Configuration

### Claude Desktop

Open Claude Desktop → Settings → Developer → Edit MCP configuration, and add:

```json
{
  "mcpServers": {
    "ssh": {
      "command": "node",
      "args": ["/absolute/path/to/linux-ssh-mcp/build/index.js"],
      "env": {
        "NODE_NO_WARNINGS": "1"
      }
    }
  }
}
```

### VS Code (Copilot Chat / MCP extension)

Add to `%APPDATA%\Code\User\mcp.json` (Windows) or `~/.config/Code/User/mcp.json` (Linux/macOS):

```json
{
  "servers": {
    "ssh": {
      "type": "stdio",
      "command": "node",
      "args": ["/absolute/path/to/linux-ssh-mcp/build/index.js"]
    }
  }
}
```

> Replace `/absolute/path/to/linux-ssh-mcp/build/index.js` with the path on your machine.

## Available Tools

### `ssh_connect`

Establish an SSH connection to a remote server.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `host` | string | yes | Hostname or IP address |
| `username` | string | yes | SSH username |
| `password` | string | no* | SSH password |
| `privateKeyPath` | string | no* | Path to private key file (supports `~` expansion) |
| `passphrase` | string | no | Passphrase for the private key |
| `port` | number | no | SSH port (default `22`) |
| `connectionId` | string | no | Unique identifier for the connection (auto-generated if omitted) |

\* Either `password` or `privateKeyPath` must be provided.

Returns the `connectionId` to use with subsequent calls.

### `ssh_exec`

Execute a shell command on the remote server.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `connectionId` | string | yes | ID from `ssh_connect` |
| `command` | string | yes | Shell command to execute |
| `cwd` | string | no | Working directory |
| `timeout` | number | no | Timeout in milliseconds (default `60000`) |

Returns exit code, stdout, and stderr.

### `ssh_upload_file`

Upload a local file to the remote server via SFTP.

| Parameter | Type | Required |
|-----------|------|----------|
| `connectionId` | string | yes |
| `localPath` | string | yes |
| `remotePath` | string | yes |

### `ssh_download_file`

Download a remote file to the local machine via SFTP.

| Parameter | Type | Required |
|-----------|------|----------|
| `connectionId` | string | yes |
| `remotePath` | string | yes |
| `localPath` | string | yes |

### `ssh_list_files`

List files in a remote directory.

| Parameter | Type | Required |
|-----------|------|----------|
| `connectionId` | string | yes |
| `remotePath` | string | yes |

Returns an array of `{ filename, isDirectory, size, lastModified }`.

### `ssh_disconnect`

Close an SSH connection.

| Parameter | Type | Required |
|-----------|------|----------|
| `connectionId` | string | yes |

## Usage Examples (with an AI assistant)

```
Connect to my server at 192.0.2.10 as user "alice" using my key at ~/.ssh/id_ed25519
```

```
Run "df -h" on the server and tell me which mount is fullest
```

```
Show me the last 100 lines of /var/log/nginx/error.log
```

```
Upload my local ./dist folder to /var/www/html, then restart nginx
```

```
Check whether the systemd unit "myapp.service" is active, and show me its last 50 log lines
```

```
Disconnect the SSH session
```

## Notes & Caveats

- **No interactive TTY.** Commands that need a PTY (`vim`, `top`, `htop`, `nano`) won't work. Use non-interactive equivalents (`cat`, `ps aux`, `free -m`, `sed -i`).
- **Sudo with password prompts.** Passwordless sudo (`NOPASSWD` in sudoers) works directly. If sudo prompts for a password, pipe it in: `echo 'yourpass' | sudo -S <command>`.
- **Long-running commands.** Default timeout is 60s. Pass a larger `timeout` for `apt upgrade`, large file operations, etc.
- **Multiple servers.** You can hold multiple connections open at once — just give each a different `connectionId`.

## Security

- Prefer **key-based authentication** over passwords.
- Store private keys with `chmod 600` on Unix, restricted ACLs on Windows.
- Never commit credentials. Use `.env` (gitignored) or your MCP client's secret-handling mechanism.
- Limit SSH access on the remote server to specific source IPs where possible.
- Keep the target server's OpenSSH up to date.

## Troubleshooting

| Symptom | Fix |
|---------|-----|
| `node` not found | Install Node.js 18+ and ensure it's on PATH |
| Build fails | Run `npm install`, then `npm run build` |
| `Connection refused` | Verify the SSH daemon is running and the port is correct |
| `Authentication failed` | Check username/password or key path; confirm key is authorized on the server |
| `StrictModes` failure on key auth | On the server: `chmod 700 ~ ~/.ssh && chmod 600 ~/.ssh/authorized_keys` |
| `Command execution timed out` | Pass a larger `timeout` to `ssh_exec` |
| Claude Desktop doesn't see the tools | Ensure the `args` path is absolute, then restart Claude Desktop |

## Development

```bash
npm run build   # compile TypeScript -> build/
npm start       # run the compiled server
npm run dev     # run directly via ts-node (no build step)
```

Source lives in [`src/index.ts`](src/index.ts).
