# PA Telegram 通道

用 Telegram 和 PA 聊天。支持文字、图片、语音、文件、群话题和审批按钮，也支持输入状态、进度编辑和流式回复。账号绑定、群聊过滤与消息路由由 PA 通道网关处理。

## 安装和配置

需要 Node.js 24.9+，以及已启用 `paImGateway` 服务的 DSH `pa` profile。在本目录安装依赖并添加插件。

```sh
npm ci --ignore-scripts
dsh plugin --profile pa add "$PWD"
```

数据根目录依次取插件配置的 `dataDir`、环境变量 `PA_DATA_DIR`、DSH 主目录下的 `pa`。DSH 主目录取非空的 `DSH_HOME`，否则用 `~/.dsh`。下面按环境变量和默认目录配置。若插件指定了 `dataDir`，请将 `pa_telegram_data_dir` 设成同一个目录。

```sh
pa_telegram_data_dir="${PA_DATA_DIR-${DSH_HOME:-$HOME/.dsh}/pa}"
mkdir -p "$pa_telegram_data_dir/pa-imgateway/telegram"
```

在 `$pa_telegram_data_dir/pa-imgateway/telegram/config.json` 填入 @BotFather 发放的 token 和可用的代理地址。

```json
{
  "token": "在此填入 BotFather 发放的 token",
  "proxy": "socks5h://127.0.0.1:1080",
  "richMessages": "auto"
}
```

```sh
chmod 600 "$pa_telegram_data_dir/pa-imgateway/telegram/config.json"
npm run doctor -- --data-dir "$pa_telegram_data_dir"
```

doctor 显示 Bot 的 @用户名和显示名，并检查 webhook、群聊隐私模式和本次使用的代理。启动 PA 通道后，打开 doctor 显示的 Bot 私聊，点「开始」并按提示配对。同一个 Bot 同时只能有一个长轮询实例，PA 启动时会清除已设置的 webhook，并保留待处理消息。

代理支持 HTTP、HTTPS、SOCKS5，可带认证。SOCKS 的目标域名由代理解析。配置和环境变量都接受 `主机:端口`，按 HTTP 代理处理。省略 `proxy` 或填空字符串时，依次查找 `TELEGRAM_PROXY`、`HTTPS_PROXY` / `https_proxy`、`ALL_PROXY` / `all_proxy`，并跳过回环地址和 `NO_PROXY` 中匹配的主机。填 `"direct"` 可强制直连。`apiRoot` 可指向自建 Bot API，默认是 Telegram 官方地址。

`richMessages` 可选 `auto`、`always` 或 `off`。`auto` 遇到标题、表格、任务列表时使用富消息，长纯文本按每条最多 4096 个 UTF-16 码元拆分为普通消息。编辑已有富消息时会优先沿用富消息格式。

## 运行情况

- SQLite 保存收取进度、按钮映射、发送账本和编辑组。同一个 key 在所有片段都确定尚未发送时会采用最新内容，部分送达时只补发原计划里确定未送达的片段，全部送达时复用原消息 ID。结果是 `unknown` 时，先到聊天里确认。账本通常保留 14 天，记录超过 10,000 条时会优先清理 7 天前的记录。
- 编辑组保留 30 天。在保留期内，编辑第一条消息时可以复用或删除后续文字片段。陌生媒体消息也可以编辑说明文字，已有的后续片段只能凭本地记录找到。
- 轮询、编辑、按钮回执、输入状态和文件下载等请求复用直连或代理连接，空闲连接最多保留约 30 秒。连接断开时换新连接重试一次。每条新消息用独立连接发送。按钮回执和输入状态的上限分别是 10 秒和 5 秒，同时受 `requestTimeoutMs` 约束。
- 入站附件存放在状态目录的 `files/`，目前由使用方管理保留期限。单个附件最多下载 20 MB、上传 50 MB。传输总超时为 `requestTimeoutMs × 4` 加按 50 KiB/s 估算的传输时间，极慢的传输仍可能超时。Telegram 整体断线时附件留在队列，恢复后继续下载。相册超出合并窗口或 Telegram 单批 100 条范围时可能拆开投递。
- 消息确认发生在网关处理完成后。若进程恰好在处理完成与写入 SQLite 之间退出，同一条入站消息可能重投，消息 ID 保持一致。

## 已知不足

- 还没在真实 Telegram 和真实代理上跑过。上线前照 [真机测试清单](docs/real-device-checklist.md) 做一遍。
- Telegram 的草稿式打字效果和“停止生成”按钮还用不上，网关接口没有对应能力。回复靠编辑同一条消息逐步更新。
- 编辑长内容需要续发新消息时，如果那次发送结果不明，网关重试可能多出一条。
- 下载的附件不会自动清理。
- 带标题、表格或任务列表的长内容直接发送时，可能是一条超过 4096 字符的富消息。
- 其他 bot 发来的消息会忽略。转发来源写在正文前缀里。

## 验证

在 Node 24.9.0 和 Node 25.x 上分别运行 `npm test` 和 `npm run typecheck`。测试使用假 Bot API 和回环代理。网关一致性套件默认从相邻的 `../gateway/packages/conformance/src/index.ts` 加载，也可以用 `PA_CONFORMANCE_SUITE` 指定入口文件。单独检出本包时，缺少套件会显示跳过原因，其他测试照常运行。

已在远端使用实际的 DSH 0.2.2-rc.5 验证插件安装及加载（假通道网关），并和通道网关的开发版联调过配对与回复（假 Telegram、假模型），覆盖 Node 24.9.0 和 25.8.1。详见 [交付报告](docs/delivery-report.md)。真实 Telegram 客户端的富消息外观、群权限和实际网络链路待验证。

## 许可

MIT，见 [LICENSE](LICENSE)。
