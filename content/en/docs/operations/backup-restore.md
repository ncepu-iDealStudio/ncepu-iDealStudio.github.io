---
title: Backing up and restoring configuration
weight: 4
icon: folder
translationKey: ops-backup
summary: Before config changes, moving to another machine, or uninstalling
---

# Backing up and restoring configuration

<div class="admon">
<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="9"/><path d="M12 8v5M12 16h.01"/></svg>
<div>Two tracks: <b>configuration versions</b> are restore points the program keeps automatically for rolling back a bad edit; <b>directory backups</b> are archives you make yourself for moving to another machine, reinstalling, or just before uninstalling.</div>
</div>

## 1 What to back up

| Path | Priority | Notes |
| --- | --- | --- |
| `config\fast-https.json` | Required | Main configuration: listen, security, logging, ACME |
| `config\conf.d\` | Required | All sites; include `*.json.disabled` as well |
| `config\cert\` | Strongly recommended | Certificates, private keys, local CA (`root.key`) and the ACME cache |
| `httpdoc\` | Depends | Site content; if it lives elsewhere (for example `D:\www`), back that up separately |
| `state\` | Optional | Configuration version snapshots; can travel with the move |
| `logs\` | Optional | Troubleshooting evidence; usually not needed long term |

## 2 Built-in version snapshots

Every write that goes through the configuration transaction (saving in the desktop app, `site add/update`, `config apply`) leaves a restore point:

```bat
cd /d "C:\Program Files\Fast-Https"

fast-https.exe config versions
fast-https.exe config diff --candidate v003
fast-https.exe config rollback --version v003 --dry-run
fast-https.exe config rollback --version v003 --yes
```

| Command | What it does |
| --- | --- |
| `config versions` | Lists versions; `active` is the one matching the hash of the current on-disk configuration; `drift` is true when none matches |
| `config diff` | Compares only, never changes anything; sensitive keys are shown as "changed" without their values |
| `config rollback` | A new operation: validates the target version first (including that referenced certificates still exist), then runs the same transaction as apply; old versions are never deleted |

Note: snapshots **do not contain certificates or private keys**; keep the certificates in place when rolling back.

## 3 Manual archive

```powershell
$src = 'C:\Program Files\Fast-Https'
$dst = 'D:\backup\fast-https-' + (Get-Date -Format 'yyyyMMdd-HHmm') + '.zip'

Compress-Archive -Path `
  (Join-Path $src 'config'), `
  (Join-Path $src 'httpdoc'), `
  (Join-Path $src 'state') `
  -DestinationPath $dst -Force
```

- It is best to run `fast-https.exe stop` before archiving so the configuration is not mid-switch; archiving while running also works, but run `config validate` first.
- The archive contains private keys; watch where you store it and who can read it.
- Take `cert` with you when moving machines; otherwise the local CA changes and every client has to trust the new one.

## 4 Restore

1. Stop the service: `fast-https.exe stop`.
2. Copy `config`, `httpdoc` and `state` from the backup back into the program folder (rename the current folders first to keep a fallback).
3. Validate: `fast-https.exe config validate`.
4. Start: `fast-https.exe start`.
5. Verify: `service status` and `curl.exe -I http://127.0.0.1/`.

To roll back configuration only, `config rollback` is safer than copying files by hand: it validates before switching and restores automatically on failure.

## 5 Common issues

| Symptom | Fix |
| --- | --- |
| `config versions` shows `drift: true` | Someone edited the configuration on disk by hand and it matches no version; run `validate`, or `diff` to see where it differs |
| Rollback reports a missing certificate | A certificate file referenced by the target version was deleted; put it back under `config\cert` first |
| Wrong domain after restore | The backup carried configuration from another machine; check `server_name` in `conf.d` |
| Browser warning after restore | When the CA private key was not carried over, the program generates a new local CA; import and trust the new `root.crt` |
| About to reinstall | Back up before uninstalling: uninstalling removes the whole installation folder |

<div class="admon">
<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="9"/><path d="M12 8v5M12 16h.01"/></svg>
<div>The uninstaller removes <code>config</code>, <code>httpdoc</code> and <code>logs</code>. Always run the archive command above before uninstalling.</div>
</div>

## Related pages

- [Troubleshooting](/docs/operations/troubleshooting/) — read this next
- [Operations](/docs/operations/) — back to the whole section
