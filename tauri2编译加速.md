# Tauri 2 编译加速

## 结论

- 重复编译根因：`tauri.conf.json` 的 `build.removeUnusedCommands: true` 会让 Tauri CLI 在所有命令（`tauri dev` / `tauri build`）中注入环境变量 `REMOVE_UNUSED_COMMANDS`。`tauri` 与各插件的构建脚本对该变量声明了 `cargo:rerun-if-env-changed`，而 `pnpm check` 里的裸 `cargo build` 不注入。env 在 set/unset 之间切换，tauri + 7 个插件 + cdown 全量重编。
- 硬规则：**共享 target 的每个项目必须有唯一的 `[lib] name`**。cdown / dnote / paim 默认都用 Tauri 模板的 `app_lib`，共享 `CARGO_TARGET_DIR` 时会互相覆盖 `debug/deps/libapp_lib.rlib`，导致命令缺失、窗口尺寸互相污染（见「跨项目交叉污染」）。
- 硬规则：**禁止并发构建**。cdown / dnote / paim 共享 `CARGO_TARGET_DIR`，实测两个项目同时 `cargo build` 时，即使一方显示 `Blocking waiting for file lock on build directory`，双方仍各自出现 `error copying object file ... (os error 32)`，并可能损坏增量缓存。跨项目的 `pnpm check` / `pnpm dev` 必须串行。
- cdown 实测（同一台机器、共享 target）：
  - env 未设：连续 `cargo build` 0.89s / 5.52s，0 个 crate 编译。
  - 设 `REMOVE_UNUSED_COMMANDS`：tauri + 7 插件 + cdown 重编，38.90s；撤销 env 后反向重编 42.22s。
  - env 未设 + dev 的 cargo 参数（`--no-default-features --bins`）：5.85s，0 个 crate。
- 方案：`removeUnusedCommands` 只在 release 打开。debug 侧 env 始终未设，`check` / `dev` 复用同一份缓存；release 继续做命令裁剪。
- release 与 debug 的 target 目录独立（`D:\cargo-shared-target\{debug,release}`），互不影响；`--config` 会额外设置 `TAURI_CONFIG`，只作用于 release profile。
- 代价：debug 与 e2e 不再做命令裁剪，误删问题只在 release 暴露；debug 二进制略大。

## 官方 / 社区依据

- 官方 issue #11577：Tauri CLI 注入 `MACOSX_DEPLOYMENT_TARGET` 导致 cargo 缓存失效，"rebuild objc-sys and all of wry, tauri, and its plugins every time tauri dev sees any file change"。已关闭。
- 官方 issue #16318：首次无改动构建重编 app crate（`OUT_DIR` 文件时间戳），已修复关闭。
- 官方 issue #14745：Windows Defender 导致 Rust 后端重复编译，open。
- 官方 PR #13621：`write_if_changed` 减少无谓重编，已合并。
- 官方 PR #12890：引入 `removeUnusedCommands`，CLI 通过环境变量触发构建脚本裁剪命令。
- 社区：<https://yuexun.me/how-to-make-your-tauri-dev-faster/> （env 不一致 + profile 调优，编译 1 分钟降到 10–15 秒）。
- 本地源码：`tauri-utils` ACL build 对 `REMOVE_UNUSED_COMMANDS` 做 `rerun-if-env-changed`；`tauri` 的 build.rs 调用 `generate_allowed_commands`。

## TODO（按优先级）

- [x] P1 仅 release 启用 removeUnusedCommands
  - `src-tauri/tauri.conf.json` 删除 `build.removeUnusedCommands`
  - 新增 `src-tauri/tauri.release.conf.json`：`{"build":{"removeUnusedCommands":true}}`
  - `package.json` 的 `release` 改为 `tauri build --config src-tauri/tauri.release.conf.json`
  - 验收：`pnpm check` 通过；首次因 config 变化全量重编一次，之后连续 check 不再重编 tauri 栈

- [x] P2 验证 check/dev 复用
  - check 后连续 `cargo build`：6.43s / 6.04s，0 个 crate 编译
  - dev 的 cargo 参数（`--no-default-features --bins`）：6.04s，0 个 crate
  - 说明：未自动化启动 `pnpm dev`（会拉起 GUI 窗口），以上为等价验证

- [ ] P3 debug 编译 / 链接优化（需 A/B 后决定，暂缓）
  - `src-tauri/Cargo.toml` 增加 `[profile.dev.package."*"] debug = false`（可选 `opt-level = 1`）
  - 收益依据：社区实测编译 25s → 10–15s；本机 PDB 159 MB，debug 信息占链接输出大头
  - 代价：首次全量重编依赖；调试第三方 crate 无源码级信息
  - 2026-11-11 基线测量 21.36s，测量期间存在并发构建干扰，A/B 数据不可信，需在串行构建下重测

