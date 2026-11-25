# kore-plugin-ssl · 常见问题

内容忠实摘自仓库 [README.md](https://github.com/kore-pl/kore-plugin-ssl#readme)。

## 测试

- `internal/certs/*_test.go`：自签回读字段/权限、TLS 握手、import 三种拒绝
  （私钥不匹配 / SAN 不含 domain / 加密私钥）、过期与临期标记、多证书扫描、
  指纹去重、ACME 标记、续期分支与 SAN 保留、探测匹配与不匹配、
  到期分级与窗口边界、任务描述（含超长域名截断）、续期前备份与保留份数、
  ACME 工具探测（真脚本替身）与签发导入 + 未确认/缺工具拒绝、
  内置 ACME（本地 mock CA 全链路、badNonce 重试、challenge/finalize/下载失败、EAB、
  rate limit、预检、自动续期默认关闭/零联网/到期续期/失败保留旧证书）、
  站点归属登记（落盘/幂等/一对一冲突/上限/陈旧证书/解除）、
  强制 HTTPS 判定（httptest 模拟 80/443：已跳转 / 未跳转 / 443 不可达 /
  302 到 http 不算跳转 / 不跟随跳转）。
- 仓根 `methodcaps_test.go`：`method_capabilities` 与 `businessVerb` 双向一致
  （含 config 契约的漏声明陷阱）；`boundary_test.go`：本仓不写 web 服务器配置、
  无后台定时器、无插件间直连、外部命令只用于 ACME。
- `tests/fault/`：四类故障注入（kill / timeout / disk-full / cgroup-limit）
  驱动真实方法，断言错误码、关键词与"不落半成品"，附无故障对照组与真实
  握手超时探测。
- `tests/e2e/`：真实插件二进制 + UDS 的完整闭环（见 `doc.go`）。

## 开源与贡献

[![CI](https://github.com/kore-pl/kore-plugin-ssl/actions/workflows/ci.yml/badge.svg)](https://github.com/kore-pl/kore-plugin-ssl/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Go 1.26](https://img.shields.io/badge/Go-1.26-00ADD8?logo=go&logoColor=white)](go.mod)

本仓库是 **kore** 的 `TLS 证书管理插件`（id `ssl`），独立仓库、独立版本线、独立 CI：GitHub Actions 只手动触发（`workflow_dispatch`），按版本 tag 自动触发在 Gitea Actions（`.gitea/workflows/ci.yml`，push `v*` + 手动）。内核与协议见 [kore](https://github.com/kore-pl/kore)。

- **许可**：MIT（inbound = outbound，不要求 CLA）；提交用 `git commit -s` 签 DCO。
- **贡献**：[CONTRIBUTING.md](CONTRIBUTING.md)（构建、门禁、发版、边界）。
- **安全**：[SECURITY.md](SECURITY.md)——漏洞不要开公开 issue。
- **行为准则**：[CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)。
- **兼容性**：`protocol: kore.plugin.v1` · `requires_kore: >=0.1.0 <0.2.0` · `lifecycle: lazy` · 深度等级 `production`。
- **验证方式**：本地 `make check` 优先（GitHub CI 只手动触发，Gitea CI 按版本 tag 触发；发布前 `make dist` 连跑两次核对 sha 一致）。
- **发布产物**：`make dist` → `dist/ssl-0.8.0.tar.gz` + `.sha256`（位级可复现，连跑两次 sha 相同）。
- **相关仓库**：[索引 kore-plugins](https://github.com/kore-pl/kore-plugins) · [协议文档](https://github.com/kore-pl/kore/blob/main/docs/PLUGIN-PROTOCOL.md) · [SDK 指南](https://github.com/kore-pl/kore/blob/main/docs/PLUGIN-SDK.md)

<!-- oss:end -->

## 支持本项目

如果证书插件帮你把 TLS 续期这件烦心事理顺了，欢迎给仓库点一个 ⭐ star——你的支持会让更多人看见 kore 的插件生态；想参与就从 [CONTRIBUTING.md](CONTRIBUTING.md) 开始。



## 章节导航

- [能力](Usage#能力)
- [方法（kore.plugin.v1）](Usage#方法-kore-plugin-v1)
- [到期告警（ssl.expiring）](Usage#到期告警-ssl-expiring)
- [自动续期任务（ssl.renew.set）](Usage#自动续期任务-ssl-renew-set)
- [ACME（内置客户端 + 一键签发）](Usage#acme-内置客户端-一键签发)
- [续期前备份](Usage#续期前备份)
- [站点归属登记（ssl.bind.*）](Usage#站点归属登记-ssl-bind)
- [强制 HTTPS（ssl.https.status，只读判定）](Usage#强制-https-ssl-https-status-只读判定)
- [内置 ACME 客户端（0.5.0）](Usage#内置-acme-客户端-0-5-0)
- [校验链（ssl.import）](Usage#校验链-ssl-import)
- [自签与续期](Usage#自签与续期)
- [安全边界](Configuration#安全边界)
- [构建与验收](Installation#构建与验收)
- [测试](FAQ#测试)
- [依赖](Configuration#依赖)
- [开源与贡献](FAQ#开源与贡献)
- [支持本项目](FAQ#支持本项目)


## 相关页面

[首页](Home) · [安装](Installation) · [配置](Configuration) · [使用](Usage) · [常见问题](FAQ) · [变更记录](Changelog)
