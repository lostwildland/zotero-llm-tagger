# AI Tagger for Zotero / Zotero AI Tagger 插件

![AI Tagger logo](addon/content/icons/logo.svg)

[中文说明](#中文说明) | [English](#english)

## 中文说明

### 项目简介

AI Tagger 是一个适用于 **Zotero 7–10** 的原生插件：基于文献元数据调用 LLM 自动建议并应用标签，并配套提供自定义 Tags 列表列、多套提示词方案、批量删除标签与可视化自定义标签列表管理。

### 核心功能

- **多 Provider 支持**：支持 `OpenAI`、`Azure OpenAI` 与任意 `OpenAI-compatible` 接口，并在设置页内置「测试连接」按钮。
- **提示词方案管理（Prompt Profiles）**：内置只读默认方案，支持新建、重命名、复制与删除多套提示词方案；右键菜单可直接按方案触发批量打标。
- **灵活的标签策略**：
  - 仅使用文库已有标签（`existing_only`）
  - 允许新增标签（`allow_new`，新标签默认需人工确认）
  - 仅使用自定义标签列表（`custom_list`，支持暗色主题适配的列表编辑器、多选删除、拖拽排序，以及英文逗号/中文逗号/分号/换行批量粘贴）
- **可控的应用方式**：支持「先预览后写入（默认）」与「直接写入」。
- **队列与限速控制**：可配置最大并发数、最小请求间隔与失败重试次数，实时显示进度窗口。
- **可选 Tags 列**：在主文献列表注册自定义 `Tags` 列，以胶囊样式展示条目标签，可在设置页自定义背景色与文字色。
- **批量删除标签**：在右键菜单查看所选条目的标签聚合统计并一键批量移除指定标签（含二次确认）。
- **双语界面**：内置简体中文（`zh-CN`）与英文（`en-US`）Fluent 本地化。

### 安装方式（普通用户）

1. 前往本仓库的 [GitHub Releases](https://github.com/lostwildland/zotero-llm-tagger/releases) 页面下载最新版本的 `.xpi` 安装包（例如 `ai-tagger.xpi`）。
2. 打开 Zotero（支持 Zotero 7 / 8 / 9 / 10）。
3. 进入菜单 `Tools -> Plugins`（工具 -> 插件）。
4. 点击右上角齿轮图标 -> `Install Plugin From File...`（从文件安装插件）。
5. 选择下载的 `.xpi` 文件完成安装。

### 使用说明

1. 打开 `Edit -> Preferences -> AI Tagger`（编辑 -> 设置 -> AI Tagger），配置 Provider、API 地址、模型与 API Key。
2. 点击「测试连接」，确认配置可用。
3. 按需设置标签策略、应用方式、并发限速、Tags 列配色与提示词方案。
4. 在文献列表中选中一篇或多篇普通条目（或其子附件）。
5. 右键选择：
   - `AI 智能标签建议（批量）` -> 选择提示词方案，按进度窗口与确认提示写入标签；
   - `删除标签` -> 选择要批量移除的标签并确认。
6. 如需在文献列表直接查看标签，可右键表头勾选 `AI Tagger -> Tags` 列。

### 隐私与数据说明

- 执行打标时，插件会将所选条目的元数据（标题、摘要、期刊/出版物名称、当前标签）以及当前可用标签列表发送到你在设置中配置的 LLM 服务端点；**当前版本不会自动上传 PDF 附件正文**。
- API Key 与所有插件设置仅保存在本地 Zotero 偏好设置中，不会发送到任何第三方统计服务。

### 从源码构建与开发

```bash
npm install
npm run build:xpi   # 构建并复制可安装 XPI 至 build/ai-tagger.xpi
```

常用开发命令：

```bash
npm start           # 开发模式（热重载，需在 .env 配置独立测试 profile）
npm run build       # 生产构建 + TypeScript 类型检查
npm test            # 运行核心逻辑单元测试
npm run test:zotero # Zotero 集成测试（需本地 Zotero 与 .env）
npm run lint:check  # Prettier + ESLint 检查
```

### 已知限制

- 当前版本基于文献元数据生成标签，尚未内置附件全文抽取。
- 当前仅实现 Chat Completions API 路线；Responses API 预留后续版本。

---

## English

### Overview

AI Tagger is a native **Zotero 7–10** plugin that uses LLMs to suggest and apply tags from item metadata, along with prompt profiles, an optional customizable `Tags` item-tree column, batch tag deletion, and an interactive custom tag list editor.

### Features

- **Multi-provider support**: Works with `OpenAI`, `Azure OpenAI`, and any `OpenAI-compatible` endpoint, with a built-in **Test Connection** action in Preferences.
- **Prompt profiles**: Includes a read-only built-in default profile plus full create, rename, duplicate, and delete management; pick a profile directly from the item context menu.
- **Tag policies**:
  - `existing_only`: restrict suggestions to tags already in the current library
  - `allow_new`: allow new tag suggestions (new tags require confirmation by default)
  - `custom_list`: restrict suggestions to a curated list managed via a dark-theme-ready editor with drag-to-reorder, multi-select delete, and bulk paste (commas, semicolons, or line breaks)
- **Apply modes**: `preview_then_apply` (default) or `auto_apply`.
- **Queue controls**: Configurable concurrency, minimum request interval, and retries with a live progress window.
- **Optional `Tags` column**: Registers a custom item-tree column rendering item tags as pills, with configurable background and text colors in Preferences.
- **Batch tag deletion**: Inspect tag usage counts across selected items from the right-click menu and remove a tag in bulk with confirmation.
- **Bilingual UI**: Built-in `en-US` and `zh-CN` Fluent localizations.

### Install (End Users)

1. Download the latest `.xpi` package (e.g. `ai-tagger.xpi`) from [GitHub Releases](https://github.com/lostwildland/zotero-llm-tagger/releases).
2. Open Zotero (supports Zotero 7, 8, 9, and 10).
3. Go to `Tools -> Plugins`.
4. Click the gear icon -> `Install Plugin From File...`.
5. Select the downloaded `.xpi` file.

### Usage

1. Open `Edit -> Preferences -> AI Tagger` and configure your provider, endpoint, model, and API key.
2. Click **Test Connection** to verify your configuration.
3. Configure tag policy, apply mode, queue limits, `Tags` column colors, and prompt profiles as needed.
4. Select one or more regular items (or child attachments) in your library.
5. Right-click to run:
   - `AI Suggest Tags (Batch)` -> choose a prompt profile;
   - `Delete Tags` -> pick a tag to remove from selected items.
6. To display tags in the item list, right-click the column header and enable `AI Tagger -> Tags`.

### Privacy & Data Handling

- When suggesting tags, the plugin sends item metadata (title, abstract, publication title, current tags) and candidate tags to the LLM endpoint you configure. **Attachment full text is not uploaded in the current version.**
- API keys and preferences are stored locally in Zotero preferences; no telemetry is collected.

### Build From Source & Development

```bash
npm install
npm run build:xpi   # Builds and copies the XPI to build/ai-tagger.xpi
```

Development commands:

```bash
npm start           # Dev mode with hot reload (configure an isolated dev profile in .env)
npm run build       # Production build + TypeScript typecheck
npm test            # Unit tests for src/core
npm run test:zotero # Zotero integration tests (requires local Zotero and .env)
npm run lint:check  # Prettier + ESLint checks
```

### Known Limitations

- Tag suggestions currently use item metadata only; attachment text extraction is not yet implemented.
- Only the Chat Completions API is currently implemented; Responses API support is planned for a future release.