- [ ] P5 可选环境级手段（暂缓）
  - sccache（`RUSTC_WRAPPER`）：对依赖重编有效；env 翻转修掉后收益低
  - lld-link：本机未安装（`Get-Command lld-link` 为空），需装 LLVM 后 A/B
  - Windows Defender 排除 `D:\cargo-shared-target`：参考 #14745，本机未验证

- [x] P6 共享 target 的唯一 lib 名（交叉污染修复）
  - cdown：`[lib] name = "cdown_lib"`，`src/main.rs` 改 `cdown_lib::run()`
  - dnote：`[lib] name = "dnote_lib"`，`src/main.rs` 改 `dnote_lib::run()`
  - 回归：cdown 链接 `--extern cdown_lib=.../libcdown_lib.rlib`；`cdown.exe` 只含 `com.cdown.perphyyoung`，`dnote.exe` 只含 `com.dnote.perphyyoung`
  - 未改：无（paim 已同步为 `paim_lib`）；新增 tauri 项目若用默认 `app_lib`，必须改名

- [x] P7 e2e 独立 target（方案 A，cdown）
  - `e2e/target-dir.ts`：`CARGO_TARGET_DIR\e2e`，三项目共用；回退 `<项目>/target/e2e`
  - `global-setup.ts`：注入 target + `stdio: inherit` 显示编译进度
  - 验收：首次全编 119.8s / 4.60 GB；二次增量 9.16s；随后 `cargo build` 0 crate；单条 e2e 7/7 通过

## e2e 构建方案（避免重复编译）

- 当前 e2e：`global-setup.ts` 跑 `pnpm tauri build --debug --no-bundle`，产物是 debug profile + `tauri/custom-protocol` + 内嵌 `dist`，页面地址 `http://tauri.localhost`。
- `check` / `dev` 的 `cargo build`：debug profile + 无 custom-protocol + `--cfg dev` + `devUrl`（`http://localhost:1420`），不内嵌前端。
- 两者 feature 集不同，cargo 视为不同编译单元；共用 `D:\cargo-shared-target` 时会互相顶掉指纹，e2e 后下一次 check/dev 需要重编 tauri 栈。

### 方案 A：e2e 独立 target（已实施：cdown）

- e2e 的 `tauri build --debug --no-bundle` 注入独立 `CARGO_TARGET_DIR` = `D:\cargo-shared-target\e2e`（共享 target 的 `e2e` 子目录，不区分项目）；e2e `exePath` 读同一变量。
- 实现：`e2e/target-dir.ts` 统一计算路径与 exe；`global-setup.ts` 注入 `CARGO_TARGET_DIR`；`e2e-helpers.ts` 用 `appExePath()`。
- 实测（2026-11-12）：首次全编 119.8s，占用 4.60 GB / 3752 个文件；第二次 cdown 本体增量 9.16s；随后 `cargo build` 5.38s、0 个 crate 编译，dev 缓存未被顶掉。
- 编译进度：`global-setup` 的 `stdio` 改为 `inherit`，并设 `CARGO_TERM_PROGRESS_WHEN`，cargo 的 `Compiling ...` 实时可见，不再像卡住。
- 复用边界：Cargo 不跨 target 复用任何产物；即使是不受 `custom-protocol` 特性影响的依赖，也会在新 target 里再编译一份并再占一份磁盘。真正只能靠 sccache 之类的编译缓存做局部命中。
- 为什么不能在同一 target 里"部分共用"：feature 变体会生成不同的 hashed 单元，但本项目 lib 是 staticlib/cdylib/rlib 多 crate-type，`libcdown_lib.rlib` 与 `cdown.exe` 都是无哈希路径，两套变体会互相覆盖；再叠加 build script 的 env 指纹，最终表现为来回重编。
- 代价：多一份依赖产物（本次实测 4.60 GB）；三个项目共用该 e2e target（lib 名已唯一）；e2e 之间仍禁止并发。
- 保真度：不变，继续验证内嵌前端与生产 CSP。
- 运行前提：先退出正在运行的 cdown。单实例插件在新进程启动时会直接让它 `exit code 0`（实测日志 `[app] 进程退出 {"code":0}`），e2e 会误报"应用进程提前退出"。

### 方案 A+：保留 dist mtime，消除每轮「前端重写 → 应用 crate 重编」（dnote / cdown / paim 已实施）

