<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/header/graph.svg?title=bilibili-live-stealth&subtitle=Stealth+viewer+userscript+for+Bilibili+Live&logo=bilibili&align=left&mode=dark" />
    <img alt="bilibili-live-stealth" src="https://shieldcn.dev/header/graph.svg?title=bilibili-live-stealth&subtitle=Stealth+viewer+userscript+for+Bilibili+Live&logo=bilibili&align=left&mode=light" />
  </picture>
</p>

<p align="center">
  在 B 站直播间尝试隐身观看，并从登录态历史接口补回游客弹幕中脱敏的昵称。
</p>

<p align="center">
  <a href="./LICENSE"><img src="https://shieldcn.dev/github/license/Hello-Moeka/bilibili-live-stealth.svg?variant=secondary" alt="AGPL-3.0 License" /></a>
  <a href="./bilibili-live-stealth.user.js"><img src="https://shieldcn.dev/badge/Tampermonkey-v2.1.2-52525b.svg?variant=secondary&logo=tampermonkey" alt="Tampermonkey v2.1.2" /></a>
  <a href="./src/http-hook.js"><img src="https://shieldcn.dev/badge/JavaScript-ES2020-52525b.svg?variant=secondary&logo=javascript" alt="JavaScript ES2020" /></a>
  <a href="./package.json"><img src="https://shieldcn.dev/badge/Node.js-Build%20%26%20Test-52525b.svg?variant=secondary&logo=nodedotjs" alt="Node.js Build and Test" /></a>
</p>

<p align="center">
  <a href="#安装与使用">安装与使用</a> ·
  <a href="#工作原理">工作原理</a> ·
  <a href="#功能边界与权衡">功能边界与权衡</a> ·
  <a href="#开发与测试">开发与测试</a> ·
  <a href="#致谢与参考">致谢与参考</a>
</p>

---

> [!NOTE]
> 用户脚本 [`bilibili-live-stealth.user.js`](./bilibili-live-stealth.user.js)（版本 `2.1.2`）匹配 `*://live.bilibili.com/*`，通过 `@run-at document-start` 与 `@grant unsafeWindow` 在页面建连前注入；**隐身模式默认恒开、无 UI 面板与开关**，装上即生效。

## 适用场景

- 只想安静观看直播、不希望触发进房广播打扰主播的用户
- 接受“粉丝勋章亲密度不涨”，优先阻断在线心跳上报的用户
- 希望在启用前明确了解接口改写原理、适用范围与已知局限的用户

## 安装与使用

