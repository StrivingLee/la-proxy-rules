# Shadowrocket LA routing rules / 洛杉矶 Shadowrocket 分流规则

## Import / 导入

**EN.** Add the profile URL in Shadowrocket's Config tab.

**ZH.** 在 Shadowrocket 的「配置」页添加对应的配置链接。

- [Campus / 校园](https://raw.githubusercontent.com/StrivingLee/la-proxy-rules/main/campus.conf)
- [Roaming / 漫游](https://raw.githubusercontent.com/StrivingLee/la-proxy-rules/main/roaming.conf)

## Routing policies / 分流策略

**EN.** `PROXY` uses the node selected in Shadowrocket. `GOOGLE-AI` defaults to `USLA-A` and provides a US fallback group and manual US node selection. `ACADEMIC` defaults to direct on Campus and proxy on Roaming. `BULK-DL` defaults to proxy and offers a direct option.

**ZH.** `PROXY` 使用 Shadowrocket 中选中的节点。`GOOGLE-AI` 默认使用 `USLA-A`，另可选择美国节点备用组或手动指定美国节点。`ACADEMIC` 在校园配置中默认直连，在漫游配置中默认走代理。`BULK-DL` 默认走代理，也可切换为直连。

**EN.** This repository contains no proxy credentials. Use nodes already configured in Shadowrocket.

**ZH.** 本仓库不保存代理凭据。请使用已在 Shadowrocket 中配置的节点。
