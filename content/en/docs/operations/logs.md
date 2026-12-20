---
title: Viewing and managing logs
weight: 3
icon: doc
translationKey: ops-logs
summary: Troubleshooting, traffic statistics, growing log files
---

# Viewing and managing logs

<div class="admon">
<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="9"/><path d="M12 8v5M12 16h.01"/></svg>
<div>Logs are JSON lines in four streams: <code>access</code>, <code>error</code>, <code>system</code> and <code>safe</code>. <code>logs query</code> reads one stream per call and filters by domain, status code, method, path prefix and time window.</div>
</div>

## 1 Where the files live

```bat
cd /d "C:\Program Files\Fast-Https"
fast-https.exe config path
```

| File | Contents |
| --- | --- |
| `logs\access.log` | One line per request: IP, time, method, path, Host, status, bytes, UA |
| `logs\error.log` | Errors and warnings: configuration, certificates, upstream failures and more |
| `logs\system.log` | Lifecycle events: start, stop, reload, ACME requests |
| `logs\safe.log` | Security events: `blacklist` / `rate_limit` / `location_limit` / `waf` |

![The logs folder in the extracted package: access.log records every request, system.log records start and stop, safe.log records blacklist and WAF hits](/assets/images/docs/operations/logs-dir.png)

## 2 Common queries

```bat
fast-https.exe logs query --kind access --since 30m --status 5xx
fast-https.exe logs query --kind access --domain demo.local --path-prefix /api/ --limit 50
fast-https.exe logs query --kind error --since 2h
fast-https.exe logs query --kind safe --reason waf --since 1h
fast-https.exe logs query --kind system --limit 100
```

| Option | Description |
| --- | --- |
| `--kind` | Required; one stream per call |
| `--since` / `--until` | Relative duration such as `30m`, `1h`, `7d` |
| `--status` | `500`, `4xx` or a range such as `400-499` |
| `--domain` / `--method` / `--path-prefix` | Filter by field; can be combined |
| `--level` / `--reason` | Error level, security event reason |
| `--limit` | Default 100; values above 1000 are capped at 1000 |

Without `--json` the output is human-readable; add `--json` to feed Excel or scripts.

## 3 Desktop log page

![Log page: four streams, filters for status code, Host and path prefix, newest first](/assets/images/docs/operations/log-page.png)

The page shows the latest page by default and offers refresh; its filters map one to one to the `logs query` options.

## 4 Rotation and cleanup (do it yourself on Windows)

<div class="admon">
<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="9"/><path d="M12 8v5M12 16h.01"/></svg>
<div>The four log files <b>do not rotate by size or by day</b>. For long-running services you must archive them yourself, or they keep growing. Linux packages ship <code>/etc/logrotate.d/fast-https</code>; the Windows approach on this page is for installer and zip deployments.</div>
</div>

Schedule a daily archive with Task Scheduler (sample script, adjust paths to your installation). The four files are held open by the main program, so moving them with `Move-Item` while the service runs fails because the file is in use; use copy-then-truncate instead:

```powershell
$root = 'C:\Program Files\Fast-Https\logs'
$arc  = 'C:\Program Files\Fast-Https\logs\archive'
New-Item -ItemType Directory -Force -Path $arc | Out-Null
$stamp = Get-Date -Format 'yyyyMMdd'
foreach ($f in 'access','error','system','safe') {
  $src = Join-Path $root "$f.log"
  if ((Test-Path $src) -and (Get-Item $src).Length -gt 0) {
    Copy-Item $src (Join-Path $arc "$f-$stamp.log") -Force
    Clear-Content $src -Force
  }
}
Get-ChildItem $arc -Filter '*.log' | Where-Object { $_.LastWriteTime -lt (Get-Date).AddDays(-30) } | Remove-Item -Force
```

- After the copy the original is cleared; the process keeps appending through its open handle, so no handle is lost. Moving the file while the service runs is refused.
- Run it at a quiet hour (early morning) to avoid colliding with log writes.
- On Windows you can compress old files to save more space.

## 5 What to look for in the logs

| Problem | Check first |
| --- | --- |
| Site 404 / 403 | `access`: find the matched Host and path, then compare with the site `root` and `location` |
| API 502 / 500 | `error`: look for upstream connection errors and check the upstream's own logs |
| Sudden burst of 429 | `safe --reason rate_limit`: tell an attack from a threshold that is too low |
| Certificate not taking effect | `system`: check the ACME / certificate loading records |
| Configuration change not taking effect | `system`: check whether reload succeeded; the reason is usually on the next lines |

## 6 Notes

- Logs may contain sensitive data (paths, UA, query strings). Redact them before handing logs to anyone outside.
- `logs query` only filters fields; it does not accept expressions or SQL.
- Before deleting logs, make sure no external collector is reading these files.

## 7 Quick filtering on the command line (findstr)

For a quick look you can filter JSON lines with `findstr` directly, without running the query command. This selects every 404 request:

```bat
cd /d "C:\Program Files\Fast-Https"
findstr "404" logs\access.log
```

![findstr on access.log: path, status, user_agent and time are visible at a glance, handy for locating a single status code](/assets/images/docs/operations/findstr-filter.png)

When you need to combine domain, time window or path prefix filters, prefer `fast-https.exe logs query`: it parses each record before filtering, so a `404` is not matched inside a timestamp or a byte count.

## Related pages

- [Backing up and restoring configuration](/docs/operations/backup-restore/) — read this next
- [Troubleshooting](/docs/operations/troubleshooting/) — check here first when something fails
- [Operations](/docs/operations/) — back to the whole section
