# Dubias for SillyTavern

标准的 SillyTavern 第三方扩展。仓库根目录就是扩展根目录，`manifest.json` 位于最外层，发布到 GitHub 后可直接通过酒馆的“安装扩展”导入，无需运行安装脚本或手动复制文件。

## 安装

1. 把本目录发布为 GitHub 仓库，确认仓库根目录直接包含 `manifest.json`、`index.js`、`style.css`、`data/`、`LICENSE` 和 `NOTICE.md`。
2. 打开 SillyTavern，点击“扩展”图标，进入“安装扩展”。
3. 填入仓库地址，例如 `https://github.com/OWNER/REPO`；需要时可在可选字段指定分支或标签。
4. 安装完成后刷新酒馆，在扩展列表中启用“Dubias 模型路由检测”。
5. 直接安装方法，在安装扩展程序里直接填入https://github.com/qihanggao93-commits/Dubias-SillyTavern即可

扩展面板使用酒馆原生的 `inline-drawer`：点击标题栏即可展开或收起，按钮和结果区会适应窄屏宽度。

## 功能

- 通过酒馆当前 API 连接发送三道数字指纹题。
- 使用随包参考数据在本机完成比对，题目回答不会加入当前聊天，也不会被插件保存。
- 安装不需要额外的 API 地址或密钥；运行检测时需要酒馆当前模型 API 可用。

## 结果限制

排名只与本地参考库中的候选模型比较。酒馆提供设置型号标签时，扩展会显示它，并在标签与参考库条目完全一致时提示排名首位是否匹配。库外模型也可能被排在第一，因此检测结果不能单独证明模型身份或服务商路由行为。

## 来源、许可与声明

本项目基于 [Ikaleio/dubias](https://github.com/Ikaleio/dubias)（MIT License，`Copyright (c) 2026 xqy2006`）及其 SillyTavern 扩展二改版本整理。原始算法、题目生成、参考库、检测器数据与评分逻辑来自上游；本仓库的修改集中在酒馆原生面板、交互布局和 GitHub 安装格式。

- [LICENSE](./LICENSE)：保留上游 MIT 许可证原文与版权声明。
- [NOTICE.md](./NOTICE.md)：上游归属、原扩展署名、本仓库修改范围及上游结果免责声明。

本仓库是社区修改版，不是上游项目的官方发布；署名不表示上游作者或原扩展作者对本修改版作出额外背书。

## 更新

把仓库发布到 GitHub 后，酒馆扩展列表会显示版本信息，并可在扩展管理中检查更新或切换分支。发布新版本前同步修改 `manifest.json` 中的 `version`。

## English

A standard SillyTavern third-party extension. The repository root is the extension root; `manifest.json` sits at the top level so the project can be installed directly from a GitHub repository URL after publishing.

1. Publish this directory as a GitHub repository.
2. In SillyTavern, open Extensions → Install Extension.
3. Enter the repository URL (for example, `https://github.com/OWNER/REPO`), optionally with a branch or tag.
4. Refresh and enable **Dubias 模型路由检测**.

The panel uses SillyTavern's native `inline-drawer`: click the header to expand or collapse it. It sends three fingerprint challenges through the active model API and scores replies locally with the bundled reference data. Replies are not added to the chat or persisted. Installation needs no extra API URL or key; the active model API must be reachable to run a check.

Rankings are limited to models in the reference library. An unlisted model can still rank first, so results cannot prove model identity or provider routing by themselves.

## Attribution and license

This repository is a community modification based on [Ikaleio/dubias](https://github.com/Ikaleio/dubias) (MIT License, `Copyright (c) 2026 xqy2006`) and its second-modification SillyTavern extension. The original algorithm, question generation, reference library, detector data, and scoring logic come from upstream; this repository's changes focus on the native SillyTavern panel, interaction layout, and GitHub-installable packaging.

- [LICENSE](./LICENSE): the upstream MIT License text and copyright notice.
- [NOTICE.md](./NOTICE.md): upstream attribution, the original extension credit, the scope of changes, and the upstream result disclaimer.

This is a community modification, not an official upstream release. Attribution does not imply endorsement by the upstream authors or the original extension author. Update `version` in `manifest.json` before publishing a new release.
