# Workspace Cache

面向本地开发工作区的内容寻址存储。用 `open-cas` 保存、校验和恢复目录快照，用 `cargo-cas` 在同一 Git 仓库的多个 worktree 之间复用 Rust 构建产物。两者可独立安装，无需挂载文件系统或运行存储服务。

| 需求 | 入口 |
| --- | --- |
| 加快新 worktree 的首次构建 | [Cargo 接入与退出](docs/curvine/lifecycle.md#用普通-cargo-命令接入) |
| 多棵树同时在线，减少重复文件 | [只读共享与增量会话](docs/curvine/lifecycle.md#多棵活动树和已删除的工作区) |
| 保存静止目录，恢复前校验内容 | [open-cas 快照示例](docs/open-cas.md) |
| 导出已归档的 T3 Code 会话或备份数据库 | [可选 Python 适配器](docs/integration.md) |
| 评估首次编译、首次分叉和磁盘开销 | [多工作区基准与原始记录](docs/curvine/p0/README.md) |

## 安装

已在 Linux、Rust 和 Cargo 1.98 上验证。需要支持 `openat2` 的内核和支持 `RENAME_NOREPLACE` 的文件系统。在本仓库根目录选择要安装的程序。

```bash
cargo install --locked --path crates/cargo-cas
cargo install --locked --path crates/open-cas
```

`cargo-cas` 自带快照库，单独安装即可使用 `cargo cas`。显式归档和日常增量构建使用不同命令，详见 [Cargo 使用说明](docs/cargo.md)。

## 在可信 Rust 仓库试用

从已有 Cargo.lock 的 Git 工作区根目录运行。新树可以恢复首次构建发布的第三方依赖，已有树保留各自的可写构建目录。第一次建议先用显式命令，默认不删除原项目的 target。

```bash
cargo cas enable --share-deps --background-deps
cargo cas auto build --locked
cargo cas wait-deps
cargo cas status --json
```

在同仓库其他 worktree 运行相同的 `cargo cas auto build --locked`。要继续使用普通 `cargo build`，按[代理说明](docs/curvine/lifecycle.md#用普通-cargo-命令接入)为当前 shell 启用 PATH 代理。透明模式仅接管符合条件的 Cargo 1.98.x 命令。每次 `enable` 都会替换仓库的整套策略。

- **迁移现有工作区**。沿用 `OPEN_CAS_STORE`、`$XDG_DATA_HOME/open-storage/cargo` 及其同级的 `.cargo.managed` 目录。没有设置 XDG 时使用 `~/.local/share`。原命令、快照格式与缓存目录保持不变。若原 PATH 代理指向旧仓库的构建产物，请用新安装的程序在新的空目录中运行 `cargo cas setup --bin-dir` 并更新 PATH。
- **共享边界**。只在信任源码、构建脚本和编译工具的环境使用。只读硬链接依赖 wrapper 在重编前解除链接，不能保护绕过 wrapper 的任意写入。可写增量状态需要独立保存，第一次分叉仍可能较慢。
- **数据边界**。实验格式适合可重建的缓存。手动快照要求源目录静止。库未加密，请勿公开含有凭据、源码或会话正文的库。清理前先查看 `cargo cas sweep --dry-run`。

## 开发与验证

```bash
cargo fmt --all --check
cargo clippy --locked --workspace --all-targets -- -D warnings
cargo test --locked --workspace
cargo build --locked --release --workspace
python3 scripts/test_integrate.py -v
```

[存储库与 CLI](crates/open-cas)负责内容去重、分块、压缩与恢复。[Cargo 子命令](crates/cargo-cas)负责策略、构建目录、rustc wrapper 和跨树复用。[基准脚本](benchmarks)需要单独准备相应的测试环境，日常编译不依赖 Python。

项目从 [Open Storage](https://github.com/gongxun0928/open-storage) 的 `crates/cas` 独立出来。历史报告保留原测试条件，复跑命令已调整至本仓库的目录结构。

[Apache-2.0](LICENSE)
