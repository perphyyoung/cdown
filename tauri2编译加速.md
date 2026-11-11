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
