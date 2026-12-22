<div align="center">
  <img src="./assets/journal-scout-logo.webp" alt="Journal Scout logo" width="96" height="96">
  <h1>Journal Scout for Zotero</h1>
</div>

<div align="center">

**简体中文** · [English](./README.en.md)

<div align="center">
  <p>
    <a href="https://github.com/Rimagination/journal-scout-zotero/releases/latest"><img src="https://img.shields.io/badge/version-0.1.6-167D86?style=flat-square" alt="当前版本 v0.1.6"></a>
    <a href="https://zotero-chinese.com/plugins/#search=Journal+scout"><img src="https://zotero-chinese.com/badges/listed.svg" alt="Zotero 中文社区 · 已收录" height="20"></a>
    <a href="#开始使用"><img src="https://img.shields.io/badge/Zotero-7%E2%80%9311-CC2936?style=flat-square" alt="安装清单支持 Zotero 7–11，实测范围见安装说明"></a>
    <a href="https://journal.scansci.com/"><img src="https://img.shields.io/badge/ScanSci-Journal%20Scout-173A46?style=flat-square" alt="ScanSci Journal Scout 官网"></a>
  </p>
</div>

**在 Zotero 中查看和筛选期刊影响因子、JCR 分区、中科院分区与 CCF 会议等级。** 插件会将核实的指标随条目归档，之后优先读取本地记录与期刊缓存。

