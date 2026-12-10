# Boost Code

[![CI](https://github.com/LIEH-SAD/Boost-Code/actions/workflows/run_tests.yml/badge.svg)](https://github.com/LIEH-SAD/Boost-Code/actions/workflows/run_tests.yml)
[![Upstream](https://img.shields.io/badge/upstream-zed-industries%2Fzed-3ea3ff)](https://github.com/zed-industries/zed)

**Boost Code** is a fork of [Zed](https://github.com/zed-industries/zed) — the high-performance, multiplayer code editor from the creators of [Atom](https://github.com/atom/atom) and [Tree-sitter](https://github.com/tree-sitter/tree-sitter).

This repository is the working ground for Boost Code. The upstream codebase is kept intact — full git history, upstream preserved as a remote — so upstream fixes keep flowing in while Boost-specific work proceeds alongside.

> **Status: pre-alpha.** The fork has just been created and nothing has diverged from upstream yet, functionally or otherwise. This README is a scaffold for the work ahead.

[English](#english) · [中文](#中文)

---

<a id="english"></a>

## English

### What this repository is

| | |
|---|---|
| Project | Boost Code |
| Upstream | [zed-industries/zed](https://github.com/zed-industries/zed) |
| This fork | [LIEH-SAD/Boost-Code](https://github.com/LIEH-SAD/Boost-Code) |
| Upstream README | [UPSTREAM_README.md](./UPSTREAM_README.md) |
| License | GPL-3.0-or-later, with Apache-2.0 components where marked |
| Base branch | <code>main</code>, tracking upstream <code>main</code> |

### Roadmap — to be defined

This section is a placeholder on purpose. The directions below are the ones Boost Code is expected to explore; each of them is still open to change.

- [ ] **TBD —** first Boost-specific capability
- [ ] **TBD —** AI-native editing and agent integration
- [ ] **TBD —** developer experience and release pipeline
- [ ] **TBD —** branding, icons and documentation refresh

### Staying in sync with upstream

The upstream remote is preserved so upstream work can be merged in regularly:

~~~bash
git remote add upstream https://github.com/zed-industries/zed.git
git fetch upstream
git merge upstream/main
~~~

### Building from source

Build instructions are unchanged from upstream and are maintained there:

- [Building Zed for macOS](./docs/src/development/macos.md)
- [Building Zed for Linux](./docs/src/development/linux.md)
- [Building Zed for Windows](./docs/src/development/windows.md)

### Contributing

Boost-specific work is welcome — open an issue or a pull request here. Upstream Zed contributions should still follow the upstream [CONTRIBUTING.md](./CONTRIBUTING.md); it applies to the whole codebase, including Boost work, and is kept here unchanged.

### Licensing and attribution

Zed's source code is licensed primarily under **GPL-3.0-or-later**, with Apache-2.0 components where marked (<code>LICENSE-GPL</code>, <code>LICENSE-APACHE</code>).

This fork is developed by **LIEH-SAD**. Zed is developed by **Zed Industries, Inc.**, a for-profit company. Upstream sponsorship goes directly to Zed Industries as general company revenue, with no perks or entitlements attached.

Third-party license compliance is enforced upstream by [cargo-about](https://github.com/EmbarkStudios/cargo-about), with the allow-list in <code>script/licenses/zed-licenses.toml</code>. Keep that file accurate when adding dependencies, or CI fails with <code>no license specified</code> and <code>failed to satisfy license requirements</code>.

---

<a id="中文"></a>

## 中文

### 这个仓库是什么

| | |
|---|---|
| 项目 | Boost Code |
| 上游 | [zed-industries/zed](https://github.com/zed-industries/zed) |
| 本仓库 | [LIEH-SAD/Boost-Code](https://github.com/LIEH-SAD/Boost-Code) |
| 上游 README | [UPSTREAM_README.md](./UPSTREAM_README.md) |
| 许可证 | GPL-3.0-or-later，标注处采用 Apache-2.0 |
| 基础分支 | <code>main</code>，对应上游 <code>main</code> |

### 路线图 —— 待定

本节暂时是占位。以下是 Boost Code 预计探索的方向，每一条都还可以调整。

- [ ] **待定 ——** 第一个 Boost 专属能力
- [ ] **待定 ——** AI 原生编辑与 Agent 集成
- [ ] **待定 ——** 开发体验与发布流水线
- [ ] **待定 ——** 品牌、图标与文档体系刷新

### 与上游保持同步

上游 remote 已保留，可定期合并上游更新：

~~~bash
git remote add upstream https://github.com/zed-industries/zed.git
git fetch upstream
git merge upstream/main
~~~

### 从源码构建

构建方式与上游一致，文档也维护在上游：

- [在 macOS 上构建 Zed](./docs/src/development/macos.md)
- [在 Linux 上构建 Zed](./docs/src/development/linux.md)
- [在 Windows 上构建 Zed](./docs/src/development/windows.md)

### 贡献

欢迎在本仓库提 issue 或 PR 参与 Boost 相关工作。上游 Zed 的贡献仍请遵循上游 [CONTRIBUTING.md](./CONTRIBUTING.md)；该文档对整个代码库（含 Boost 工作）同样适用，本仓库保留其原样。

### 许可与致谢

Zed 源码主要以 **GPL-3.0-or-later** 授权，标注处为 Apache-2.0（<code>LICENSE-GPL</code>、<code>LICENSE-APACHE</code>）。

本 fork 由 **LIEH-SAD** 开发。Zed 由营利公司 **Zed Industries, Inc.** 开发；上游赞助款直接进入 Zed Industries 作为公司一般收入，不附带任何权益或回报。

第三方许可证合规由上游的 [cargo-about](https://github.com/EmbarkStudios/cargo-about) 自动校验，允许清单在 <code>script/licenses/zed-licenses.toml</code>。新增依赖时请同步维护该文件，否则 CI 会报 <code>no license specified</code> 与 <code>failed to satisfy license requirements</code>。
