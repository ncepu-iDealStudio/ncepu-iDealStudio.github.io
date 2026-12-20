---
title: Checking service status
weight: 2
icon: gauge
translationKey: ops-status
summary: Suspect the service is down, a port is unreachable, or the state looks wrong
---

# Checking service status

<div class="admon">
<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="9"/><path d="M12 8v5M12 16h.01"/></svg>
<div>Three levels of status: <code>service status</code> checks the process and ports, <code>runtime status</code> shows the runtime snapshot, and <code>diagnose</code> runs a consistency self-check. The desktop Monitor Center is the same data in graphical form.</div>
</div>

## 1 service status: check this first

```bat
cd /d "C:\Program Files\Fast-Https"
fast-https.exe service status
```

![service status: running, listening ports reachable, version at a glance](/assets/images/docs/operations/service-status.png)

| Field | How to read it |
| --- | --- |
| State | `running`: process alive and at least one configured port reachable; `degraded`: process alive but no port reachable; `stopped`: no process (with `stale_pid` when a pid file is left over); `unknown`: evidence contradicts itself (for example no process but a port is reachable) |
| Port reachability | `ports` probes each configured port; `reachable: false` means that port is not listening (`running` only requires one reachable port) |
| Version | `version` comes from `/runtime` (compare it with the installer version to confirm the new binary is in use); omitted when the service is not running |

## 2 status: process check only

```bat
fast-https.exe status
```

Reads `fast-https.pid` to decide whether the process exists: when alive it prints `fast-https is running, pid N` and returns 0, otherwise non-zero. It has no `--json` and does not report site counts, certificate counts or request counters. For a runtime snapshot use `service status --json`, `runtime status --json` / `runtime stats --json`, or the desktop Monitor Center.

## 3 diagnose: consistency self-check

```bat
fast-https.exe diagnose
```

Checks whether the service is running, whether the configuration parses, whether the on-disk configuration is newer than the pid (`config_drift`), whether certificates are valid, whether ports are reachable, whether there are errors in the last hour, the `/runtime` and Monitor state, and whether the state directory is ready — useful when the configuration looks fine but something is off.

<div class="admon">
<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="9"/><path d="M12 8v5M12 16h.01"/></svg>
<div>If you see <code>monitor warning: monitor status file is stale</code>, the Monitor component is not running or is writing late. It <b>does not affect the main service</b>; deployments without Monitor can ignore this warning.</div>
</div>

## 4 Desktop Monitor Center

![Monitor Center: running state, PID, request and connection counts, site and certificate counts, recent events](/assets/images/docs/operations/monitor-center.png)

The Monitor Center refreshes every few seconds and highlights abnormal items in red; the start and stop buttons at the top right are equivalent to the `start` / `stop` commands. Every action is recorded under Operations with a configuration version attached.

## 5 Healthy checklist

1. `service status` is `running`, and every port in `ports` is `reachable: true`.
2. `curl.exe -I http://127.0.0.1/` returns 200 and the response includes `Server: Fast-Https`.
3. `cert list` contains no certificate in the `expiring` state (days left ≤ `acme.renew_before_days`, 30 by default and configurable).
4. `logs query --kind error --since 1h` shows no growing errors.
5. `logs query --kind safe --since 1h` shows the expected number of `rate_limit` / `waf` records (filter with `--reason rate_limit` / `--reason waf`).

## 6 Notes

- `status` relies on `fast-https.pid`; if the pid file was deleted by hand or the service was started from another directory, the reported state can differ from reality.
- With `--json`, do not parse the human-readable output; rely on the JSON fields.
- If the ports are reachable but pages fail, the problem is usually in the site configuration or the upstream, not in the process state.

## Related pages

- [Viewing and managing logs](/docs/operations/logs/) — read this next
- [Troubleshooting](/docs/operations/troubleshooting/) — check here first when something fails
- [Operations](/docs/operations/) — back to the whole section