[开始使用](#开始使用) · [筛选案例](#使用案例) · [使用边界](#使用边界) · [进阶参考](#进阶参考)

</div>

<a id="这是什么"></a>

![Journal Scout 在 Zotero 文献列表显示期刊指标，右侧面板可选择显示指标与显示位置](./assets/zotero-overview.webp)

## 开始使用

当前版本为 **v0.1.6**。安装清单支持 **Zotero 7–11**。已在 Windows 版 **11.0 和 10.0.11** 实测。7–9 尚未逐版测试，Zotero 6 不支持。

> 插件会将已确认的指标写入条目 Extra 和标签，可能随 Zotero 同步或出现在导出文件中。首次试用建议选择一篇已有刊名和 ISSN 的论文。

1. 从[发行页](https://github.com/Rimagination/journal-scout-zotero/releases/latest)或[官网安装页](https://journal.scansci.com/extension-install.html#zotero-install)下载 `.xpi` 安装包。

2. 在 Zotero 中打开「工具 → 插件」。

   ![在 Zotero 工具菜单中打开插件管理器](https://journal.scansci.com/assets/install-guide/zotero-tools-menu.webp)

3. 点击插件管理器右上角齿轮，选择「从文件安装插件 / Install Plugin From File」，打开下载的 `.xpi` 文件。

   ![在插件管理器齿轮菜单中选择从文件安装插件](https://journal.scansci.com/assets/install-guide/zotero-install-from-file.webp)

4. 安装后选中一篇文献，在 Journal Scout 列或右侧面板查看指标。Windows 下可在「编辑 → 设置 → Journal Scout」中调整显示选项。

<a id="能做什么"></a>

## 使用案例

### 按数值和分级筛选

在 Zotero 高级搜索的字段菜单中选择 **Journal Scout → 影响因子、五年影响因子 IF5、中科院分区、JCR 分区或 CCF 等指标**。例如选择「影响因子 → 大于 → 10」，可筛选已归档影响因子大于 10 的文献。

IF 与 IF5 支持完整小数的**等于、不等于、大于、小于**比较，缺失值不按 0 处理。可与 Zotero 其他条件组合，并保存搜索。筛选读取本地归档，执行时需要启用插件。

Zotero 原生「标签」条件也保留兼容用途，例如「标签 → 包含 → 北大核心」。下图展示原生标签筛选；数值比较使用上面的 Journal Scout 指标字段。

![Zotero 原生标签筛选示例：标签包含北大核心，文献列表同时显示 Journal Scout 指标列](https://journal.scansci.com/assets/install-guide/zotero-tag-filter.webp)

### 导入学校的自定义等级

在「显示设置」或「设置 → Journal Scout → 高校与自定义目录」中导入标准 Excel。核验匹配结果后将等级加入标签列表，在本机匹配。可从[高校与自定义目录](https://journal.scansci.com/catalogs.html)查找可用表格。

### 按习惯调整的显示方式

在显示设置中勾选需要展示的指标，选择「列表与侧边栏」或「仅侧边栏」，并调整标签配色、字号、圆角和间距。显示设置保存在本机，隐藏某项指标不会删除已经归档的数据。侧栏并排展示影响因子和五年影响因子，分别标注数据年份。在「标签样式」中可预览配色和字号。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/sidebar-0.1.6-dark.png">
  <img src="./assets/sidebar-0.1.6-light.png" alt="期刊指标与显示设置侧栏预览" width="660">
</picture>

## 你会得到什么

Journal Scout 列和右侧面板可显示影响因子、五年影响因子 IF5、JCR 分区、中科院分区、Top、CCF 和中文核心等指标。官方 IF5 的「<0.1」保留为范围值，不能视为精确的 0.1。

### 随条目保存的指标

已确认的指标存入条目 Extra，插件同时维护用于兼容原生筛选的标签，保留已有 Extra 正文和用户标签。这些条目修改可以随 Zotero 同步，并可能包含在部分导出文件中。

若要补全整个文库，打开「设置 → Journal Scout → 补全文库期刊指标」。操作覆盖当前文库及其收藏夹，可查看进度并取消；已完成的归档会保留。日常浏览会优先处理当前文献，无需反复刷新。

## 使用边界

- **查询内容**：期刊查询使用条目已有的刊名或 ISSN，会议等级按会议名称匹配 CCF 目录；遇到同名异刊且缺少 ISSN 时，使用文献 DOI 向 Crossref 核对刊号。不上传论文全文或附件。
- **数据完整性**：未收录或无法确认的指标保留为空。指标可能缺失或存在更新延迟，使用时请核对对应年度及原始来源。
- **条目修改**：自动归档会修改 Extra 和插件管理的原生标签，可能随 Zotero 同步及出现在部分导出文件中；只读或正在编辑的条目会跳过。
- **兼容范围**：安装清单的支持范围与逐版实测范围见「开始使用」。本仓库用于发布安装包与使用说明。

判断一篇论文能否支持某个论断时，请核对研究设计与结果。期刊分区只能提供刊物层面的信息。

## 进阶参考

### 插件与数据更新

v0.1.6 适配 Zotero 11 的多窗口和多文库标签页。每个标签页独立显示所选条目的指标，新窗口也能使用 Journal Scout 高级搜索。若 Zotero 11 已停用旧版，请直接从文件安装新版，无需先卸载。

后续更新遵循 Zotero 插件管理器中的自动更新设置。需要立即检查插件新版本时，点击齿轮菜单「检查更新 / Check for Updates」。

网站发布新数据版本后，插件优先更新当前查看的文献，其他条目在后续查看时核对。

| 入口 | 内容 |
| --- | --- |
| [官网安装指南](https://journal.scansci.com/extension-install.html#zotero-install) | 下载入口与图文操作步骤 |
| [发行版本](https://github.com/Rimagination/journal-scout-zotero/releases) | 安装包与各版本更新说明 |
| [问题反馈](https://github.com/Rimagination/journal-scout-zotero/issues) | 安装、匹配、显示及筛选问题 |
| [Journal Scout 官网](https://journal.scansci.com/) | 在线查询与产品信息 |
| [原生更新清单](https://journal.scansci.com/updates/zotero.json) | Zotero 插件版本更新入口 |
| [数据版本信号](https://journal.scansci.com/data/zotero-data-release.json) | 网站发布的指标数据版本信息 |

<a id="english"></a>

[Read in English →](./README.en.md)

## 作者名片

<p align="center">
  <a href="https://raw.githubusercontent.com/Rimagination/easygee/main/assets/readme/author-card.webp"><img src="https://raw.githubusercontent.com/Rimagination/easygee/main/assets/readme/author-card.webp" width="800" alt="川柏同学的名片，含 GitHub 账号 Rimagination 和微信二维码。点击查看原图。"></a>
</p>

## Star History

<p align="center">
  <a href="https://www.star-history.com/?repos=Rimagination%2Fjournal-scout-zotero&amp;type=date&amp;legend=top-left">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=Rimagination%2Fjournal-scout-zotero&amp;type=date&amp;legend=top-left&amp;theme=dark">
      <img src="https://api.star-history.com/svg?repos=Rimagination%2Fjournal-scout-zotero&amp;type=date&amp;legend=top-left&amp;theme=light" width="720" alt="GitHub Star 变化曲线 · Rimagination/journal-scout-zotero">
    </picture>
  </a>
</p>

[查看交互版 Star History](https://www.star-history.com/?repos=Rimagination%2Fjournal-scout-zotero&type=date&legend=top-left)
