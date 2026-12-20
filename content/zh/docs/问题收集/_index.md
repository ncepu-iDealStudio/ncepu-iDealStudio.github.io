---
title: 问题收集
weight: 5
translationKey: report-issues
summary: 发现 bug、想提需求、文档有错，都从这里开始
---

# 问题收集

<div class="admon">
<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="9"/><path d="M12 8v5M12 16h.01"/></svg>
<div>发现 bug、想提需求、文档有错，都从这里开始。带上「版本 + 平台 + 命令 + 日志片段」，通常一轮就能定位。</div>
</div>

## 1 去哪提

| 渠道 | 适合 |
| --- | --- |
| [Gitee Issues](https://gitee.com/ncepu-bj/fast-https/issues) | 国内访问快，提 bug 与需求都走这里 |
| [GitHub Issues](https://github.com/ncepu-iDealStudio/Fast-Https/issues) | 海外或习惯 GitHub 的用户 |
| 本文档的「问题收集」页 | 文档表述不清、步骤缺失、截图过期 |

## 2 反馈模板

```text
【版本】V1.7.0（fast-https.exe version 的输出）
【平台】Windows 11 23H2 / Windows Server 2019（winver 截图更好）
【安装方式】安装程序 / 压缩包 / 源码构建
【现象】一句话说清期望与实际
【复现步骤】
  1. ...
  2. ...
【配置片段】config show 的相关部分（已自动脱敏，可直接贴）
【日志】logs query --kind error --since 30m --json 的片段
【补充】端口占用情况、是否用了反代 / ACME / WAF
```

## 3 这几条能让定位快一倍

- **版本号**：`fast-https.exe version`，不要只写「最新版」。
- **完整命令与输出**：需要的是原始文本，不是「报错了」。
- **配置**：`fast-https.exe config show` 已经对敏感值脱敏，可直接贴。
- **日志**：`logs query --json` 的输出，比截屏更利于检索。
- **环境**：是否在虚拟机/容器里、前面有没有别的代理、80/443 是否被占。

## 4 请先自查

1. `fast-https.exe config validate` 是否有报错。
2. `fast-https.exe service status` 是否 `running`、端口是否可达。
3. `fast-https.exe diagnose` 是否有未通过的检查项（error / warning）。
4. 对照 [常见问题与故障排查](/zh/docs/运行与维护/常见问题与故障排查/) 是否已覆盖。

## 5 安全问题的提法

涉及凭据泄露、路径穿越、WAF 绕过等安全问题时，**不要先公开贴复现细节**。用 Issues 的私密反馈或直接联系维护者，说明影响范围与最小复现，等修复发布后再公开。

## 6 提交前脱敏

- 配置里的 `auth.pswd`、ACME 邮箱、内网 IP、域名。
- 日志里的完整查询串与 UA（可能带会话标识）。
- 证书与私钥**绝对不要**贴出来，只给文件名与到期时间即可。
