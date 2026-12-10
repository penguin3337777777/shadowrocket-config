# Shadowrocket 个人配置

[Shadowrocket.conf](./Shadowrocket.conf) 保存 DNS 设置、代理分组和分流规则。文件里的 `RULE-SET` 和 `DOMAIN-SET` 引用各自的上游规则列表。

## 在手机上维护代理组

1. 用 Safari 长按 [MyGroups.conf 下载链接](https://raw.githubusercontent.com/penguin3337777777/shadowrocket-config/main/templates/MyGroups.conf)，选择「下载链接文件」。在小火箭「配置 → 从云导入」中选取下载好的文件，确认它在「本地文件」中名为 `MyGroups.conf`。如果你已经在手机上改过代理组，可以把现用配置中的整个 `[Proxy Group]` 段复制到这份本地文件里。
2. 在小火箭「配置 → ＋」中粘贴下面的地址，下载后点 `Remote.conf`，选择「使用配置」。

   ```text
   https://raw.githubusercontent.com/penguin3337777777/shadowrocket-config/main/Remote.conf
   ```

3. 在 `Remote.conf` 的「ⓘ → 通用 → 包含配置」中核对文件名为 `MyGroups.conf`。打开代理分组，确认能看到香港、美国、流媒体、CHATGPT 和日本五个组。

- **修改组设置。** 在小火箭打开「配置 → 本地文件 → MyGroups.conf 右侧 ⓘ → 代理分组」，点要修改的组右侧的「ⓘ」。你可以在这里添加或移除候选节点、调整组类型或修改选中策略，然后保存。如当前启用的配置还没显示改动，点「Remote.conf → 编译配置」。
- **临时切换节点。** 从首页打开代理分组，点进对应的 `select` 组，再点想用的节点。

分流规则按组名引用代理组。改组名时，也要更新 [Remote.conf](./Remote.conf) 中对应的规则。DNS 和分流规则在 GitHub 上的同一份文件里维护。

## 使用整份远程配置

1. 在 Shadowrocket 中打开「配置」，点右上角的「＋」。
2. 粘贴 `Shadowrocket.conf` 的原始文件直链，点「下载」。
3. 点下载好的配置，选择「使用配置」。

客户端通过同一个地址检查新版。更新时请编辑 `main` 分支下的 `Shadowrocket.conf`，保留文件名和路径。