- 问题：`tauri build` 每次都跑 `beforeBuildCommand`（`pnpm typecheck && pnpm build`）；Vite 即使产物内容不变也会清空并重写 `dist`（官方 `build.emptyOutDir` 默认 `true`），所有产物 mtime 都变。`tauri/custom-protocol` 把 `dist` 编进二进制，Cargo 因此每轮都重编应用 crate。dnote 实测每轮稳定重编 13~15s。
- 做法：用 `scripts/build-stable-mtime.mjs` 包住 `vite build`：
  1. 构建前记录 `dist` 每个文件的 SHA-256 与 atime / mtime（目录也记录）；
  2. 执行 `pnpm exec vite build`；
  3. 构建后逐文件比对：内容相同的还原 atime / mtime；内容变化或新增的保留新时间；
  4. 目录 mtime 最后还原（写文件会刷新父目录）。
- 接入步骤（三项目统一）：
  1. 复制 `scripts/build-stable-mtime.mjs`；
  2. `package.json` 的 `"build"` 改为 `"node scripts/build-stable-mtime.mjs"`；
  3. 脚本内部必须用 `pnpm exec vite build`，不能再调 `pnpm build`，否则递归；
  4. `beforeBuildCommand` 保持 `pnpm typecheck && pnpm build`，不需要 e2e 专用 tauri 配置；
  5. `check` / `release` / `e2e` 自动共用这一条；`dev` 走 Vite dev server、不写 `dist`，不受影响。
- 验证（dnote）：
  - 连续两次 `pnpm build`：第二次 4 个产物 mtime 全部保留；
  - 临时改 `index.html` 标题：只有 `index.html` 哈希与 mtime 变，CSS / JS 的 mtime 保留；还原标题后同样只动 `index.html`；
  - e2e 连续两轮：第一轮 31.4s（Cargo 重编 15.2s），第二轮 16.1s（Cargo 0.92s）；`pnpm check` 之后直接跑 e2e 也是 0.93s，不再重编。
- 注意：
  - 只改时间戳，不改内容；内容真变时仍会正常重编；
  - 脚本对 `dist` 做全量哈希，产物很大时会有少量 I/O；
  - 依赖 `dist` mtime 的外部 watcher 在内容不变时不会触发（内容相同，忽略安全）；
  - 共享 target 仍禁止并发构建。
- 脚本位置：`../dnote/scripts/build-stable-mtime.mjs`（相对本文件；同步到 cdown / paim 时整段复制）。

### 方案 B：复用 check/dev 二进制 + Vite server

- e2e 用 `vite preview` 在 1420 提供 `dist`，spawn `cargo build` 产出的 exe；CDP 连接方式不变。
- 优点：0 额外 Rust 编译，完全复用 `check` / `dev` 的缓存；这是三者中唯一做到"全量复用"的方案。
- 端口：dev 二进制的 `devUrl` 在编译期从 `tauri.conf.json` 写入（`http://localhost:1420`），不是运行时可改。换新端口需要带配置覆盖重新构建（`TAURI_CONFIG` 等），会触发构建脚本/指纹变化，抵消复用收益；建议直接用 1420 并检测占用，或在 1420 挂一个到新端口的转发。
- 不覆盖的验证（`custom-protocol` 内嵌前端差异）：
  - custom protocol（`http://tauri.localhost`）下的资源路径、`convertFileSrc` / asset 协议、字体与图片加载；paim 的 asset 协议风险最高，cdown 基本不用。
  - 生产 `csp` 与 dev `devCsp` 的差异：dev 允许 inline script、ws、localhost，CSP 违规只会在生产形态暴露。
  - 无 dev server 的启动形态：内嵌 `dist` 的完整性、哈希文件名、相对路径、离线启动。
  - origin 差异：`http://tauri.localhost` 与 `http://localhost:1420` 的 localStorage / IndexedDB 分域、路由 base、`location` 判断；cdown 的界面偏好存在 localStorage，B 只验证 dev origin。
  - `--cfg dev` / 开发模式分支：devtools、dev 错误页、按 `is_dev` 分支的逻辑。
- B 仍覆盖：Rust 命令与 IPC、数据落盘、窗口行为、UI 交互、生产 `dist` 的压缩与 Tailwind 裁剪。
- 建议：cdown 可以 B 为主，保留 2~3 条内嵌二进制 smoke 覆盖协议/CSP/启动；paim 因 asset 协议不建议全量迁移。

### 方案 C：维持现状

