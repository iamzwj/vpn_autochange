# 节点切换

节点切换 is a small macOS companion for Clash Verge Rev / Mihomo.

It reads the local Clash Verge controller configuration and secret from:

`~/Library/Application Support/io.github.clash-verge-rev.clash-verge-rev/config.yaml`

It prefers Clash Verge's private Unix Socket, so no external TCP controller
needs to be enabled. It automatically detects common main groups such as
`节点选择`, `Proxies`, `自动选择`, and `GLOBAL`.

The app does not include, create, or sell proxy nodes. Clash Verge must be
running and a valid subscription must already be active.

## 长期稳定池

应用启动即全量检测实际代理节点，每批最多并发测试 45 个，每轮结束 5 秒后再检测。以
两个地址的网络可达性为标准：`https://chatgpt.com/backend-api/models` 与
`https://ws.chatgpt.com/`，单项超时 2800 ms，每批 45 个节点。
节点池百分比是双目标网络探测历史成功率，不代表登录对话成功率。
已实测本机核心忽略 delay API 的 expected 参数，因此不依赖它判断 HTTP 状态。
当前使用路径另通过本地 mixed-port 发出真实 HTTPS 请求，严格要求 API 返回 401、
WebSocket 主机返回 404；403 等响应视为失败。两者仍不是带凭据的对话或 WebSocket 升级验证。
所有全量测试结果追加保存到
`~/Library/Application Support/vpn_autochange/service-tests-v2.jsonl`，重启后继续累计。
节点池按当前订阅节点的历史网络探测成功率排序，显示前十；双击节点可切换。
每 3 秒检测当前节点，连续失败 2 次后复测池内节点并切换。
故障恢复期间心跳串行等待，池内全部失败则等待后续检测。

旧版首页探测历史 tests.jsonl 保留，新标准单独累计。切换后仅关闭经过目标代理组、
仍走其他节点的 ChatGPT/OpenAI 连接，客户端可能显示一次重连以使用新节点。

## Codex 实测记录

2026-11-09 的 Codex CLI 实测结果保存在 codex-node-pool-results.json。
订阅更新后，应用按当前节点的网络探测结果动态建立节点池。
网络探测并非真实 Codex 对话，不能保证长连接稳定。
