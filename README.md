# Citation Preview for Zotero 10

[![Zotero 中文社区 · 已收录](https://zotero-chinese.com/badges/listed.svg)](https://zotero-chinese.com/plugins/)
[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](https://github.com/the-shop/mitnc/blob/main/LICENSE)

Shows verified paper metadata and abstracts inside Zotero's native citation popovers. Hover over a supported citation to read the abstract; grouped citations have numbered buttons for selecting each paper. Moving away closes the native popup. Abstracts come from metadata services and are never generated.

![Citation Preview in Zotero: hovering reference 44 in Kalman-Edit shows the cited paper's title, authors and abstract.](assets/citation-preview-live.png)

Actual Citation Preview 0.2.0 running in Zotero 10.0.8 on Linux. The screenshot shows a public paper and an abstract retrieved from live metadata services. [Capture details and source](assets/README.md#screenshots).

For a first installation, download the XPI from [GitHub Releases](https://github.com/yulong-ge/zotero-citation-preview/releases/latest). In Zotero, open Add-ons → gear → Install Add-on From File. For an existing installation, use **Check for Updates** in the same menu. Disable or remove the addon to undo installation; no restart is required.

The plugin uses private Zotero reader interfaces. Some PDFs cannot be resolved, and correctly identified papers may lack a matching metadata record. See [behavior, privacy and limits](docs/reference.md).

For development, start with [the documentation guide](docs/README.md) and [setup and checks](docs/development.md). Automated GUI tests run in an isolated Zotero profile; they do not control your personal reader. Bug reports and fixes are tracked with [Issues](https://github.com/yulong-ge/zotero-citation-preview/issues) and PRs.

## License

The plugin code and documentation are licensed under [MITNC-1.0](LICENSE) (`LicenseRef-MITNC-1.0`). Adopted repository maintenance materials (`.agents/`, maintenance scripts, and related docs) remain under their original MIT license; see [docs/maintenance-source.md](docs/maintenance-source.md) and [docs/licenses/agent-maintenance-MIT.txt](docs/licenses/agent-maintenance-MIT.txt).
