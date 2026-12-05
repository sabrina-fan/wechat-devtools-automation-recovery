---
name: wechat-devtools-automation-recovery
description: Diagnose and recover WeChat Mini Program DevTools, preview, and real-device verification when automation cannot connect, stale artifacts or native layers cause blank screens, mobile JavaScript compatibility breaks page loading, or realtime ASR fails before final transcription.
---

# WeChat DevTools automation recovery

Use this skill when the mini-program build is available but DevTools automation reports connection failure, timeout, or "target project window is not opened with automation enabled".

For an IDE-only interaction the protocol cannot perform, use the [`cua-driver` fallback](../wechat-miniprogram-devtools-qa/references/acceptance-protocol.md#6-computer-use-fallback). After the action, retry the original protocol probe; a working IDE window does not prove the automation connection recovered.

## Clean artifact before recovery

小程序内置图片统一使用 JPG；不要压缩为 WebP，体验版/真机可能无法加载而只显示纯色背景。

Do not diagnose a connection, blank-screen, or stale-module report against an old imported bundle. Before every recovery attempt and before handing a manual/real-device check to the user:

```bash
CLI="/Applications/wechatwebdevtools.app/Contents/MacOS/cli"
ARTIFACT="/absolute/path/apps/miniprogram/dist/build/mp-weixin"
IDE_PORT=9420

rtk proxy "$CLI" cache --project "$ARTIFACT" --port "$IDE_PORT" --clean file
rtk proxy "$CLI" cache --project "$ARTIFACT" --port "$IDE_PORT" --clean compile
rtk proxy pnpm --filter @heirloom/miniprogram build:mp-weixin
```

Adapt the build command and artifact to the repository. Reimport only the fresh local artifact and wait for DevTools to compile it. Never use `storage`, `auth`, or `all` as routine recovery because that changes test state; clear those only when the failure is proven to be in that specific subsystem. In the final handoff, name the cleared cache types, build result, artifact path, and the steps that were or were not verified.

Treat the current working tree—not Git `HEAD`—as the source of the recovery run. This includes committed files, tracked-but-uncommitted changes, and relevant untracked source files. Before reusing a stack or preview:

- inventory changes with `rtk proxy git status --short` without stashing, resetting, cleaning, or switching them away;
- verify every reused API or Worker process cwd and confirm its running `dist` contains a stable marker from each affected current source change;
- verify a stable compiled marker in the rebuilt mini-program artifact before creating a new preview or QR.

A repository build normally reads the current filesystem, but an old process, stale `dist`, DevTools cache, or previous QR can still expose older code. Do not report that the latest code is running until those provenance checks pass.

## First classify the failure

Do not restart the API, MySQL, Redis, or Worker just because the automator cannot connect. Check the application stack separately, then inspect the DevTools port:

~~~bash
PORT=9420
lsof -nP -iTCP:$PORT -sTCP:LISTEN
ps -axo pid,ppid,stat,command | rg -i 'wechatwebdevtools|Electron --cli'
~~~

The current macOS DevTools can expose separate IDE and automation ports, and may also split listeners by process/address family:

- the CLI parent/Electron process usually listens on the IDE HTTP port (for example `127.0.0.1:9420`) and may return ordinary HTTP `404`;
- the DevTools child owns the `miniprogram-automator` WebSocket on the explicit automation port (for example `*:9422`), often through an IPv6 listener.

Do not treat an HTTP listener on 9420 as proof that automator is available. Test the automation port with all loopback forms before restarting anything:

~~~js
const endpoints = [
  "ws://localhost:" + AUTO_PORT,
  "ws://[::1]:" + AUTO_PORT,
  "ws://127.0.0.1:" + AUTO_PORT,
];
~~~

Prefer `ws://localhost:$AUTO_PORT` or `ws://[::1]:$AUTO_PORT`; if only IPv4 works, use it but keep the process/listener evidence. A failed connection to the IDE HTTP port is a DevTools transport mismatch, not an API outage.

## Start the right DevTools mode

Use the installed CLI, the absolute release artifact, and a separate automation port. On the current macOS CLI, `--auto-port` is accepted by the parser even though it is missing from `auto --help`; the old `miniprogram-automator` package still needs it:

~~~bash
CLI="/Applications/wechatwebdevtools.app/Contents/MacOS/cli"
ARTIFACT="/absolute/path/apps/miniprogram/dist/build/mp-weixin"
IDE_PORT=9420
AUTO_PORT=9422
"$CLI" auto --project "$ARTIFACT" --port "$IDE_PORT" --auto-port "$AUTO_PORT"
lsof -nP -iTCP:$IDE_PORT -sTCP:LISTEN
lsof -nP -iTCP:$AUTO_PORT -sTCP:LISTEN
~~~

Read "$CLI auto --help" first, but verify the actual WebSocket listener with `lsof`; do not blindly use the IDE HTTP port. If the IDE HTTP server is already running, reuse its known port and choose an unused automation port. Quit only the known DevTools instance when a port must be changed; do not kill an unknown process.

## Verify a real protocol operation

Connection alone is insufficient. Use a bounded script and perform navigation, runtime evaluation, and a screenshot:

~~~js
import automator from "miniprogram-automator";

const mp = await automator.connect({ wsEndpoint: "ws://localhost:9422" });
await mp.reLaunch("/pages/example/index");
const page = await mp.currentPage();
await page.waitFor(1000);
const state = await mp.evaluate(() => ({
  route: getCurrentPages().at(-1)?.route,
  platform: wx.getSystemInfoSync().platform,
}));
await mp.screenshot({ path: "tmp/devtools-automation.png" });
await mp.disconnect();
~~~

In the installed miniprogram-automator version, runtime evaluate belongs to mp; page.evaluate is not available. Put timeouts around connect, navigation, evaluation, and screenshot so a protocol hang becomes explicit evidence.

## Operations verified on the current project

The following operations were run against the release artifact and local DevTools simulator, using an explicit automation port:

| Operation | Result | Important behavior |
| --- | --- | --- |
| cli auto with an absolute project path only | insufficient | It can leave 9420 as an IDE HTTP listener; `curl` may work while automator gets 404. |
| cli auto with `--port 9420 --auto-port 9422` | pass | The DevTools child listened on the explicit automation port. |
| automator connect to 9420 | fail | It reached the CLI/IDE HTTP listener, not the WebSocket target. |
| automator connect to localhost or [::1]:9422 | pass | It attached to the DevTools child process. |
| checkVersion and systemInfo | pass | The simulator reported platform devtools and screen geometry. |
| reLaunch, navigateTo, navigateBack | eventually pass | A route change can finish after the method timeout; re-check currentPage and pageStack. |
| currentPage and pageStack | pass | Use them as the authoritative navigation evidence. |
| mp.evaluate | pass | Use it for getCurrentPages and wx runtime state. |
| page.data | pass with caveat | Release builds expose compressed keys; report shape/keys only, not raw content. |
| page.$ / page.$$ and element size/text/WXML | pass | Bound every selector operation; avoid dumping user text or full WXML. |
| pageScrollTo and page.scrollTop | pass | Scroll operations are protocol-verifiable. |
| element.tap | pass with caveat | A tap can trigger delayed application navigation; wait and inspect the page stack afterward. |
| simulator screenshot | pass | Keep the screenshot as UI evidence, separate from API/DB evidence. |

Navigation methods are not transaction acknowledgements. A timeout or a stale returned Page object is not enough to declare failure: wait briefly, then read currentPage and pageStack. If the route changed, record the operation as eventually successful and investigate the page lifecycle only if the final state is wrong.

## Page metadata errors after rebuilds

`getPageMetaByWebviewId(...)` 返回 null 或 `rawPath` 报错不能单独证明 watch 是根因。
2026-11-06 合成工程实测还观察到：WebSocket 已连接、工具层可截图，但模拟器显示
“启动失败”或页面查询超时；因此“连上端口”不等于运行时可用。

1. 确认同一输出目录无并行编译，等待修改后新的 `MP_QA_READY`。
2. 首次连接先等入口路由与内容可查询，再保存旧页面实例并导航；同路由重载传
   `waitForPage` 的 `previousPage`，另核对本次修改特有的运行时值。导航回调的
   元数据异常可以保留为证据，但不能跳过后续条件与真实交互核验。
3. 原会话持续失败时，保留截图/协议证据；对同一绝对产物路径和同一自动化端口，
   至多再执行一次 `cli auto`，断开旧连接并有界重新连接。CLI 子进程也须设总超时，
   超时只终止本轮启动的 CLI；不清缓存、不重启业务栈、不批量杀 DevTools。
4. 重新核对新版本、中文输入、点击回显与截图。失败则明确结束该轮，不继续付费检查。

本轮证据：v1→v2 的增量构建 261ms 就绪，旧会话等待失败，重新启用该项目自动化后
v2 的文字、交互与截图通过；修改至恢复验收共 28.9s（包含失败等待），不是零成本恢复。
详见 [实测报告](../../../docs/testing/devtools-qa-live-20261106.md)。
这证明该案例的恢复可行，不证明全部 SDK/DevTools 错误均能靠重开解决。

## Screenshot timeout before the simulator is ready

`miniprogram-automator` 0.12.1 的 `mp.screenshot()` 调用 `App.captureScreenshot`。模拟器启动失败时，`Tool.getInfo` 仍可能正常返回，而 `App.getCurrentPage`、`App.captureScreenshot` 超时。先取工具层的模拟器截图，读取实际启动错误；API 健康检查失败不能单独解释截图协议超时。

当前安装的 DevTools 支持 `mp.send("Tool.captureSimulatorScreenshot")`，返回 `{ data }`，其中 `data` 是 PNG data URI。给请求加超时，去掉 `data:image/png;base64,` 前缀后按 base64 保存。此通道可以拍到模拟器启动错误页；错误页截图用于诊断，不能作为业务 UI 验收通过的证据。

并行构建会清空同一个输出目录。若缺失组件产物，先等完整构建结束；需要隔离时直接构建到独立输出目录，并执行相同的构建后处理，不复制正在构建的目录。独立项目应使用自己的自动化端口；页面切换期间 `getCurrentPage` 可能暂时返回 page metadata 错误，应在有界轮询中等待目标路由。最终仍须真实点击、检查边界状态并逐张审阅截图。

## Blank screenshot with non-zero page geometry

If `currentPage` is the expected route and selector geometry is non-zero but the simulator screenshot is uniformly white, inspect native components before blaming API data. In this project, an always-visible empty `<page-container>` used for `beforeleave` can render an opaque full-screen native surface in the current DevTools simulator, even with `overlay=false`; the Vue nodes remain measurable underneath it.

Keep the system-back guard, but make the empty container visually inert and verify both UI and navigation interception:

~~~vue
<page-container
  :show="backGuardVisible"
  :overlay="false"
  custom-style="background: transparent; width: 1px; height: 1px; opacity: 0;"
  @beforeleave="handleBackGuardBeforeLeave"
/>
~~~

Rebuild the imported artifact, capture a screenshot, then use `mp.native().navigateLeft()` and confirm the route remains on the guarded page while the leave flow runs. Geometry alone is not visual acceptance.

If the page also contains a native video or another platform-rendered surface, treat it as a separate lifecycle owner: use the packaged asset directly for bundled media, clear its source or unmount it on `onHide`/unmount, and keep a static fallback until the first frame is ready. Do not copy one packaged video into `USER_DATA_PATH` for every component instance; that can create misleading `saveFile` storage-limit failures and native-layer leftovers across page switches.

## Real-device blank pages and mobile JavaScript compatibility

A preview QR identifies one uploaded compiled mini-program snapshot. The phone downloads that frontend package from WeChat; it does not read source files or hot-reload from the developer's Mac. The compiled package can still call a LAN API such as `http://192.168.x.x:3000/api/v1`, so frontend provenance and backend reachability must be checked separately. An old QR continues to open its old snapshot; after any source fix, rebuild and generate a new QR.

When DevTools renders a page but the same preview is blank on a phone, inspect shared imports before blaming API data. A module-level browser global can throw before Vue mounts and blank every page importing that module. `TextDecoder` is not universal across WeChat mobile JavaScript runtimes:

- do not instantiate it unconditionally at module load with `const decoder = new TextDecoder()`;
- feature-detect it through `typeof globalThis.TextDecoder === "function"` and provide a UTF-8 fallback for binary messages;
- add a regression check that the module remains loadable when `TextDecoder` is absent;
- retest every page sharing the import, then clear `file` and `compile`, rebuild the current working tree, and generate a new preview QR.

Treat this as a runtime-compatibility failure when several pages sharing one import are blank only on the phone. Treat it as stale provenance only when the new compiled marker is absent from the uploaded artifact. Treat API failures separately: a healthy page should render its loading or error state rather than disappear before mount.

## File-storage error triage

For `saveFile:fail exceeded the maximum size of the file storage limit`:

1. Run the clean-artifact preflight above, especially the DevTools `file` cache cleanup, then retry the same route.
2. Check the app's saved-file list and inspect the actual `saveFile`/`downloadFile` callers. A zero-file/zero-byte list after the error is evidence for DevTools temporary/compiler pollution, not proof that the product's recording or PDF path is wrong.
3. Preserve legitimate business files. Remove or change a write only after the clean-cache retry and call-site inspection identify it as the cause.

## Uploaded image black/gray screen triage

Treat a black, gray, or apparently empty image as a boundary failure. Prove each boundary in order: selected file → decoded source dimensions → canvas export → upload response → persisted object → authenticated download → `getImageInfo` → page image node → screenshot. An upload success response alone does not prove that the rendered bytes are usable.

For canvas-based avatar or cover processing, keep the export rectangle and the CSS canvas size identical in CSS pixels. A canvas hidden with `width: 1rpx; height: 1rpx` while `canvasToTempFilePath` reads a larger rectangle can produce transparent or invalid output that renders as a black/gray block. Mount the canvas for the whole export, wait for the next render tick, draw a solid background before exporting JPEG, wait for `draw(false, callback)`, and only then call `canvasToTempFilePath`. Keep the canvas off-screen with a real export-sized box; do not collapse it to one pixel.

Separate two common causes instead of masking both with CSS:

- If the exported file dimensions or `getImageInfo` fail, fix the canvas lifecycle and dimensions first.
- If dimensions are valid but transparent regions become dark after JPEG conversion, fill the canvas background before drawing the source image.
- If the download succeeds but the image node cannot decode it, inspect the response `Content-Type` and temporary-file suffix; copy a real business image to a stable `.jpg` path when the runtime supplies an extensionless file.

For a cover overlay, judge geometry before visual blending. Temporarily remove the photo scale and gradient, render the source at 100%, and compare the four corners and the regions that must remain uncovered. Measure the actual rendered cover rectangle because a parent may override the component's nominal `400rpx × 534rpx` size. After the raw image is aligned, apply one uniform scale to the image and its veil together, then restore the gradient. A gradient must soften a known edge; it must not hide an unknown offset.

The recovery is complete only when a fresh build has been imported after clearing the `file` and `compile` caches, the exported image has valid dimensions and decodes, the page image node is non-zero, and a screenshot shows the intended pixels. Record real-device validation separately; DevTools rendering does not prove phone decoding or camera/album behavior.

## Creation-page exit and background work

When recovery includes a chat or question page, verify behavior across lifecycle entry points, not only a visible tap:

- Header back, Android/system `onBackPress`, and the `page-container @beforeleave` handler should share one exit function. iOS swipe-back or a hide/unload path that bypasses `onBackPress` needs a detached fallback, guarded by a suppression flag so an explicit exit is not submitted twice.
- Batch submission at exit/hide/unload, new conversation, or mode switch is intentional. Wait for bounded recording, transcription, and message-write promises, then recompute committed content. A busy flag or failed bubble alone must not trigger memoir generation.
- Mark processing and enqueue the summary request with a stable work-scoped idempotency key; do not await full model generation before navigating. The home page/module-level runner polls, retries, and resumes in the background. Verify explicitly that the second and third chat rounds are not blocked by the earlier summary.
- With no newly committed content, verify that the model is not called and the insufficient-content behavior is preserved.
- The explicit back path and the lifecycle fallback must share submission/navigation semantics even if a bypassed lifecycle path cannot show the exact same in-page notice. When a shared guard or native component changes, rerun every page that mounts it.

## CLI variants and authorization boundary

The installed direct DevTools CLI is the proven local bootstrap path; pass the IDE port and an explicit automation port:

~~~bash
CLI="/Applications/wechatwebdevtools.app/Contents/MacOS/cli"
"$CLI" auto --project "/absolute/path/apps/miniprogram/dist/build/mp-weixin" --port 9420 --auto-port 9422
~~~

The newer wechatide skill CLI was also invoked. Its first call requested a one-time toolCall authorization and returned a pending task instead of running the project operation. Treat that as an authorization/setup boundary, not an application failure; do not keep retrying it blindly. No MCP transport was used or verified in this workflow, so do not document MCP commands as working.

## Realtime ASR boundary verified in the local mini-program

Do not infer realtime success from the final transcript. This project deliberately falls back to uploaded recording-file transcription when the realtime path is empty, so “text appears after release” proves only the batch fallback. Diagnose the realtime path in this order:

1. **Ticket:** call `/realtime-asr/ticket` and verify only the response shape, expiry, engine, and `voiceFormat`; never print the signed URL or credentials. The recorder emits MP3, so Tencent `voice_format` must be `8`.
2. **Provider:** use a short real-time-rate audio probe against the signed Tencent WebSocket. Confirm incremental results arrive while audio is still being sent before changing page code.
3. **Recorder frames:** use MP3, 16 kHz, mono, a valid bitrate, and `frameSize`. Use cross-platform `audioSource: "auto"`; `voice_recognition` is Android-only and can leave iOS with a valid final file but no usable realtime frames.
4. **Socket:** on WeChat prefer native `wx.connectSocket` and keep `uni.connectSocket` only as a non-WeChat fallback. The uni adapter can return a Promise-like wrapper without `onMessage` even when the underlying SocketTask works. Validate the public-platform Socket legal domain against the actual URL returned by the ticket. In the current server-relay path, the mini-program first calls the API over `https://<api-host>`, then opens `wss://<api-host>/api/v1/realtime-asr/stream?...`; configuring only a provider's direct WebSocket host does not authorize the relay host. `urlCheck:false` is not production configuration.
5. **Protocol parsing:** support legacy `result.voice_text_str` from either `result` or `result_list`, using `slice_type` for interim/final text. Also support V2 `sentences.sentence_list`, using `sentence_type` and `sentence_id`. Decode binary messages without assuming `TextDecoder` exists on the phone.
6. **Finish:** allow the final recorder frame to enter the queue before sending `{"type":"end"}`, then wait for Tencent's final response with a bounded timeout.
7. **UI:** bind interim and finalized segments separately and keep connection failures visible; silently falling back hides the broken realtime boundary.

Tencent expects audio near 1:1 realtime pacing, commonly about 200 ms per packet. If a slow connection queues many frames, do not flush a long backlog as one burst when logs show provider pacing errors such as 4000; drain it at recording pace. Do not add paced draining without that evidence.

Verify the page status reaches listening, `onFrameRecorded` produces non-empty buffers, the native SocketTask sends binary data, Tencent returns an incremental payload, and the bound preview changes before stop. DevTools automation normally produces no real microphone frames, so only a real-device test can close the last boundary. After the device succeeds, record that the exact newly generated QR was used; an earlier QR is a different frontend snapshot.

### WeChat server-domain whitelist and relay boundary

Treat each server-domain field as an allowlist for a different client API. A successful ticket request proves only the `request` entry; it does not authorize the following WebSocket connection.

| Field | Authorizes | Current project decision |
| --- | --- | --- |
| `request` 合法域名 | `wx.request` / `uni.request` HTTPS API calls | Use the API host, for example `https://api.sgsy.cc`; the API path is not entered here. |
| `socket` 合法域名 | `wx.connectSocket` / `uni.connectSocket` WebSocket calls | Use the host in the ticket URL, for example `wss://api.sgsy.cc` for the server relay. A direct provider host alone is insufficient. |
| `uploadFile` 合法域名 | `wx.uploadFile` / `uni.uploadFile` HTTPS uploads | Add the host only when the client uploads directly to it; it does not affect WebSocket or ordinary API requests. |
| `downloadFile` 合法域名 | `wx.downloadFile` / `uni.downloadFile` HTTPS downloads | Add the host only when the client downloads files directly from it; it does not affect WebSocket or uploads. |
| `udp` 合法域名 | Mini-program UDP socket APIs | Leave empty when the app has no UDP client path. |
| `tcp` 合法域名 | Mini-program TCP socket APIs | Leave empty when the app has no TCP client path. |
| `DNS` 预解析域名 | DNS pre-resolution optimization | Optional performance configuration; it does not authorize an API or socket call. |
| `预连接` 域名 | Connection pre-establishment optimization | Optional performance configuration; keep it within the platform's stated subset rules. It does not replace `request` or `socket`. |

Enter multiple domains with an English semicolon, use the required protocol, host, and any explicit port, and omit paths, query strings, spaces, and a trailing semicolon. For this incident the effective production values were:

```text
request:     https://api.sgsy.cc
socket:      wss://asr.cloud.tencent.com;wss://api.sgsy.cc
uploadFile:  https://api.sgsy.cc
downloadFile: https://api.sgsy.cc
```

For one reproduction, match the diagnostic session ID and timestamp. `ticket_issued` plus the phone's `connection_error`, with no `upstream_failed` or `session_closed`, means the request reached the API but the client WebSocket did not reach the relay; check the socket allowlist, returned `wss` URL, stale package, and package provenance first. Once an upstream or session event appears, the socket boundary has been crossed and provider/relay diagnostics become relevant. Changing the backend does not update an installed mini-program package; when the compiled API URL or socket path changes, rebuild, upload, publish, and retest the exact new package.

（历史说明，仅适用于已移除的 TRTC/TUICallKit 实现；当前视频通话经 `web-view` 承载 `apps/video-call-web` 声网 H5，小程序端不再加载腾讯 IM/TUICallKit，下列域名对当前版本不再需要。）TUICallKit/腾讯 IM 还需独立配置官方 request/socket 白名单：request 加 `https://official.opensso.tencent-cloud.com;https://yun.tim.qq.com;https://cloud.tencent.com;https://webim.tim.qq.com;https://query.tencent-cloud.com;https://web.sdk.qcloud.com;https://ap-nanjing.cls.tencentcs.com`，socket 加 `wss://wss.im.qcloud.com;wss://wss.tim.qq.com`。
仅配置业务 API 和 ASR 域名会导致视频通话页面停在“正在连接视频通话服务”后初始化失败。

## When a restart is justified

Restart only the DevTools process when all loopback endpoints fail, the project window is stale, or lsof shows a listener owned by an unrelated old DevTools instance. Before stopping it, verify the PID, parent, executable path, and project scope. Relaunch the same absolute project artifact and repeat the protocol operation.

Do not restart the complete application stack for this class of failure unless the independent health check is also failing. A successful API ready/capabilities check proves the backend is not the automation transport blocker.

## Evidence to report

Record the project artifact, port listeners, endpoint results, navigation route, runtime state, screenshot path, and whether the result was protocol-verified or only visually checked. Never include tokens, cookies, signatures, user identifiers, or .env contents.


## Cold-compile wedge after a fresh `cli auto` (verified 2026-11-04)

A freshly launched simulator compiles the package for ~30-60s (this app is ~5 MB).
While it compiles, `mp.evaluate` / `App.callWxMethod` calls queue and time out;
driving `wx.reLaunch`/`navigateTo` during the window can race the app's own
boot navigation and leave the mini-program on a blank `pages/splash/index`
with `entered=true` consumed — every later navigation silently no-ops.

Recovery that worked: `cli quit`, clean `file`+`compile` caches (never
`storage`/`auth` — that logs the test account out), `cli auto
--port 9420 --auto-port 9422`, then **gate all driving on a runtime-alive
probe** (loop `mp.evaluate(() => Date.now())` with a ~6s timeout until it
returns) before the first navigation. A blank splash with a *responding*
evaluate is a real stuck app; a blank splash with *timing-out* evaluate is
still compiling — keep waiting, do not spam reLaunch.

## minium remaps the automation port

`tests/minium` runs `cli auto --auto-port <test_port>` (9420) itself, which
breaks any existing `ws://localhost:9422` automator session. After minium
runs (or a connect flake — `App.callWxMethod` timeout during `get_system_info`
is a known cold-start flake; `run-once.sh` retries exactly for it), re-open
`cli auto --auto-port 9422` before JS-automator scripts connect.

## Account-scoped storage keys

This app's business storage is account-scoped:
`heirloom:account:<id>:<id>:heirloom:current-work-id`,
`...:heirloom:interview-catalog:v1`, etc. Bare `wx.getStorageSync(
"heirloom:current-work-id")` returns "" on a multi-account profile. QA
scripts must scan `wx.getStorageInfoSync().keys` by suffix and read the
scoped value. Catalog leaf ids live under `catalog.roots[*].children[*]
.questions[].id` — nodes with `title`/`entryType:"catalog"` are directories,
not questions; navigating `pages/answer/index?questionId=` with a directory
id lands on the "没有找到这个问题" empty state (correct page behavior).
