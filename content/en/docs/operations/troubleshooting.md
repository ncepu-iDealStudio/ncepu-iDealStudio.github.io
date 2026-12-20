---
title: Troubleshooting
weight: 5
icon: book
translationKey: ops-troubleshooting
summary: 4xx / 5xx responses, certificate warnings, reload not taking effect
---

# Troubleshooting

<div class="admon">
<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="9"/><path d="M12 8v5M12 16h.01"/></svg>
<div>Find the row matching the symptom first, then start with the first step. Most problems can be located with three commands: <code>service status</code>, <code>config validate</code> and <code>logs query --kind error</code>.</div>
</div>

## 1 Startup and access

| Symptom | Cause | First step |
| --- | --- | --- |
| Port in use on startup | 80/443 is taken by IIS, another web server or a proxy | `netstat -ano \| findstr :80` to find the PID → stop it or change `listen` |
| Message that it is already running | An old instance is still alive, or `fast-https.pid` is left over | `fast-https.exe stop`; delete the pid file after confirming no process is running |
| Works locally, not from outside | Windows Firewall or the cloud security group does not allow it | `netsh advfirewall firewall add rule ... localport=80` |
| The `Server` header is not Fast-Https | Another program is answering the request | Check port ownership; `curl.exe -I http://127.0.0.1/` |
| Service started but the desktop app says it is not running | Desktop app and main program are in different folders, or use different working directories | Put both executables in the same folder and start from there |

## 2 Sites and status codes

| Status | Meaning | What to check |
| --- | --- | --- |
| 403 | Directory unreadable, or the IP is blacklisted | Check `safe --reason blacklist`; check the directory ACL |
| 404 | File missing or wrong `root` | Confirm the absolute `root` path and that `index` matches |
| 421 | With `host_check: enforce`, the Host matched no site | Add `server_name`, or set `host_check` back to `warn` |
| 429 | Rate limit triggered | `safe --reason rate_limit`; tell an attack from a threshold that is too low |
| 401 | Basic authentication failed | Check `auth.user` / `auth.pswd`; credentials are stored in plain text |
| 500 / 502 | Upstream unreachable or returned an error | `error.log` plus the upstream's own logs; try `curl.exe -I` directly against the upstream |

## 3 Reverse proxy

| Symptom | Cause |
| --- | --- |
| A static 404 instead of forwarding | `proxy_pass` lacks the `http://` prefix and is treated as `local` |
| Upstream receives `Host: 127.0.0.1:9000` | Host defaults to the upstream address; add `proxy_set_header Host $host` |
| Upstream keeps redirecting to http | `X-Forwarded-Proto` is missing; set it to `https` |
| WebSocket handshake fails | The upstream does not handle `Upgrade` properly, or a front layer does not support it; test against the upstream directly |
| The proxy loops to itself | `proxy_pass` points back to local port 80/443 |

## 4 HTTPS and certificates

| Symptom | Fix |
| --- | --- |
| Browser says "Your connection is not private" | Normal for a self-signed certificate; import the local CA, see [Serve a site over HTTPS](/docs/tutorial/https-access/) |
| reload reports `ssl_certificate not found` | The certificate has not been generated yet; run `start` once |
| Certificate mismatch after changing the domain | `server_name` and the certificate domain differ; regenerate or replace the certificate |
| ACME keeps failing | DNS resolution, 80/443 reachability or rate limits; test with `staging` first |
| Certificate expiry | `cert list` shows days left; renew manually or check whether ACME was disabled |

## 5 Configuration

| Symptom | Fix |
| --- | --- |
| Configuration change has no effect | Validate with `config validate`, then restart: on Windows `service reload` is not supported, so run `stop` + `start`; on Linux use `service reload` |
| Behaviour unchanged after reload | Check `system.log` to see whether reload really succeeded; the desktop app's "Reload config" performs stop-then-start on Windows |
| Validation fails after editing by hand | Usually a stray comma, a `proxy_pass` without a scheme, or a malformed `blaklist` section |
| Configuration messed up, want to roll back | `config versions` → `config rollback --version vNNN --yes` |
| Desktop app saved but the page did not change | Check the result and configuration version under Operations; failures give a specific reason |

## 6 Logs and cache

| Symptom | Fix |
| --- | --- |
| Log files grew very large | Main logs do not rotate; set up a scheduled archive, see [Viewing and managing logs](/docs/operations/logs/) |
| Logs have no record of the request | Confirm the request reached this process (check the `Server` header); confirm the `log_root` directory |
| Page still shows old content after an update | The proxy cache has not expired; clear the cache directory or shorten `valid` |
| `diagnose` reports monitor stale | Monitor is not running or is writing late; does not affect the main service, safe to ignore |

## 7 What to include when reporting a problem

Attach the following when reporting a problem; it saves a round of back-and-forth:

- `fast-https.exe version` and the Windows version (`winver`)
- The command that failed and its full output (redacted)
- `fast-https.exe config show` (secrets are already redacted)
- An excerpt of `logs query --kind error --since 30m --json`
- `netstat -ano | findstr :443` for the ports involved

## Related pages

- [Starting and stopping the service](/docs/operations/start-stop/) — read this next
- [Operations](/docs/operations/) — back to the whole section
