# 众安 kb-auth 登录态机制

> Source: 2026-12-31 读 `/Users/suwenguang/za/jy/.pi/extensions/kb-auth/README.md`、`AGENTS.md` 与 `~/.cache/kb-auth/auth-store.json` 实测整理

## 一句话

登录态由 **za 浏览器代登录**负责：账号 + 密码（钥匙串）+ 动态令牌登录 → 读 `ATLANTIS_SESSION_ID` → 直接写入 `~/.cache/kb-auth/auth-store.json`；技能脚本直接读该文件。**原 Chrome 扩展「KB Auth Sync」→ MCP `kb-auth`（`:18765`）链路自 2026-12-31 起停用**（用户决定：「有你，就不用 pi 了，扩展的作用也是获取登录态」）。`.pi/APPEND_SYSTEM.md` 里「禁止向用户索要 Cookie 明文」的原则仍然有效。

## 默认路径：za 浏览器代登录（2026-12-31 起，用户指定后续都用这个）

无扩展 / 扩展不同步时的标准做法；**不依赖 MCP 运行**。

**固定参数**
- NSSO 登录账号：`wb_suwenguang001`；密码存 **macOS 钥匙串**（service `kb-auth-nSSO`，account 同账号），取用 `security find-generic-password -s kb-auth-nSSO -a wb_suwenguang001 -w`；**不要向用户索要密码**。用户改密后更新钥匙串：`security add-generic-password -U -s kb-auth-nSSO -a wb_suwenguang001 -w '<新密码>'`
- NSSO 登录页：`https://nsso.zhonganinfo.com/login.html?locale=zh_CN&service=<service>&target=<base64(平台首页)>`；直接打开平台首页会自动跳转，无需手拼
- 平台 → `serviceName`（注入时第 2 个参数，取自现有 auth-store）：shipx=`ship` · teamx=`za-cube` · panda=`za-cube`（AGENTS.md 称 panda 与 shipx 同构，待实测）· datastudio=`za-insight` · ark-ce=`za-ark-ce` · sky=`new-za-tech-sky-web` · seraph=`seraph-service` · lingxi=`za-open-bot`
- **代理**：众安站点必须经 `127.0.0.1:7890`。`inject.py` 是 Python，自动走系统代理无需处理；跑 `.pi/skills` 下的 tsx 技能脚本必须加前缀 `NODE_USE_ENV_PROXY=1 https_proxy=http://127.0.0.1:7890 http_proxy=http://127.0.0.1:7890`，否则 30s 超时

1. 浏览器打开平台首页 → 跳 NSSO 登录页（账号 + 密码 + 动态令牌）
2. 凭据一步取齐：`bash .pi/scripts/za-login/creds.sh` → 输出 `PASSWORD=` / `TOTP=` / `TOTP_LEFT=`（密码来自钥匙串，令牌由 `totp.py` 现算）；`TOTP_LEFT` <10 就等下一窗口重跑
3. 填表顺序：账号 → 密码 → **最后**填令牌并立刻点登录（30s 窗口）；密码只出现在工具调用参数里，**回复中不得回显**
4. 登录成功后 `evaluate` 读 `localStorage.getItem('ATLANTIS_SESSION_ID')`（及 `ATLANTIS_SERVICE_NAME`）
5. 注入：`SES='<session>' python3 .pi/scripts/za-login/inject.py <platform> <serviceName> [probeUrl]`（写前自动备份；`source=za-browser`；probeUrl 省略则 `validation.ok=null`）
6. **验证以浏览器内 `credentials:'omit'` 调真接口为准**（shipx：`POST /deckjob/ship/api/v1/publishes/list?version=v2&…` → 200 JSON）

**验收标准（2026-12-31 实测通过，改动后按此复验）**
1. `creds.sh` 输出三行，`TOTP` 为 6 位、`TOTP_LEFT` ∈ [1, 30]
2. 登录后离开 `nsso.zhonganinfo.com` 到达平台页，`localStorage.ATLANTIS_SESSION_ID` 非空
3. `inject.py shipx ship` 退出码 0；`platforms.shipx.source == "za-browser"`；出现新 `.bak-*`
4. 浏览器内 `credentials:'omit'` POST 真接口 → `200` JSON（含 `total`）
5. 带代理前缀跑 `shipx_list.ts` → 日志 `source=za-browser` 且返回 JSON 列表

**禁止项**
- 密码 / TOTP 种子内容 / session 明文不进任何记忆、知识、脚本、需求文档
- 回复文本不回显密码与完整 session（`fill` 参数不可避免，但不进回复）
- 不用在线二维码解码服务处理种子图
- 不动 `auth-store.json` 其他平台条目及顶层 `extensionLastSeen` / `syncRejections`
- 不放宽探活判据（`200 text/html` 一律无效）
- 不启动 / 修复 kb-auth MCP 与 Chrome 扩展，除非用户要求回退

凭据规则：密码只存 **macOS 钥匙串**（`kb-auth-nSSO`），TOTP 种子只存 `~/.cache/kb-auth/totp-seed.png`（权限 600）；**两者都不写进记忆 / 知识 / 脚本文件**，`creds.sh` 运行时现取。密码会出现在浏览器 `fill` 的工具调用参数里（不可避免），但**回复文本中绝不回显**。