1. 在浏览器中安装 [Tampermonkey](https://www.tampermonkey.net/) 扩展。
2. 打开 Tampermonkey 管理面板 → 新建脚本 → 粘贴 [`bilibili-live-stealth.user.js`](./bilibili-live-stealth.user.js) 全部内容并保存。
3. 打开任意 `https://live.bilibili.com/` 直播间，脚本在 `document-start` 阶段自动接管 `XMLHttpRequest`、`fetch` 与 `WebSocket`。

## 工作原理

脚本采用四层客户端拦截方案（参考 [哔哩直播隐身](https://greasyfork.org/zh-CN/scripts/581010) v1.2.2 的实现思路）：

| 层次 | 拦截目标 | 处理方式 | 预期作用 |
| --- | --- | --- | --- |
| 1. 进房信息请求 | `fetch` 字符串 URL 含 `getInfoByUser` | 将查询参数中当前路径房间号替换为假号 `27227` | 服务端按假房间处理，不广播真实房间进房消息，同时维持页面正常返回 |
| 2. 弹幕鉴权请求 | `fetch` 字符串 URL 含 `getDanmuInfo` | 强制设置 `credentials: 'omit'` | 不携带登录 Cookie 获取游客弹幕连接 token，减少身份暴露 |
| 3. WS 认证与弹幕修复 | `WebSocket` `op=7` 认证包与 `#chat-items` | 将 `op=7` JSON 包中的 `uid` 改为 `0`；监听弹幕 DOM 并用登录态 `history` 接口回查 | 避免长连接以登录用户身份进房，同时尽力补回游客连接下被脱敏的弹幕昵称 |
| 4. 在线心跳上报 | XHR 与 `fetch` 命中 `data.bilivideo.com/log/web/` | 阻断真实请求并伪造 `200` 成功 JSON `{"code":0,"message":"OK","data":{}}` | 拦截 `te9Kl`（进房首包）与 `s82Tq`（周期心跳），避免出现在在线人数/在线列表 |

<details>
<summary>技术实现细节：请求拦截与弹幕昵称修复机制</summary>

- **HTTP Hook（[`src/http-hook.js`](./src/http-hook.js)）**：
  - 在 `XMLHttpRequest.prototype.open` 阶段捕获 URL 含 `history`（且不含 `|`）的历史弹幕接口地址并缓存到 `window.__blsHistoryApi`。
  - XHR `send` 命中 `BLOCKED_URLS` 时直接伪造 `readyState = 4`、`status = 200` 并触发 `readystatechange` / `load`；若伪造异常则降级放行真实请求，避免破坏直播观看。
  - `fetch` 除拦截心跳外，仅当入参为字符串且命中 `getInfoByUser` / `getDanmuInfo` 时改写参数或 `credentials`。
- **WebSocket Hook 与脱敏修复（[`src/ws-hook.js`](./src/ws-hook.js)）**：
  - 通过 `Proxy(win.WebSocket, { construct })` 拦截 `ws.send()`，按 16 字节固定包头解析 `op`；仅改写 `op === 7` 且 body 为含 `uid` 字段的 JSON 包，其余如 `op=2` 心跳或非标准帧原样透传。
  - 使用 `MutationObserver` 监听 `#chat-items`（节点未挂载时每 1 秒轮询，最多 15 秒）：对 `data-ct=""` 的弹幕节点隐藏显示；对 `data-uid="0"` 且有非空 `data-ct` 的弹幕，通过 `XMLHttpRequest`（`withCredentials = true`）携带浏览器登录态请求 `history` 接口构建 `check_info.ct -> { uid, name }` 映射并写回 `data-uname`、`data-uid` 与 `.user-name`。
  - `history` 响应本地缓存 60 秒（切换房间 API 变更自动失效），并发脱敏弹幕共享同一进行中请求；目标 `ct` 尚未写入或请求异常时最多重试 5 次（间隔 1 秒，重试时跳过旧缓存强制刷新），耗尽后进入 10 秒失败冷却。

</details>

## 功能边界与权衡

> [!WARNING]
> **生效范围与限制**：以上接口行为最初基于 2026-08-19 对 B 站直播核心 bundle `blfe-live-room/app.js` 的调研，并在 2026-09-29 补充了直播页 DOM 属性与跨源登录态 `history` 适配；平台机制可能随版本更新调整，**进房隐身与在线榜效果仍需结合当前直播间页面实测，脚本无法保证平台服务器不记录访问**。

- **亲密度不涨（预期行为）**：当前 B 站网页版亲密度上报同走 `data.bilivideo.com/log/web/`，已被脚本阻断。隐身与亲密度统计同源，二者不可兼得。
- **弹幕昵称修复边界**：仅当 `history` 接口返回对应弹幕的 `check_info.ct` 且浏览器处于有效登录态时才能补回真实昵称；未入历史接口的实时弹幕及送礼等非弹幕消息不做补查，仍可能显示脱敏昵称。
- **拦截入口限定**：`getInfoByUser` 与 `getDanmuInfo` 改写目前作用于 `fetch` 字符串 URL 调用（不包含 `Request` 对象或 XHR 发起的同名请求）；`history` 接口地址依赖于页面曾通过 XHR `open` 请求过含 `history` 的接口。
- **账号与风控风险**：脚本仅在客户端阻断主动上报或修改请求参数，不涉及刷量操作，封号风险较低；异常高频访问时接口仍可能返回 `-352`（针对 IP 的临时风控，通常自动解除）。

## 开发与测试

```bash
npm install      # 安装 devDependencies (jsdom, mocha)
npm test         # 运行全部 22 个单元测试与构建验证
npm run build    # 或 node build.js：将 src/*.js 内联构建 bilibili-live-stealth.user.js
```

<details>
<summary>项目结构与二次文档说明</summary>

| 路径 | 说明 |
| --- | --- |
| [`src/http-hook.js`](./src/http-hook.js) | `XMLHttpRequest` / `fetch` 拦截、假房间号替换、游客 token 处理与心跳伪造 |
| [`src/ws-hook.js`](./src/ws-hook.js) | `WebSocket` `op=7` 认证包 `uid=0` 改写与基于 `history` 接口的弹幕脱敏修复 |
| [`build.js`](./build.js) | 读取 `package.json` 版本号并将 `src/*.js` 内联生成 [`bilibili-live-stealth.user.js`](./bilibili-live-stealth.user.js) |
| [`test/`](./test/.mocharc.json) | Mocha + JSDOM 测试套件（共 4 个测试文件、22 个用例：[`build.test.js`](./test/build.test.js)、[`build-runtime.test.js`](./test/build-runtime.test.js)、[`http-hook.test.js`](./test/http-hook.test.js)、[`ws-hook.test.js`](./test/ws-hook.test.js)） |
| [`docs/superpowers/`](./docs/superpowers/specs/2026-08-19-bilibili-live-stealth-design.md) | 2026-08-19 v1 规划期设计文档与实现计划归档快照（已标注与现状差异） |

</details>

## 致谢与参考

- 隐身方案思路参考 [哔哩直播隐身](https://greasyfork.org/zh-CN/scripts/581010) by moranjianghe
- [andywang425/BLTH](https://github.com/andywang425/BLTH) 的隐身入场模块提供了 `getInfoByUser` 参数线索
- [bilibili-API-collect](https://github.com/SocialSisterYi/bilibili-API-collect) 提供的直播相关接口文档

## 许可证

本项目基于 [AGPL-3.0](./LICENSE) 协议开源。
