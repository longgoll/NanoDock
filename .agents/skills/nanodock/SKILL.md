---
name: nanodock
description: Work with NanoDock, the lightweight WSL2-based Docker Engine replacement on Windows. Use when running Docker commands, Dev Containers, Testcontainers, or troubleshooting container/WSL2 issues on a machine using NanoDock instead of Docker Desktop.
---

# NanoDock Agent Skill

NanoDock is a zero-idle-footprint Docker Engine for Windows 10/11 backed by an Alpine WSL2 micro-distro and a Rust daemon (`core-daemon`).

## Core Principles

- **Do NOT look for Docker Desktop.** NanoDock replaces Docker Desktop completely via `\\.\pipe\docker_engine` on Windows and `/mnt/wsl/nanodock/docker.sock` inside WSL2.
- **Run standard `docker` and `docker compose` commands normally.** NanoDock is drop-in compatible and translates Windows bind-mount paths (`C:\...` -> `/mnt/c/...`) automatically.
- **Expect Auto-Hibernate.** When idle, NanoDock stops `dockerd` and terminates the `nanodock` WSL2 distro to reach 0 MB idle RAM. Seeing `nanodock` as `Stopped` in `wsl -l -v` is normal—any `docker` command or `nanodock start` wakes it in ~0.5s.

## Diagnostic & Lifecycle Commands

Prefer `--json` when inspecting state programmatically:

```powershell
nanodock status --json   # Engine state (Sleeping/Starting/Running/Stopping), active_streams, vhdx_size_bytes
nanodock doctor --json   # Structured health checks (WSL2, distro, pipes, docker CLI, credsStore, .wslconfig)
nanodock start           # Start core-daemon (if needed) and wake the WSL2 engine
nanodock stop            # Gracefully hibernate the WSL2 engine
nanodock trim            # Reclaim unused .vhdx disk space (fstrim / compact)
nanodock logs 100        # Recent core-daemon and dockerd logs
```

## Troubleshooting Checklist

1. If `docker` fails to connect to `\\.\pipe\docker_engine`, run `nanodock doctor --json` and `nanodock start`.
2. If `doctor` reports a pipe ownership conflict, check if Docker Desktop is running and ask the user to close it.
3. If `doctor` warns about `credsStore: desktop`, inform the user to fix it in **NanoDock → Settings → System & CLI Integration** (or update `~/.docker/config.json`).