## 历史链路与组件（Chrome 扩展 / MCP，2026-12-31 起停用）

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
- **刷新步骤**：对目标平台重跑上方「za 浏览器代登录」SOP（登录 → 读 session → `inject.py` 注入 → 浏览器内验真接口）。
- **扩展 / MCP 不需要起**：已停用。`auth-store.json` 格式仍与扩展 `/sync` 写入的一致，日后若要恢复扩展同步，修好 `.pi/mcp/kb-auth-ts` 依赖（`npm install --proxy http://127.0.0.1:7890`）即可，文件无需迁移。
- **灰标「未校验」**：neptune / bops / alignment / data-factory / sky-eye 无鉴权探活接口，`validation.ok=null`，同步成功只代表读到了字符串，用前要心中有数。

## 新增平台要改的地方（摘要，历史：扩展 / MCP 已停用）

扩展侧：`src/config/constants.js`（labels / config / order）+ `popup/popup.js`（labels / order / loginUrls）+ `src/services/collect.js` 分派 + `manifest.json` host_permissions。
MCP 侧五处：`constants.ts`（PLATFORMS + TOOLS_VERSION 递增）/ `normalize.ts` / `store.ts` 不改 / `import-manual.ts` / `server.ts`。详见 `AGENTS.md` 第 9–10 节。

## Related

- **本页即 za 自身工具链改动的 docfirst spec 正本**（用户 2026-12-31 裁决：登录态 / 工具链「跟项目没啥关系，不走需求」，**不进 `jy-knowledge/需求池`**）。改 SOP 前先在此落契约 / 验收 / 禁止项，再动手。
- [众安研发经验与踩坑教训](za-dev-lessons.md) — 平台注意事项（shipx / 绿洲）与 umi.js 取包假阴性
- [众安项目群](../entities/zhong-an-projects.md) — 四条系统线与工作区布局
- [目录即状态的 Agent 驱动开发模式](../concepts/agent-driven-kb-dev-pattern.md) — kb-auth 是「规矩落成门禁」思路在鉴权层的体现

## 踩坑（2026-12-31 用 za 浏览器代登录实测）

- **无扩展时的注入路径**：浏览器登录 → `localStorage.getItem('ATLANTIS_SESSION_ID')` → 按 `{payload:{ok,session,serviceName,validation}, updatedAt(秒), source}` 直接写 `auth-store.json`（等价于 `/sync` 的 `store.setPlatform`）。MCP 没起也能写；写前备份，`source` 标 `za-browser` 以便溯源。
- **NSSO 登录三要素**：账号 + 密码 + 动态令牌（TOTP，30s 窗口）。令牌二维码是 `otpauth://` 种子，本机用 `opencv-python-headless`（需 `numpy<2`）解码 + 标准 HMAC-SHA1 计算；令牌要在填表前一刻算，剩 <10s 就等下一窗口。
- **shipx 探活 URL 已过时**：`PROBE_CONFIG.shipx.probeUrl = /api/publish/list` 在非浏览器环境下**对任何请求都回 `200 text/html`**，带不带 session 都一样——是假阳性。真接口是 `POST /deckjob/ship/api/v1/publishes/list?version=v2&…`，带 `x-usercenter-session` + `x-service-name: ship`，200 JSON 即有效。
- **众安站点必须走代理，curl/Node 不读系统代理（2026-12-31 已解）**：iMac Pro 上 Node fetch、curl、`openssl s_client` 对 `shipx.zhonganonline.com:443` 全部挂死，而 Python urllib 与浏览器 100–150ms 即通——因为 macOS 系统代理（HTTP/HTTPS/SOCKS）指向 `127.0.0.1:7890`，Python 与浏览器自动读取，curl / Node / openssl / git / npm 不读。**Node 的 fetch 连 `https_proxy` 环境变量默认都不认**，必须 `NODE_USE_ENV_PROXY=1`（Node ≥24）。修复：`NODE_USE_ENV_PROXY=1 https_proxy=http://127.0.0.1:7890 http_proxy=http://127.0.0.1:7890 tsx shipx_list.ts` → 正常返回。注意 `lsof -i :7890` 可能看不到代理进程（权限），以 Python `urllib.request.getproxies()` 为准。已排除：DNS 单 A 记录无 IPv6；`minVersion TLSv1` + 全套 ciphers 仍挂死 → 与 TLS 栈 / Node 版本无关。
- **MCP 启动受阻（无需修复——2026-12-31 用户决定停用扩展 / MCP）**：`.pi/mcp/kb-auth-ts/node_modules` 缺 devDeps（tsx）且 SDK 版本不匹配（无 `server/mcp.js`）；npx 缓存里有 tsx（`~/.npm/_npx/*/node_modules/.bin/tsx`）但 SDK 仍缺。恢复步骤：`npm install --proxy http://127.0.0.1:7890`（内网 npm 镜像 `repo.zhonganinfo.com` 同样要走代理，之前「镜像不通」就是没带代理）。
