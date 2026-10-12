# GitHub Release 手册 — EGD 发布规范

> 本文档规定 EGD 项目的 GitHub Release 发布逻辑，供维护者与 AI 智能体遵循。

---

## 1. 发布原则

- 仓库为纯门面（仅 README / README_en / agents），所有设计资产经 **Releases** 分发
- **README / README_en / agents 为仓库门面，仅存于仓库，不入 Release**
- Release 只发布自创内容；第三方资源（霞鹜文楷 / Lucide）只留官方链接，不搬运
- 一个版本对应一个 Release（tag 与版本号一致）

## 2. Release 资产结构

每个 Release 包含：

| 类别 | 文件 | 说明 |
| --- | --- | --- |
| 核心文档 | `Elegant_Geek_Design_v1.1.md` / `Elegant_Geek_Design_en_v1.1.md` | 统筹文档（全称 + 版本号） |
| 核心文件（组件） | `eg_<组件>_v<版本>.dart` | 组件本体，配对应 demo 预览 |
| demo 预览 | `EGD_v1.1_demo.html` / `eg_<组件>_v<版本>_demo.html` | 基地/组件演示（单文件，页面内中/英切换） |
| 完整便携包 | `Elegant_Geek_Design_v1.1.zip` | 一键解压，含文档 + 核心文件（组件）+ 全部 demo 预览 |

**明确排除**：

- changelog 不上传（历史见各版本 `_changelog_zh.md` / `_changelog_en.md` 本地归档）
- EGD 本体不单独发布 `.dart`（核心文件仅由文档描述）
- README / README_en / agents 门面文件不入 Release（仅存于仓库）
- 第三方资源不入包（只留官方链接）

## 3. 发布步骤

1. 版本迭代完成：核心 `.dart` + 双 changelog（`_changelog_zh.md` / `_changelog_en.md`）+ `demo/`（单 HTML，中英切换）
2. 旧版本删除，历史并入最新版 changelog
3. 打 tag：`git tag v<版本>` 并推送
4. 打包便携包（不含 changelog、不含 EGD 本体、不含第三方，含组件核心文件）：
   ```
   Compress-Archive -Path <完整目录> -DestinationPath Elegant_Geek_Design_v1.1.zip
   ```
5. 创建 Release：
   ```
   gh release create v1.1 --title "EGD v1.1" --notes-file notes.txt <资产文件...>
   ```
6. Release 说明双语：上半中文、下半英文

## 4. Release 说明模板（双语）

```markdown
EGD v1.1「设计系统本体」

- 完整便携包：Elegant_Geek_Design_v1.1.zip（一键解压，含文档 + 核心文件（组件）+ 全部 demo 预览）
- 单独下载：核心文件（组件 dart）+ demo 预览（html）+ 核心文档（md）
- 第三方附加：
  - 霞鹜文楷 LXGW WenKai
    https://github.com/lxgw/LxgwWenKai
  - Lucide Icons
    https://lucide.dev

---

EGD v1.1 "Design System Core"

- Portable bundle: Elegant_Geek_Design_v1.1.zip (unzip once: docs + core files (modules) + all demo previews)
- Individual files: core files (module dart) + demo previews (html) + core docs (md)
- Third-party add-ons:
  - LXGW WenKai
    https://github.com/lxgw/LxgwWenKai
  - Lucide Icons
    https://lucide.dev
```

## 5. 第三方约定

| 资源 | 许可证 | 处理方式 |
| --- | --- | --- |
| 霞鹜文楷 LXGW WenKai | OFL 1.1 | 仅官方链接，不入 Release |
| Lucide Icons | ISC | 仅官方链接，不入 Release |

---

# GitHub Release Handbook — EGD Release Conventions

> This document defines the GitHub Release workflow for the EGD project, for maintainers and AI agents.

## 1. Principles

- The repo is a pure front-door (README / README_en / agents); all design assets ship via **Releases**
- **README / README_en / agents are repo front-door files — stay in the repo, never in Releases**
- Releases publish only first-party content; third-party assets (LXGW WenKai / Lucide) are linked officially, never bundled
- One version = one Release (tag matches the version)

## 2. Release Asset Structure

| Category | File | Notes |
| --- | --- | --- |
| Core docs | `Elegant_Geek_Design_v1.1.md` / `Elegant_Geek_Design_en_v1.1.md` | Orchestration docs (full name + version) |
| Core files (modules) | `eg_<module>_v<version>.dart` | Module source, preview via its demo |
| Demo previews | `EGD_v1.1_demo.html` / `eg_<module>_v<version>_demo.html` | Base/module demos (single file, in-page ZH/EN switch) |
| Portable bundle | `Elegant_Geek_Design_v1.1.zip` | Unzip once: docs + core files (modules) + all demo previews |

**Excluded**:

- Changelogs are not uploaded (history lives locally in `_changelog_zh.md` / `_changelog_en.md`)
- EGD core is not released as a standalone `.dart` (described by docs only)
- README / README_en / agents front-door files never in Releases (repo only)
- Third-party assets never bundled (official links only)

## 3. Steps

1. Version done: core `.dart` + dual changelogs (`_changelog_zh.md` / `_changelog_en.md`) + `demo/` (single HTML, ZH/EN switch)
2. Delete old versions, merge history into the latest changelog
3. Tag: `git tag v<version>` and push
4. Build the portable zip (no changelog, no EGD core, no third-party; includes module core files):
   ```
   Compress-Archive -Path <full-dir> -DestinationPath Elegant_Geek_Design_v1.1.zip
   ```
5. Create the Release:
   ```
   gh release create v1.1 --title "EGD v1.1" --notes-file notes.txt <assets...>
   ```
6. Release notes bilingual: Chinese first, English below

## 4. Notes Template (bilingual)

```markdown
EGD v1.1「设计系统本体」

- 完整便携包：Elegant_Geek_Design_v1.1.zip（一键解压，含文档 + 核心文件（组件）+ 全部 demo 预览）
- 单独下载：核心文件（组件 dart）+ demo 预览（html）+ 核心文档（md）
- 第三方附加：
  - 霞鹜文楷 LXGW WenKai
    https://github.com/lxgw/LxgwWenKai
  - Lucide Icons
    https://lucide.dev

---

EGD v1.1 "Design System Core"

- Portable bundle: Elegant_Geek_Design_v1.1.zip (unzip once: docs + core files (modules) + all demo previews)
- Individual files: core files (module dart) + demo previews (html) + core docs (md)
- Third-party add-ons:
  - LXGW WenKai
    https://github.com/lxgw/LxgwWenKai
  - Lucide Icons
    https://lucide.dev
```

## 5. Third-Party Policy

| Asset | License | Handling |
| --- | --- | --- |
| LXGW WenKai | OFL 1.1 | official link only, never in Releases |
| Lucide Icons | ISC | official link only, never in Releases |
