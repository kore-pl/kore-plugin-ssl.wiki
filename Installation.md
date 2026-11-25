# kore-plugin-ssl · 安装

内容忠实摘自仓库 [README.md](https://github.com/kore-pl/kore-plugin-ssl#readme)。

## 构建与验收

```bash
gofmt -l .
go vet ./...
go test -timeout 200s ./...     # 单元 + 故障注入 + 真实 E2E（插件二进制 + UDS + TLS）
make build
make dist
tar tzf dist/ssl-0.7.0.tar.gz | head -1   # 必须是 info.json
```

`make check` 聚合 gofmt / vet / test。`dist` 采用确定性打包
（`--sort=name --mtime=@0 --owner=0 --group=0 --numeric-owner` + `gzip -9n`），
同源码两次出包 SHA 一致。`manifest.json` 经 `go:embed` 进入二进制；`info.json`
的 `size_bytes` 由 `dist` 迭代收敛后回写（与包体实际字节差 ≤2），因此重复执行
`make dist` 幂等、SHA 不漂移。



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
