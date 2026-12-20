---
title: Reporting issues
weight: 5
icon: book
translationKey: report-issues
summary: Report bugs, request features, flag documentation problems
---

# Reporting issues

<div class="admon">
<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="9"/><path d="M12 8v5M12 16h.01"/></svg>
<div>Found a bug, have a feature request, or spotted a documentation error? Start here. Include your version, platform, command and a log excerpt, and most issues can usually be located in one round.</div>
</div>

## 1 Where to report

| Channel | Best for |
| --- | --- |
| [Gitee Issues](https://gitee.com/ncepu-bj/fast-https/issues) | Fast access from mainland China; bugs and feature requests both go here |
| [GitHub Issues](https://github.com/ncepu-iDealStudio/Fast-Https/issues) | Users outside China or those who prefer GitHub |
| This page | Unclear wording, missing steps, outdated screenshots |

## 2 Feedback template

```text
[Version] V1.7.0 (output of fast-https.exe version)
[Platform] Windows 11 23H2 / Windows Server 2019 (a winver screenshot is even better)
[Install method] Installer / zip package / built from source
[Symptom] Expected vs. actual in one sentence
[Steps to reproduce]
  1. ...
  2. ...
[Config excerpt] The relevant part of config show (already redacted, paste as is)
[Logs] An excerpt of logs query --kind error --since 30m --json
[Extras] Port usage, whether a reverse proxy / ACME / WAF is involved
```

## 3 These details make diagnosis twice as fast

- **Version**: `fast-https.exe version`; don't just write "latest".
- **Full command and output**: we need the raw text, not "it errored".
- **Configuration**: `fast-https.exe config show` already redacts secrets, so you can paste it as is.
- **Logs**: `logs query --json` output is easier to search than a screenshot.
- **Environment**: virtual machine or container? Another proxy in front? Are 80/443 already in use?

## 4 Check these first

1. Does `fast-https.exe config validate` report any errors?
2. Is `fast-https.exe service status` `running`, and are the ports reachable?
3. Does `fast-https.exe diagnose` report any failed checks (error / warning)?
4. Is it already covered by [Troubleshooting](/docs/operations/troubleshooting/)?

## 5 Reporting security issues

For credential leaks, path traversal, WAF bypass and similar security issues, **do not post reproduction details in public first**. Use the private feedback channel of the issue tracker or contact a maintainer directly, describe the impact and a minimal reproduction, and go public after a fix is released.

## 6 Redact before posting

- From configuration: `auth.pswd`, ACME email, internal IP addresses, domain names.
- From logs: full query strings and UA (may carry session identifiers).
- Never paste certificates or private keys; file names and expiry dates are enough.
