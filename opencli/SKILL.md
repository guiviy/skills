# OpenCLI：把网站变成 CLI、在已登录 Chrome 里跑浏览器自动化

一句话：面向 AI agent 的通用浏览器自动化 CLI（Apache-2.0，170+ 内置站点适配器），通过你已登录的 Chrome 导航、检查、点击、填表、抽取和截图，无需导出 cookie、无内置 LLM token 开销。

官方仓库：https://github.com/jackwener/OpenCLI

## 什么时候用

- 想用确定性命令代替真人开浏览器会话：`opencli <site> <command>` 直接跑内置/生成适配器。
- 让 AI agent 操作任意网站：装 `opencli-browser` 技能后，agent 用 `opencli browser` 原语在已登录浏览器里导航、点击、输入/填表、抽取、检查。
- 目标站点没覆盖时：用 `opencli browser` + `opencli-adapter-author` 技能端到端写新适配器（侦察→字段解码→代码→`opencli adapter test`）。
- 内置站点示例：Bilibili、Zhihu、Xiaohongshu、Reddit、HackerNews、Twitter/X 等（完整列表见仓库 `docs/adapters/index.md`，100+ 站点）。

## 安装方式（仅记录，需用户确认后才装）

桌面优先 OpenCLIApp（macOS/Windows 推荐，源码在仓库 `app/`）：从 https://opencli.info/download 下载，打开一次完成 `opencli` 命令、Browser Bridge（Chrome/Edge/Brave/Arc/Chromium）和 agent 技能的引导设置，带系统托盘 UI 做诊断/更新/登录保活/Web→Markdown。

CLI-only / CI / 服务器走 npm（要求 Node.js >= 20.18.1）：

```bash
node --version
npm install -g @jackwener/opencli
```

再装 Browser Bridge 扩展（本地 daemon 需要时自动启动）：
- 推荐 Chrome Web Store 安装 OpenCLI 扩展；
- 或手动：从 GitHub Releases 下载 `opencli-extension-v{version}.zip`，解压后在 `chrome://extensions` 开 Developer mode，Load unpacked 选解压目录。

验证与多 profile：

```bash
opencli doctor
opencli profile list
opencli profile rename <contextId> work
opencli profile use work
```

给 AI agent 装技能（也会刷新已有安装）：`npx skills add jackwener/opencli`，或按需 `--skill opencli-browser|opencli-adapter-author|opencli-autofix|opencli-usage`。

## 核心用法

```bash
opencli list                       # 列全部已注册命令
opencli list --site github
opencli hackernews top --limit 5
opencli bilibili hot --limit 5
opencli bilibili hot -f json       # -f/--format: json(默认)|table|yaml|md|csv
opencli browser open https://example.com --session research
opencli browser network --static --session research
opencli browser close --session research
opencli adapter check github/search
```

- Agent 命令契约：默认 JSON，成功 `{ "ok": true, "data": ... }`，失败 `{ "ok": false, "error": { "code", "message", "hint" } }` 且退出码非零；日志走 stderr。`list` 返回紧凑分页（`commands`/`total`/`nextOffset`），参数用 `<command> --help -f json` 读。
- `opencli browser` 页面操作必须带 `--session <name>`；可用命令含 `open/state/click/type/fill/select/keys/wait/get/find/extract/frames/screenshot/scroll/back/eval/network/tab list|new|select|close/chrome describe|chrome call/close`。`tab new` 不改变默认 target，`tab select <targetId>` 才提升为默认。
- 写新适配器流程：`opencli browser open/state --diagnostics` 侦察 → `opencli browser network`（或 `--static`）找接口 → 选 auth（`PUBLIC`/`COOKIE`/`INTERCEPT`/`UI`/`LOCAL`）→ 解码字段定输出列 → `opencli adapter init <site>/<name>` → `adapter check`（只校验定义不执行）→ `adapter test`（可 `--args` 传参）。
- 扩展自己命令：个人命令放自有 Git 仓库用 `opencli plugin create` + `opencli plugin install file://...`；快速草稿用 `opencli adapter init`（在 `~/.opencli/clis/`）；改官方适配器用 `adapter eject/reset`；第三方用 `opencli plugin install github:user/repo`（另有 `plugin list/update --all/uninstall`）。
- 下载支持（部分平台）：小红书/Rednote 图视频、Bilibili 视频（需先装 `yt-dlp`）、Twitter 图视频、豆瓣图片、Pixiv 原图、1688 商品媒体、小宇宙音频/转录（需 `~/.opencli/xiaoyuzhou.json` 本地凭证）、知乎/微信文章 Markdown。例：`opencli bilibili download BV1xxx --output ./bilibili`。
- 常用配置环境变量：`OPENCLI_PROFILE`、`OPENCLI_WINDOW`（foreground/background）、`OPENCLI_SITE_SESSION`（ephemeral/persistent）、`OPENCLI_CLOSE_OWNED_TAB=1`（用完关临时自有标签）、`OPENCLI_CDP_ENDPOINT`、`OPENCLI_VERBOSE`。
- 退出码遵循 `sysexits.h`：0 成功、66 空结果、69 Browser Bridge 挂、75 超时、77 需登录、78 配置错误、130 Ctrl-C。

## 注意事项 / 限制

- 依赖已登录的 Chrome/Chromium 会话：数据为空或 Unauthorized 多半是登录过期，去目标站重新登录；扩展未连接先查 `chrome://extensions` 是否启用，其他扩展可能干扰 attach。
- 多 Chrome profile 且无默认时它会让你选，不猜；单 profile 自动使用。
- 写适配器（write adapters）会改账号数据，`adapter test` 前确认参数；清理临时标签失败时不要重复已完成的站点写操作。
- Node 版本低于 20.18.1 会出现 API/fetch/启动问题，先升级 Node。
- Daemon 排查：`curl localhost:19825/status`、`curl localhost:19825/logs`。
- 旧的 `opencli-sitemap-author`/`opencli-browser-sitemap` 技能已不再随包，升级后若残留按 agent 的移除流程删那两个目录即可。
