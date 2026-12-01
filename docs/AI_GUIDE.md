# Using NanoDock with AI Coding Assistants

Because **NanoDock** is a newer, lightweight alternative to Docker Desktop on Windows, many AI coding assistants (Cursor, Claude Code, Antigravity, Windsurf, GitHub Copilot, etc.) do not yet know about it and may mistakenly try to troubleshoot or launch **Docker Desktop**.

This guide gives you a ready-to-copy prompt and documents how AI agents should interact with NanoDock.

---

## Quick Copy-Paste Prompt

If your AI assistant is confused about Docker on your Windows machine, paste this into your chat (or use the **Copy AI Context** button in **NanoDock → Settings → System & CLI Integration**):

```text
I am running NanoDock on Windows instead of Docker Desktop.
- NanoDock provides a 100% compatible Docker Engine via `\\.\pipe\docker_engine` (and `/mnt/wsl/nanodock/docker.sock` inside WSL2).
- Do NOT look for or ask me to start Docker Desktop.
- Use standard `docker` and `docker compose` CLI commands as usual.
- NanoDock auto-hibernates its WSL2 micro-distro (`nanodock`) to 0 MB RAM when idle and auto-wakes in ~0.5s on the first `docker` command. A `Stopped` WSL2 distro state is normal, not a crash.
- Use `nanodock status --json`, `nanodock doctor --json`, `nanodock start`, `nanodock stop`, `nanodock trim`, and `nanodock logs` if you need to inspect or manage the engine.
```

---

## Rules for AI Coding Agents

1. **Use standard `docker` / `docker compose` commands.**
   NanoDock intercepts `\\.\pipe\docker_engine` and ships a `docker.exe` shim if no external `docker.exe` is installed. Standard commands (`docker ps`, `docker compose up -d`, `docker build`, Testcontainers, VS Code Dev Containers) work out of the box.
2. **Do not assume `Stopped` WSL2 distro means failure.**
   NanoDock shuts down `dockerd`/`containerd` and terminates the `nanodock` WSL2 distro after `idle_timeout_secs` (default `180s`) of inactivity. Running any `docker` command or `nanodock start` wakes it automatically.
3. **Windows bind mounts work directly.**
   `core-daemon` translates Windows paths like `C:\Users\dev\app` to `/mnt/c/Users/dev/app` in container creation requests. No manual path rewriting is needed unless running inside a WSL2 shell.
4. **Diagnose with `nanodock doctor --json` and `nanodock status --json`.**
   Before guessing why a container command failed, run:
   - `nanodock status --json` — check if `core-daemon` is reachable and whether the engine is `Sleeping` or `Running`.
   - `nanodock doctor --json` — check WSL2 runtime, `nanodock` distro registration, `\\.\pipe\docker_engine` ownership (e.g. conflict with Docker Desktop), `docker.exe` CLI availability, `credsStore` warnings, and `.wslconfig`.
   - `nanodock logs 100` — inspect recent `core-daemon` and `dockerd` logs.

---

## Common Troubleshooting

| Symptom | Likely Cause | Fix |
| --- | --- | --- |
| `docker` hangs or says pipe not found | `core-daemon` is not running | Run `nanodock start` or launch NanoDock from the Start Menu. |
| Pipe ownership conflict | Docker Desktop is also running | Quit Docker Desktop; NanoDock needs `\\.\pipe\docker_engine`. |
| Image pull credential error | `credsStore` set to `desktop` in `~/.docker/config.json` | Fix in **Settings → System & CLI Integration** (or switch `credsStore` to `wincred` / remove `desktop`). |
| WSL2 distro missing or fails to start | WSL2 not enabled or `nanodock` distro not imported | Run `wsl --status`, or launch NanoDock UI once to bootstrap the Alpine micro-distro. |
| Virtual disk `.vhdx` growing large | Unused images/volumes or pending trim | Run `docker system prune` followed by `nanodock trim`. |
