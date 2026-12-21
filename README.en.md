<div align="center">
  <img src="./assets/journal-scout-logo.webp" alt="Journal Scout logo" width="96" height="96">
  <h1>Journal Scout for Zotero</h1>
</div>

<div align="center">

[简体中文](./README.md) · **English**

<div align="center">
  <p>
    <a href="https://github.com/Rimagination/journal-scout-zotero/releases/latest"><img src="https://img.shields.io/badge/version-0.1.3.1-167D86?style=flat-square" alt="Version v0.1.3.1"></a>
    <a href="https://zotero-chinese.com/plugins/#search=Journal+scout"><img src="https://zotero-chinese.com/badges/listed.svg" alt="Listed by the Chinese Zotero community" height="20"></a>
    <a href="#quick-start"><img src="https://img.shields.io/badge/Zotero-7%E2%80%9310-CC2936?style=flat-square" alt="Manifest covers Zotero 7–10. See Quick start for tested versions."></a>
    <a href="https://journal.scansci.com/"><img src="https://img.shields.io/badge/ScanSci-Journal%20Scout-173A46?style=flat-square" alt="Journal Scout website"></a>
  </p>
</div>

**View and filter journal impact factors, JCR quartiles, Chinese Academy of Sciences rankings and CCF conference tiers in Zotero.** Journal Scout archives verified metrics with each item and reuses local records and the journal cache.

[Quick start](#quick-start) · [Examples](#examples) · [Limits](#limits) · [Updates and resources](#updates-and-resources)

</div>

![The Journal Scout column in Zotero and the panel for selecting metrics and display locations](./assets/zotero-overview.webp)

## Quick start

This guide covers **v0.1.3.1**. The manifest lists **Zotero 7–10**. Testing covered **10.0.8**. Versions 7–9 have not been individually tested. Zotero 6 is unsupported.

> The plugin writes confirmed metrics to Extra and native tags. These changes can sync through Zotero and appear in some exports. Start with an article that has a journal name and ISSN.

1. Download the `.xpi` from the [latest release](https://github.com/Rimagination/journal-scout-zotero/releases/latest) or [installation page](https://journal.scansci.com/extension-install.html#zotero-install).

2. In Zotero, open **Tools → Plugins**.

   ![Opening the plugin manager from the Zotero Tools menu](https://journal.scansci.com/assets/install-guide/zotero-tools-menu.webp)

3. Open the gear menu, select **Install Plugin From File** and choose the downloaded `.xpi`.

   ![Install Plugin From File in the plugin manager](https://journal.scansci.com/assets/install-guide/zotero-install-from-file.webp)

4. Select an article and check the Journal Scout column or right panel. On Windows, open **Edit → Settings → Journal Scout** to change the display.

## Examples

### Find articles by impact factor

In Advanced Search, choose a field under **Journal Scout**, such as impact factor, five-year impact factor (IF5), JCR quartile, CAS ranking or CCF tier. Try **Impact factor → is greater than → 10** to find articles whose archived journal impact factor exceeds 10.

IF and IF5 support decimal comparisons for equal, unequal, greater than and less than. Missing values stay empty. Combine conditions with other Zotero fields and save the search. The plugin must be active to search local archives.

For labels such as `北大核心` (Peking University Core Journals), use the native **Tag → contains** condition shown below. For numeric comparisons, use the dedicated Journal Scout fields above.

![Native Zotero tag search for Peking University Core Journals with the metrics column visible](https://journal.scansci.com/assets/install-guide/zotero-tag-filter.webp)

### Import an institutional ranking

Open the display settings or **Settings → Journal Scout → 高校与自定义目录**. Import a standard Excel file, verify the match and add the ranking to the label list for local matching. See the [institutional catalog library](https://journal.scansci.com/catalogs.html) for available spreadsheets.

### Customize the display

Choose which metrics appear, show both the list column and sidebar or just the sidebar, and adjust colors, font sizes, spacing and corner radius. Display settings stay local. Hiding a metric preserves its archived value.

## Outputs and item changes

The column and panel can show impact factor, IF5, JCR quartile, CAS rankings, Top, CCF and Chinese core journal labels. Official IF5 values reported as `<0.1` stay ranges and are excluded from exact 0.1 comparisons.

The plugin writes confirmed metrics to Extra and maintains native tags for filtering. It preserves existing Extra notes and user tags. These item edits can sync and appear in some exports.

To fill in a library, open **Settings → Journal Scout → 补全文库期刊指标**. This covers the current library and its collections. You can monitor progress or cancel and keep completed records. Routine browsing prioritizes the current item.

## Limits

- Journal lookups use the title or ISSN. Conference matching uses the conference name and CCF catalog. If journal names are ambiguous and the ISSN is missing, the plugin can query Crossref with the DOI. It does not upload article text or attachments.
- Unknown metrics remain blank. Coverage and updates can lag. Check the year and original source.
- Read-only items and items being edited are skipped. See Quick start for tested Zotero versions.
- Rankings describe venues. To assess a claim, read the individual study's methods and results.

## Updates and resources

Version 0.1.3.1 collapses the internal Extra archive by default while keeping personal notes visible. It improves full-title alias matching, corrects verified missing labels and rechecks old cached records as you view items. Excel catalogs, subject-specific quartiles, numeric filters and syncable archives remain available.

Users of v0.1.0–v0.1.3 can use **Check for Updates** in the plugin manager gear menu. Plugin releases follow Zotero's update settings. Data revisions come from the website. The current item updates first and other items are checked when displayed.

| Resource | Purpose |
| --- | --- |
| [Installation guide](https://journal.scansci.com/extension-install.html#zotero-install) | Download and illustrated steps |
| [Releases](https://github.com/Rimagination/journal-scout-zotero/releases) | Packages and release notes |
| [Issues](https://github.com/Rimagination/journal-scout-zotero/issues) | Report installation, matching, display or search problems |
| [Journal Scout](https://journal.scansci.com/) | Search online |
| [Plugin update manifest](https://journal.scansci.com/updates/zotero.json) | Zotero plugin version |
| [Data revision signal](https://journal.scansci.com/data/zotero-data-release.json) | Website data revision |

## About the author

<p align="center">
  <a href="https://raw.githubusercontent.com/Rimagination/easygee/main/assets/readme/author-card.webp"><img src="https://raw.githubusercontent.com/Rimagination/easygee/main/assets/readme/author-card.webp" width="800" alt="Contact card for 川柏同学 with GitHub handle Rimagination and a WeChat QR code. Open the full-size image."></a>
</p>

## Star History

<p align="center">
  <a href="https://www.star-history.com/?repos=Rimagination%2Fjournal-scout-zotero&amp;type=date&amp;legend=top-left">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=Rimagination%2Fjournal-scout-zotero&amp;type=date&amp;legend=top-left&amp;theme=dark">
      <img src="https://api.star-history.com/svg?repos=Rimagination%2Fjournal-scout-zotero&amp;type=date&amp;legend=top-left&amp;theme=light" width="720" alt="GitHub star history for Rimagination/journal-scout-zotero">
    </picture>
  </a>
</p>

[Open the interactive Star History chart](https://www.star-history.com/?repos=Rimagination%2Fjournal-scout-zotero&type=date&legend=top-left)
