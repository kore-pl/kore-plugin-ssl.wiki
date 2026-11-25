# kore-plugin-ssl · 配置

内容忠实摘自仓库 [README.md](https://github.com/kore-pl/kore-plugin-ssl#readme)。

## 安全边界

- 私钥绝不进返回值、错误消息或日志（覆盖写入前只在内存做回滚快照）；
  `ssl.list` 只解析证书公钥信息。
- 域名白名单：小写字母数字/连字符/点，至少两个标签，拒绝 `..` 与路径分隔符；
  文件名落盘前再经 `withinDir` 二次校验。
- 不联网：只有 `ssl.verify`、`ssl.https.status`、`ssl.acme.builtin.issue` 与
  `ssl.acme.builtin.renew`（后者只在自动续期显式开启后由 scheduler 触发）会出站，
  全部由用户显式动作发起；没有后台轮询、没有隐式上报（G-10）。
- 内置 ACME 的账户私钥与 EAB hmac key 与证书私钥同级保护（0600），不进返回值/日志/审计。
- 不写 web 服务器配置：由 `boundary_test.go` 静态断言把关——Go 代码里不得出现
  配置目录 / 配置指令 / reload 命令片段；`net.Dial` 只允许 `main.go` 连内核 UDS；
  `exec` 只允许 ACME 客户端（ADR-0020）；生产代码不得出现 `time.NewTicker` 等周期来源。

## 依赖

只依赖 `github.com/pengtang1024/kore/pkg/pluginapi v0.1.1` + Go 标准库。
构建强制 `GOWORK=off`、`CGO_ENABLED=0`、`GOAMD64=v1`、`-trimpath -s -w`。

<!-- oss:begin -->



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
