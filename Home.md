# kore-plugin-ssl · 首页

# kore-plugin-ssl

语言：[简体中文](docs/DETAIL.md) · [English](docs/DETAIL.en.md) · [Español](docs/DETAIL.es.md) · [Français](docs/DETAIL.fr.md) · [Deutsch](docs/DETAIL.de.md) · [Русский](docs/DETAIL.ru.md) · [Português](docs/DETAIL.pt.md)
kore 的 TLS 证书管理插件（M5 批 1 · 生产级）：证书扫描解析、导入、自签、续期判定、
真实 TLS 握手探测，以及「证书 → 站点」归属登记与强制 HTTPS 的**只读判定**。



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
