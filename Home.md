# GitHub Release 手册 — EGD 发布规范

> 本文档规定 EGD 项目的 GitHub Release 发布逻辑，供维护者与 AI 智能体遵循。

---

## 1. 发布原则

- 仓库为纯门面（仅 README / README_en / agents），所有设计资产经 **Releases** 分发
- **README / README_en / agents 为仓库门面，仅存于仓库，不入 Release**
- **Release 只保留一个便携版 zip（唯一资产）**，内部包含：EGD 核心 + 自有组件 + 第三方组件
- 第三方组件（霞鹜文楷 / Lucide）随便携包分发，须附原许可证文件
- 一个版本对应一个 Release（tag 与版本号一致）

## 2. Release 资产结构

每个 Release 只上传一个文件：`Elegant_Geek_Design_v<版本>.zip`（便携版，一键解压即用）。

zip 内部结构：

```
Elegant_Geek_Design_v1.1/
├── EGD 核心
│   ├── Elegant_Geek_Design_v1.1.md        ← 核心文档（中文，全称 + 版本号）
│   ├── Elegant_Geek_Design_en_v1.1.md     ← 核心文档（英文）
│   └── EGD_v1.1.dart                      ← EGD 本体（设计系统核心 Tokens）
├── 组件（自有）
│   ├── eg_color_v1.0.dart                 ← color 组件本体
│   ├── eg_color_v1.0_demo.html            ← color demo（页面内中/英切换）
│   ├── eg_floating_nav_v1.1.dart          ← floating_nav 组件本体
│   └── eg_floating_nav_v1.1_demo.html     ← floating_nav demo（页面内中/英切换）
├── 第三方组件（附原许可证）
│   ├── assets/fonts/lxgw-wenkai/          ← 霞鹜文楷（Regular + Medium + OFL.txt）
│   └── assets/icons/lucide/               ← Lucide 图标（SVG + sprite + LICENSE）
└── demo（基地演示）
    └── EGD_v1.1_demo.html                 ← EGD 基地演示（页面内中/英切换）
```

**明确排除**：

- changelog 不入包（历史见各版本 `_changelog_zh.md` / `_changelog_en.md` 本地归档）
- README / README_en / agents 门面文件不入包（仅存于仓库）
- 除便携 zip 外不发布任何单独文件

## 3. 发布步骤

1. 版本迭代完成：核心 `.dart` + 双 changelog（`_changelog_zh.md` / `_changelog_en.md`）+ `demo/`（单 HTML，中英切换）
2. 旧版本删除，历史并入最新版 changelog
3. 打 tag：`git tag v<版本>` 并推送
4. 组装便携目录（EGD 核心 + 自有组件 + 第三方组件；不含 changelog、不含门面），打包：
   ```
   Compress-Archive -Path <完整目录> -DestinationPath Elegant_Geek_Design_v1.1.zip
   ```
5. 创建 Release（**只上传 zip 一个资产**）：
   ```
   gh release create v1.1 --title "EGD v1.1" --notes-file notes.txt Elegant_Geek_Design_v1.1.zip
   ```
6. Release 说明双语：上半中文、下半英文

## 4. Release 说明模板（双语）

```markdown
EGD v1.1「设计系统本体」

- 便携版：Elegant_Geek_Design_v1.1.zip（一键解压：EGD 核心 + 组件 + 第三方组件）
- 第三方组件（随包分发，附原许可证）：
  - 霞鹜文楷 LXGW WenKai（OFL 1.1）
    https://github.com/lxgw/LxgwWenKai
  - Lucide Icons（ISC）
    https://lucide.dev

---

EGD v1.1 "Design System Core"

- Portable bundle: Elegant_Geek_Design_v1.1.zip (unzip once: EGD core + modules + third-party assets)
- Third-party assets (bundled with original licenses):
  - LXGW WenKai (OFL 1.1)
    https://github.com/lxgw/LxgwWenKai
  - Lucide Icons (ISC)
    https://lucide.dev
```

## 5. 第三方约定

| 资源 | 许可证 | 处理方式 |
| --- | --- | --- |
| 霞鹜文楷 LXGW WenKai | OFL 1.1 | 随便携包分发（目录内附 OFL.txt，可商用可再分发） |
| Lucide Icons | ISC | 随便携包分发（目录内附 LICENSE，可商用可再分发） |