- e2e 与 check/dev 共用同一 target，每次 e2e 后下一次 check/dev 重编 tauri 栈（此前实测同类指纹翻转约 40s 级）。
- 仅适合 e2e 很少运行的情况。

### 方案 D：纯前端 Playwright + mock IPC

- 只跑 Vite dev server，前端用 mock `invoke`，零 Rust 编译。
- 优点：最快；覆盖 UI 渲染与交互。
- 缺点：不覆盖 Rust 后端、窗口、真实 IPC 与打包形态。

## Playwright 接入 Tauri 2 的方式（官方 / 社区）

1. WebView2 CDP（当前做法）：Playwright 官方 WebView2 文档给出的方式，设置 `WEBVIEW2_ADDITIONAL_BROWSER_ARGUMENTS=--remote-debugging-port=<port>` 后 `chromium.connectOverCDP()`。仅 Windows 的 WebView2（Chromium）可用；Linux WebKitGTK / macOS WKWebView 不支持 CDP。
   - 底层二进制可以是内嵌前端的 `tauri build --debug`（现状），也可以是 `cargo build` 的 dev 二进制 + Vite server（方案 B）。
2. Browser mode + mock IPC：Playwright 直接跑 Vite 页面，注入 mock 拦截 `invoke`（Tauri 官方 `@tauri-apps/api/mocks` 的 `mockIPC`；WebdriverIO `@wdio/tauri-service` 的 browser mode、`tauri-plugin-playwright` 的 browser 模式）。
   - 零 Rust 编译；只覆盖前端渲染与交互，不覆盖 Rust 后端、窗口、真实 IPC。
3. 官方 WebDriver 路线（不是 Playwright）：Tauri 官方推荐 WebdriverIO + `@wdio/tauri-service`（内置 WebDriver server，Windows / Linux / macOS），或 Selenium + `tauri-driver`（Windows / Linux）。Playwright 不支持 W3C WebDriver，无法直接复用。
4. 社区 `tauri-plugin-playwright` / `@srsholmes/tauri-playwright`：提供 browser / tauri（socket 桥接真实 webview，全平台）/ cdp（Windows）三种模式。需要在应用里加 Rust 插件，增加一次编译，但能让 Playwright API 覆盖非 Windows 的 webview。
5. 推荐组合：大量 UI spec 走 browser mode（零 Rust 编译）；少量真实链路 smoke 走 CDP，并按方案 A 使用 e2e 独立 target；有跨平台需求再评估 `tauri-plugin-playwright` 或官方 WebdriverIO。

编译友好度（从高到低）：browser mode（0 Rust）> dev 二进制 + Vite（复用 check/dev）> 独立 target 的嵌入二进制（一次性成本）> 现状（每次 e2e 与 check/dev 互相翻转指纹）。WebDriver / Rust 插件方案不优于现状，因为仍需构建应用二进制并额外编译插件。

## 验证命令

```powershell
pnpm check
cargo build --manifest-path src-tauri/Cargo.toml
cargo build --manifest-path src-tauri/Cargo.toml --no-default-features --bins
```

## 跨项目交叉污染：共享 target 的同名 lib

- 现象：切换项目跑 dev 后，cdown 报 `Command list_items not found`；改 cdown 窗口尺寸，dnote 尺寸也跟着变。
- 根因：cdown / dnote / paim 的 `[lib] name` 都是 Tauri 模板默认的 `app_lib`，且共享 `CARGO_TARGET_DIR`。带 staticlib / cdylib / rlib 多 crate-type 的 lib 输出不带哈希，整个 target 只有一个 `debug/deps/libapp_lib.rlib`；两个项目的 bin 都用 `--extern app_lib=...libapp_lib.rlib`。谁最后构建 lib 谁覆盖该文件；另一个项目只重链 bin 时，会把对方的整个 lib（含 tauri context、identifier、命令表、窗口配置）链进来。
- 本地证据：构建 dnote 后只改 cdown 的 `main.rs` 再 build，rustc 命令仍是 `--extern app_lib=...libapp_lib.rlib`；检测产物字符串，`cdown.exe` 只含 `com.dnote.perphyyoung`，确认 cdown.exe 被链成了 dnote 后端。
- 官方 / 社区：Rust 论坛明确说明共享 `CARGO_TARGET_DIR` 时 "projects using the same names for binaries will overwrite each other's built files"；cargo-unique-target-names 文档说明同名输出 last writer wins；Tauri 模板固定 `name = "app_lib"`，所以这是多 Tauri 项目共享 target 的结构性问题。
- 修复：每个项目唯一 lib 名（cdown_lib / dnote_lib），见 P6。
- 遗留：paim 已同步为 `paim_lib`；新建 Tauri 项目必须改 lib 名。已被污染的 window-state 需要重新调整一次窗口尺寸。

