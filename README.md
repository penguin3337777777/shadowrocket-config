# Shadowrocket 个人配置

[Shadowrocket.conf](./Shadowrocket.conf) 保存 DNS 设置、代理分组和分流规则。文件里的 `RULE-SET` 和 `DOMAIN-SET` 引用各自的上游规则列表。

## 在手机上维护代理组

1. 用 Safari 长按 [MyGroups.conf 下载链接](https://raw.githubusercontent.com/penguin3337777777/shadowrocket-config/main/templates/MyGroups.conf)，选择「下载链接文件」。在小火箭「配置 → 从云导入」中选取下载好的文件，确认它在「本地文件」中名为 `MyGroups.conf`。如果你已经在手机上改过代理组，可以把现用配置中的整个 `[Proxy Group]` 段复制到这份本地文件里。
2. 在小火箭「配置 → ＋」中粘贴下面的地址，下载后点 `Remote.conf`，选择「使用配置」。

   ```text
   https://raw.githubusercontent.com/penguin3337777777/shadowrocket-config/main/Remote.conf
   ```

3. 在 `Remote.conf` 的「ⓘ → 通用 → 包含配置」中核对文件名为 `MyGroups.conf`。打开代理分组，确认能看到香港、美国、流媒体、CHATGPT 和日本五个组。

要调整组内成员或指定节点，在小火箭里点本地的 `MyGroups.conf → 编辑纯文本`，修改对应的分组并保存。需要重新载入时，对 `Remote.conf` 点「编译配置」。分流规则通过组名引用各组，改组名时也要更新 `Remote.conf` 中对应的规则。今后要统一修改 DNS 或分流规则，请编辑仓库里的 [Remote.conf](./Remote.conf)。

## 使用整份远程配置

1. 在 Shadowrocket 中打开「配置」，点右上角的「＋」。
2. 粘贴 `Shadowrocket.conf` 的原始文件直链，点「下载」。
3. 点下载好的配置，选择「使用配置」。

客户端通过同一个地址检查新版。更新时请编辑 `main` 分支下的 `Shadowrocket.conf`，保留文件名和路径。