---

# GitHub Release Handbook — EGD Release Conventions

> This document defines the GitHub Release workflow for the EGD project, for maintainers and AI agents.

## 1. Principles

- The repo is a pure front-door (README / README_en / agents); all design assets ship via **Releases**
- **README / README_en / agents are repo front-door files — stay in the repo, never in Releases**
- **Each Release ships exactly one portable zip (the only asset)**, containing: EGD core + own modules + third-party assets
- Third-party assets (LXGW WenKai / Lucide) ship inside the zip with their original license files
- One version = one Release (tag matches the version)

## 2. Release Asset Structure

Each Release uploads a single file: `Elegant_Geek_Design_v<version>.zip` (portable bundle, unzip-and-go).

Zip layout:

```
Elegant_Geek_Design_v1.1/
├── EGD core
│   ├── Elegant_Geek_Design_v1.1.md        ← core doc (Chinese, full name + version)
│   ├── Elegant_Geek_Design_en_v1.1.md     ← core doc (English)
│   └── EGD_v1.1.dart                      ← EGD core (design-system tokens)
├── Modules (own)
│   ├── eg_color_v1.0.dart                 ← color module source
│   ├── eg_color_v1.0_demo.html            ← color demo (in-page ZH/EN switch)
│   ├── eg_floating_nav_v1.1.dart          ← floating_nav module source
│   └── eg_floating_nav_v1.1_demo.html     ← floating_nav demo (in-page ZH/EN switch)
├── Third-party assets (with original licenses)
│   ├── assets/fonts/lxgw-wenkai/          ← LXGW WenKai (Regular + Medium + OFL.txt)
│   └── assets/icons/lucide/               ← Lucide icons (SVG + sprite + LICENSE)
└── demo (base showcase)
    └── EGD_v1.1_demo.html                 ← EGD base demo (in-page ZH/EN switch)
```

**Excluded**:

- Changelogs never bundled (history lives locally in `_changelog_zh.md` / `_changelog_en.md`)
- README / README_en / agents front-door files never bundled (repo only)
- No standalone files besides the portable zip

## 3. Steps

1. Version done: core `.dart` + dual changelogs (`_changelog_zh.md` / `_changelog_en.md`) + `demo/` (single HTML, ZH/EN switch)
2. Delete old versions, merge history into the latest changelog
3. Tag: `git tag v<version>` and push
4. Assemble the portable directory (EGD core + own modules + third-party assets; no changelog, no front-door files), then zip:
   ```
   Compress-Archive -Path <full-dir> -DestinationPath Elegant_Geek_Design_v1.1.zip
   ```
5. Create the Release (**upload the zip only**):
   ```
   gh release create v1.1 --title "EGD v1.1" --notes-file notes.txt Elegant_Geek_Design_v1.1.zip
   ```
6. Release notes bilingual: Chinese first, English below

## 4. Notes Template (bilingual)

```markdown
EGD v1.1「设计系统本体」

- 便携版：Elegant_Geek_Design_v1.1.zip（一键解压：EGD 核心 + 组件 + 第三方组件）
- 第三方组件（随包分发，附原许可证）：
  - 霞鹜文楷 LXGW WenKai（OFL 1.1）
    https://github.com/lxgw/LxgwWenKai
  - Lucide Icons（ISC）
    https://lucide.dev

---

EGD v1.1 "Design System Core"

- Portable bundle: Elegant_Geek_Design_v1.1.zip (unzip once: EGD core + modules + third-party assets)
- Third-party assets (bundled with original licenses):
  - LXGW WenKai (OFL 1.1)
    https://github.com/lxgw/LxgwWenKai
  - Lucide Icons (ISC)
    https://lucide.dev
```

## 5. Third-Party Policy

| Asset | License | Handling |
| --- | --- | --- |
| LXGW WenKai | OFL 1.1 | bundled in the portable zip (with OFL.txt; commercial use & redistribution allowed) |
| Lucide Icons | ISC | bundled in the portable zip (with LICENSE; commercial use & redistribution allowed) |