## 已知故障：rustc 增量缓存损坏（ICE）

- 现象：一次构建打印
  `warning: error copying object file ...full.rmeta ... 另一个程序正在使用此文件 (os error 32)`，
  构建仍然成功；下一次无改动构建时 rustc ICE：
  `panicked at rustc_metadata/src/rmeta/encoder.rs ... no entry found for key`。
- 根因：rustc 把 rmeta 复制进增量目录失败后仍 finalize 了增量会话，缓存损坏；下一次构建读取损坏缓存触发 ICE。官方 issue 仍 open：<https://github.com/rust-lang/rust/issues/157674（1.96.0> 复现，本机 1.98.1 同样复现；维护者建议失败后不要 finalize 增量会话）。
- 触发条件：并发构建。2026-11-11 实测 cdown 与 dnote 同时 `cargo build`，其中一方已显示 `Blocking waiting for file lock on build directory`，双方仍各自打印该警告。共享 target 下并发会让 rustc 复制 rmeta 到增量目录时发生共享冲突。
- 与 `removeUnusedCommands` 改动无关：该 ICE 发生在编译元数据编码阶段，配置改动只影响环境变量与命令裁剪。
- 处理：`cargo clean -p cdown --manifest-path src-tauri/Cargo.toml` 后重新 `pnpm check` 通过（本机清理 8.8 GiB，重建 29.35s）；随后 dnote → cdown 串行构建均通过。
- 预防：
  - **禁止并发构建**：cdown / dnote / paim 的 `pnpm check`、`pnpm dev`、`cargo build/test` 一律串行，前一个命令完全退出后再启动下一个。
  - 再次出现同一条 `error copying object file` 警告时，立即 prune 增量缓存（`cargo clean -p <包名>`），不要等下一次构建报 ICE。

## 实施记录

- 2026-11-11：P1 完成。`removeUnusedCommands` 移入 `src-tauri/tauri.release.conf.json`，`release` 脚本改为 `tauri build --config src-tauri/tauri.release.conf.json`；`pnpm check` 通过（首次 cdown 本体重编 11.04s，tauri 栈未重编）；随后两次构建 0 crate 编译；`pnpm test:ui` 41 项通过。
- 2026-11-11：并发构建实测。cdown 与 dnote 同时 `cargo build`，双方均打印 `error copying object file ... (os error 32)`（其中一方已显示 `Blocking waiting for file lock on build directory`），确认并发会触发该故障；随后分别清理两个项目的包级缓存。
- 2026-11-11：dnote 同步改为 release-only。`tauri.conf.json` 移除 `removeUnusedCommands`，新增 `tauri.release.conf.json`，`release` 脚本加 `--config`；`cargo clean -p dnote` 后 `pnpm check` 通过（100 个前端测试 + 23 个 Rust 测试）。
- 2026-11-11：dnote 改动后回归 cdown：`cargo clean -p cdown` 后 `pnpm check` 通过（重建 23.00s），两项目串行构建互不影响。
- 2026-11-11：定位并修复跨项目交叉污染。cdown / dnote 的 `[lib] name` 从 `app_lib` 改为 `cdown_lib` / `dnote_lib`，`main.rs` 同步；两项目 `pnpm check` 均通过（dnote 100 前端 + 23 Rust 测试）。回归：`cdown.exe` 只含 cdown identifier，`dnote.exe` 只含 dnote identifier；bin 链接路径分别为 `libcdown_lib.rlib` / `libdnote_lib.rlib`。
- 2026-11-11：同步到 paim：`[lib] name` 改为 `paim_lib`，`main.rs` 同步；`removeUnusedCommands` 移入 `tauri.release.conf.json`，release 脚本加 `--config`；`pnpm check` 通过（151 前端 + 170 Rust 测试）。
- 2026-11-12：cdown e2e 独立 target 落地。`D:\cargo-shared-target\e2e` 首次全编 119.8s、4.60 GB；第二次 9.16s；`cargo build` 5.38s / 0 crate；`pnpm e2e e2e/01-background-color-and-opacity.spec.ts` 7/7 通过。构建输出改为实时继承，`Compiling ...` 进度可见。
- 2026-11-14：mtime 稳定脚本同步到 cdown / paim。三项目 `pnpm build` 统一走 `scripts/build-stable-mtime.mjs`；`check` / `release` / `e2e` 共用，`dev` 不写 `dist`、不受影响。
