---
title: Starting and stopping the service
weight: 1
icon: zap
translationKey: ops-start-stop
summary: First start, restarting after configuration changes, auto-start on boot
---

# Starting and stopping the service

<div class="admon">
<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="9"/><path d="M12 8v5M12 16h.01"/></svg>
<div>On Windows, <code>fast-https.exe start</code> <b>moves into the background by default</b>: the parent process returns once the ports are ready and the service keeps running, writing to <code>logs\daemon.log</code> and the four log files. To watch the startup output in the foreground, run <code>set FASTHTTPS_FOREGROUND=1</code> before <code>start</code>.</div>
</div>

## 1 Four ways to start and stop

| Method | Start | Stop | Good for |
| --- | --- | --- | --- |
| Desktop app | Monitor Center → "Start service" | "Stop service"; choosing "Quit" when closing the desktop app also stops the service ("Hide to tray" keeps it running) | Everyday use, watching metrics |
| Foreground command line | `set FASTHTTPS_FOREGROUND=1` then `fast-https.exe start` | In another terminal, `fast-https.exe stop` (in the same window, `Ctrl+C` reloads the configuration, it does not stop the service) | Debugging, watching startup logs |
| Task Scheduler | Runs automatically at boot or sign-in | `fast-https.exe stop` or disable the task | Unattended servers |
| Shortcut | Points to a `.cmd` that runs `start` | `fast-https.exe stop` | Quick demos |

## 2 Starting from the command line

```bat
cd /d "C:\Program Files\Fast-Https"
fast-https.exe start
```

Startup runs through these steps in order: load the main configuration → merge the sites in `conf.d` → initialise the cache → load or generate the local certificate → listen on the ports. The first start issues certificates on the spot when none exist yet, so it is a little slower than later starts.

![Startup log: loading site snippets, initialising cache and certificates, listening on 0.0.0.0:80 and 0.0.0.0:443](/assets/images/docs/operations/start-log.png)

## 3 Stopping

```bat
fast-https.exe stop
```

- `stop` reads `fast-https.pid`, finds the process and ends it, then removes the pid file.
- If the process is not running, `stop` prints a notice and cleans up a stale pid file without failing.
- `Ctrl+C` **reloads the configuration** (`SIGINT`); it does not stop the service, even in the foreground. Always use `fast-https.exe stop` to stop it.
- If the process is stuck and `stop` does nothing, run `taskkill /IM fast-https.exe /F` and delete the remaining `fast-https.pid` by hand.

## 4 The right way to restart

Validate the configuration first, then make it take effect. Windows cannot deliver a hot-reload signal to the service from another window, so stop and start it:

```bat
fast-https.exe config validate
fast-https.exe stop
fast-https.exe start
```

On Windows, `reload` / `service reload` fails with `not supported by windows` because the signal cannot be delivered across processes; the desktop app's "Reload config" button performs the same stop-then-start automatically. On Linux, `fast-https.exe service reload` reloads in place without a restart.

## 5 Auto-start on boot

Create a startup task with Task Scheduler; the exact command is in [Windows installation](/docs/install/windows/). Two points matter:

- Always `cd /d` into the installation folder first, otherwise configuration and logs end up elsewhere.
- The task account must be able to write to the installation folder (the installer grants Users write access; SYSTEM can write by default).

## 6 Common startup failures

| Message | Cause and fix |
| --- | --- |
| `bind: Only one usage of each socket address` | Port 80/443 is in use. Find the PID with `netstat -ano \| findstr :80`, stop that process or change `listen` |
| Already running / pid exists | Run `stop` first; after confirming no other instance is running, delete `fast-https.pid` |
| `config validate` reports errors | Fix the JSON as directed (usually brackets and commas, or a `proxy_pass` without a scheme) |
| Exits right after starting with no output | Check `logs\daemon.log`, `logs\system.log` and `logs\error.log`; security software may also be blocking it |
| Starts but is unreachable from outside | Windows Firewall or the cloud security group is not allowing 80/443 |

## Related pages

- [Checking service status](/docs/operations/status-check/) — read this next
- [Troubleshooting](/docs/operations/troubleshooting/) — check here first when something fails
- [Operations](/docs/operations/) — back to the whole section
