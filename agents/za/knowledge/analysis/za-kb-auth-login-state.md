# 众安 kb-auth 登录态机制

> Source: 2026-12-31 读 `/Users/suwenguang/za/jy/.pi/extensions/kb-auth/README.md`、`AGENTS.md` 与 `~/.cache/kb-auth/auth-store.json` 实测整理

## 一句话

登录态由 **Chrome 扩展「KB Auth Sync」从浏览器采集 → POST 到本地 MCP `kb-auth`（`127.0.0.1:18765`）→ 落盘 `~/.cache/kb-auth/auth-store.json`**，agent 和脚本一律通过 `auth_get platform=<名>` 取用，**禁止向用户索要 Cookie 明文**（`.pi/APPEND_SYSTEM.md`）。

## 链路与组件

| 组件 | 位置 | 职责 |
|------|------|------|
| Chrome 扩展 | `.pi/extensions/kb-auth/`（manifest + `src/` + `popup/`） |在各平台标签页读 localStorage / Cookie，探活校验后 POST 到 MCP |
| MCP 服务 | `.pi/mcp/kb-auth-ts/`（HTTP `:18765`） | `auth_get` / `auth_set` / `auth_status`；扩展写盘经 `/sync`，带 serviceName 门禁 |
| 存储 | `~/.cache/kb-auth/auth-store.json` | `platforms.<名>.payload` 存凭证，`payload.validation` 存校验结论 |
| 消费方 | 各 `platform-*` skill 的 `scripts/*_client.ts` | 默认读 kb-auth 登录态（日志 `[xxx] 已默认读取 kb-auth 登录态`） |

## 采集类型（凭证形态决定怎么用）

- **Atlantis session 型**（shipx / teamx / panda / datastudio / ark-ce / sky / seraph / lingxi）：读 `ATLANTIS_SESSION_ID` localStorage，调用时放请求头 `x-usercenter-session`；**serviceName 按应用隔离**，禁止跨应用继承（2026-09-20 事故）。
- **Cookie 型**（oasis / bops / neptune / alignment / yuque / data-factory / sky-eye / mail）：整个 Cookie 串带上。
- 绿洲额外要 `channel-key`（AES-128-ECB 签名，扩展内 `createChannelKey`）；datastudio 的 `X-Sign` 由 MCP 侧现算。

## 怎么取用（写脚本时）

```bash
# 方式一：skill 脚本默认自动读，无需手动传
# 方式二：手动从 auth-store 取 ark-ce session（仅示例，不要打印到日志）
SES=$(python3 -c "import json,os;print(json.load(open(os.path.expanduser('~/.cache/kb-auth/auth-store.json')))['platforms']['ark-ce']['payload']['session'])")
curl -s -H "x-usercenter-session: $SES" "http://<host>/api/..."
```

## 失效与刷新

- **失效信号**：接口返回 `{"msg":"Unauthorized","code":401}`（CE 静态资源裸 curl 只回 33 字节也是这个）。
- **刷新步骤**：Chrome 打开对应平台完成 SSO → 点扩展图标 → 「检查浏览器有效」→「同步」；扩展会先探活再写盘，校验不过**不写盘**并提示重登（2026-12-04 起「同步成功 = 服务端认可」）。
- **MCP 没起**：`lsof -i :18765` 无监听 → 启用 `.mcp.json` 里的 `kb-auth` 并重启 IDE；改过 MCP 源码要 kill 旧进程让 IDE 拉新的。
- **灰标「未校验」**：neptune / bops / alignment / data-factory / sky-eye 无鉴权探活接口，`validation.ok=null`，同步成功只代表读到了字符串，用前要心中有数。

## 新增平台要改的地方（摘要）

扩展侧：`src/config/constants.js`（labels / config / order）+ `popup/popup.js`（labels / order / loginUrls）+ `src/services/collect.js` 分派 + `manifest.json` host_permissions。
MCP 侧五处：`constants.ts`（PLATFORMS + TOOLS_VERSION 递增）/ `normalize.ts` / `store.ts` 不改 / `import-manual.ts` / `server.ts`。详见 `AGENTS.md` 第 9–10 节。

## Related

- [众安研发经验与踩坑教训](za-dev-lessons.md) — 平台注意事项（shipx / 绿洲）与 umi.js 取包假阴性
- [众安项目群](../entities/zhong-an-projects.md) — 四条系统线与工作区布局
- [目录即状态的 Agent 驱动开发模式](../concepts/agent-driven-kb-dev-pattern.md) — kb-auth 是「规矩落成门禁」思路在鉴权层的体现

## 踩坑（2026-12-31 用 za 浏览器代登录实测）

- **无扩展时的注入路径**：浏览器登录 → `localStorage.getItem('ATLANTIS_SESSION_ID')` → 按 `{payload:{ok,session,serviceName,validation}, updatedAt(秒), source}` 直接写 `auth-store.json`（等价于 `/sync` 的 `store.setPlatform`）。MCP 没起也能写；写前备份，`source` 标 `za-browser` 以便溯源。
- **NSSO 登录三要素**：账号 + 密码 + 动态令牌（TOTP，30s 窗口）。令牌二维码是 `otpauth://` 种子，本机用 `opencv-python-headless`（需 `numpy<2`）解码 + 标准 HMAC-SHA1 计算；令牌要在填表前一刻算，剩 <10s 就等下一窗口。
- **shipx 探活 URL 已过时**：`PROBE_CONFIG.shipx.probeUrl = /api/publish/list` 在非浏览器环境下**对任何请求都回 `200 text/html`**，带不带 session 都一样——是假阳性。真接口是 `POST /deckjob/ship/api/v1/publishes/list?version=v2&…`，带 `x-usercenter-session` + `x-service-name: ship`，200 JSON 即有效。
- **本机 Node/curl 连不上 shipx（2026-12-31）**：iMac Pro 上 Node 24 fetch、curl、`openssl s_client` 对 `shipx.zhonganonline.com:443` 全部挂死，Python urllib 与浏览器工具 100–150ms 即通。DNS 正常（172.20.127.77）。后果：`platform-shipx` 所有技能脚本 30s 超时，与登录态无关。11 月同机脚本是通的，原因待查（疑 Node 版本 / TLS 栈 / 零信任客户端）。
- **MCP 启动受阻**：`.pi/mcp/kb-auth-ts/node_modules` 缺 devDeps（tsx）且 SDK 版本不匹配（无 `server/mcp.js`），内网 npm 镜像当时不通；npx 缓存里有 tsx（`~/.npm/_npx/*/node_modules/.bin/tsx`）但 SDK 仍缺。要恢复 MCP 需 `npm install` 修依赖。
