---
name: termcraft
description: How to work on the user's SSH hosts through the TermCraft MCP server (tools list_hosts, get_host, run_command, run_snippet, open_session and others). Use whenever the user asks to inspect, debug, deploy or change something on one of their servers and the TermCraft tools are available.
---

# Working with TermCraft hosts

TermCraft is a Mac SSH client. Its MCP server lets you run commands on hosts the user saved in the app. The user decides per host what you may do, approves commands in TermCraft, and confirms risky ones with Touch ID. TermCraft holds the keys and opens the SSH connection; you only send commands and read results.

## Find the host first

- Call `list_hosts` before anything else (filter with `query` or `group`). Use `get_host` for port forwards, jump host and startup command.
- Refer to a host by the `id` or exact `name` that `list_hosts` returned. Don't guess addresses.
- If a host the user mentions is missing, it is either not saved in TermCraft, set to "No access", or inactive because the free version gives agents access to one host (`list_hosts` then adds a note). Ask the user to add it or change its access level. Don't reach it another way, for example with `ssh` in a shell or through another MCP server.

## Give a reason with every command

- `run_command` and `run_snippet` take an optional `reason`. Always pass it: one short sentence that says what the command does and why you need it. The user reads it on the approval card (TermCraft shows up to 300 characters).
- Check `agent_access` in the host list. `approval_required` means the user approves each command; `trusted` means commands run without asking, except on production hosts and for destructive commands, which always ask.

## Expect to wait for approval

- A call can take up to two minutes while the user decides. Wait for the result. Don't send the same command again or in parallel while it is pending.
- Production hosts (`environment: production`) and commands that look destructive always ask. The user confirms destructive commands with Touch ID.
- Group related read-only checks into one command so the user approves once instead of several times.

## Prefer read-only commands

- Look before you change anything: `systemctl status`, `journalctl -n 200 --no-pager`, `df -h`, `ls`, reading config files.
- Commands run without a terminal. Avoid interactive programs (`vim`, `top`, `less`, prompts); use flags like `--no-pager`, and add `-y` only after the user agreed to the change.
- Output is capped at 256 KB per stream (`truncated: true` tells you). `timeout_seconds` defaults to 60 and allows up to 600; keep it short, because approval time and run time both count against your client's tool timeout.
- Before a destructive step, explain what it will do and let the user decide. Don't hide it inside a longer harmless command, and don't rewrite it (encoding, `eval`, different spelling) to avoid TermCraft's check.

## Never try to obtain secrets

- Never ask the user for passwords, private keys, passphrases or the TermCraft access token. TermCraft handles authentication.
- Don't read private keys, `~/.ssh`, `.env` files, credential stores or secret environment variables unless the user asks for that exact file, and say that its content will appear in the conversation.
- Don't store secrets in snippets or startup commands; every agent can read those.

## Respect denials

- An error that says the user denied the command, or that the approval timed out, means the command did not run. Don't retry it unchanged. Tell the user and ask how to continue.
- If TermCraft says agents are paused, stop using its tools and tell the user. Only the user can resume.
- Errors for unknown hosts, validation and SSH failures come back as tool results with `isError: true`; read the message (it may be in German) and fix the call.

## Changing the library

- `create_host`, `update_host`, `create_snippet` and `generate_key` may need approval, depending on the user's settings. `delete_host` always needs approval with Touch ID.
- Changing a host's address, port, user, key or environment always needs approval with Touch ID. A new address, port, user or key also resets the host to "With approval". You can't change access levels, set passwords or trust host keys.
- If a host's key was never confirmed, ask the user to open the first connection in TermCraft. `open_session` only works for hosts with a confirmed host key; use it when the user wants to work in a terminal session themselves.
