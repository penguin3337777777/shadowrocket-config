# Shadowrocket 个人配置

[Shadowrocket.conf](./Shadowrocket.conf) 保存 DNS 设置、代理分组和分流规则。文件里的 `RULE-SET` 和 `DOMAIN-SET` 引用各自的上游规则列表。

## 导入远程配置

1. 在 Shadowrocket 中打开「配置」，点右上角的「＋」。
2. 粘贴 `Shadowrocket.conf` 的原始文件直链，点「下载」。
3. 点下载好的配置，选择「使用配置」。

客户端通过同一个地址检查新版。更新时请编辑 `main` 分支下的 `Shadowrocket.conf`，保留文件名和路径。
