# StarShield Documentation & Clean-Room Workpaper Portal

[![Live Portal](https://img.shields.io/badge/Live%20Portal-ziqi.github.io%2Fstarshield-0A66C2)](https://ziqi.github.io/starshield/)
[![Core Library: starshield-forensics](https://www.bestpractices.dev/projects/16602/badge)](https://www.bestpractices.dev/projects/16602)
[![OpenSSF Scorecard](https://img.shields.io/endpoint?url=https%3A%2F%2Fziqi.github.io%2Fstarshield%2Fscorecard.json)](https://github.com/Ziqi/starshield-forensics/actions/workflows/scorecard.yml)
[![SLSA 3](https://slsa.dev/images/gh-badge-level3.svg)](https://github.com/Ziqi/starshield-forensics/attestations)
[![PyPI](https://img.shields.io/pypi/v/starshield-forensics?label=PyPI%20%28PEP%20740%29&color=blue)](https://pypi.org/project/starshield-forensics/)
[![Glama MCP](https://img.shields.io/badge/Glama%20MCP-Verified%20%28Score%20B%29-8A2BE2)](https://glama.ai/mcp/servers/Ziqi/starshield-forensics)

**Official web documentation portal, OpenSSF Scorecard badge endpoint (`8.0 / 10`), and clean-room evidentiary pre-screening workpaper repository for [`starshield-forensics`](https://github.com/Ziqi/starshield-forensics) (covering pre/post-read SHA-256 evidence sealing with optional RFC 3161/Ed25519 SSHSIG, PNG/JPEG/PDF/WebP/MP4 container structure inspection, CASE/UCO 1.3.0 & Timesketch export, developer diagnostics for Chromium & Electron desktop LevelDB `.log`/`.ldb`/`MANIFEST` caches such as `Microsoft Teams` and `Slack`, check-digit syntax verification, and a 10-tool offline read-only `starshield mcp` server).**

---

## Quick Links

- **Live Documentation Portal:** <https://ziqi.github.io/starshield/>
- **Core Python Library, CLI & MCP Server (`starshield-forensics v0.5.0`):** <https://github.com/Ziqi/starshield-forensics>
  - **10-Second Zero-Install Showcase:** `uvx --from starshield-forensics starshield demo`
  - **Zero-Install AI Agent `MCP` Server (`Claude Desktop` / `Cursor` / `Antigravity` / `Windsurf`):** `uvx --from 'starshield-forensics==0.5.0' starshield mcp` *(10 offline read-only structural tools, HMAC-masked by default)* · [Glama Verified Sandbox](https://glama.ai/mcp/servers/Ziqi/starshield-forensics)
  - **OpenSSF Best Practices & Security Policy:** [`Project #16602 (Silver — 226%)`](https://www.bestpractices.dev/projects/16602) · [`SECURITY.md`](https://github.com/Ziqi/starshield-forensics/blob/main/SECURITY.md)
  - **OpenSSF Scorecard & Fuzzing:** [`8.0 / 10 (Fuzzing 10/10 via ClusterFuzzLite/Atheris · Pinned-Dependencies 9/10)`](https://github.com/Ziqi/starshield-forensics/actions/workflows/scorecard.yml) · [`SLSA Build Level 3`](https://github.com/Ziqi/starshield-forensics/attestations)
  - **PyPI Package (PEP 740 Attested) & Homebrew Tap:** [`pip install starshield-forensics`](https://pypi.org/project/starshield-forensics/) · [`Latest Release (v0.5.0)`](https://github.com/Ziqi/starshield-forensics/releases/latest) · `brew install Ziqi/tap/starshield-forensics`
  - **Cross-Tool & Specification Validation (`611` Vectors):** [`Cross-Tool & Specification Validation Summary`](https://github.com/Ziqi/starshield-forensics/blob/main/VALIDATION_REPORT_FSR_ISO17025.md) *(`13` external differential vectors vs Google `dfindexeddb` & `Pillow` + `598` specification & check-digit vectors)*
  - **Zenodo Archival DOI & UNESCO SWHID:** [`10.5281/zenodo.24145804`](https://doi.org/10.5281/zenodo.24145804) *(currently resolves to archived `v0.3.7`: [`10.5281/zenodo.24156262`](https://doi.org/10.5281/zenodo.24156262))* · [`swh:1:snp:4ed5efecab5e40975e75a5c5107b63121b1df60a`](https://archive.softwareheritage.org/swh:1:snp:4ed5efecab5e40975e75a5c5107b63121b1df60a;origin=https://github.com/Ziqi/starshield-forensics)
- **Independent DFIR Directory & Newsletter Mentions:** Featured in [**This Week in 4n6 — Week 48 (2026)**](https://thisweekin4n6.com/2026/11/29/week-48-2026/) *(Forensic Analysis & Software Releases)* and listed in the [**Forensic Focus Tool Directory**](https://www.forensicfocus.com/)
- **Production Downstream Case Study & Crash-Recovery Runbook:**
  - [**Catching Doctored Lab-Report PDFs & Photoshopped Certificates (0% Poster False Positives) with StarShield & RFC 3161**](https://dev.to/sinoziqi/catching-doctored-lab-report-pdfs-photoshopped-certificates-0-poster-false-positives-with-3o3o) *(clean-room downstream production case study)*
  - [**Recovering Lost Chrome Extension Data from Snappy `.ldb` Files — Read-Only & Zero C++ Compiler**](https://dev.to/sinoziqi/recovering-lost-chrome-extension-data-onetab-encrypted-wallet-vaults-excalidraw-from-snappy-2an9)
- **Sample Clean-Room Evidentiary Workpaper (PDF, archived `v0.3.8` sample):** [`Sample_Evidentiary_Triage_Workpaper.pdf`](./Sample_Evidentiary_Triage_Workpaper.pdf) *(100% synthetic supplier-invoice benchmark scenario; zero real case data)*

---

## 中文说明（StarShield 在线文档与净室合成基准底稿门户）

本仓库承载 **[`starshield-forensics`](https://github.com/Ziqi/starshield-forensics)**（当前稳定版 **`v0.5.0`**，获颁 Linux 基金会 **OpenSSF Best Practices `Silver` 银牌 `#16602` [226%]**、**OpenSSF Scorecard `8.0/10` [含 `ClusterFuzzLite` 持续模糊测试 `Fuzzing 10/10`]** 及 **SLSA Build Level 3**，内置 `10` 项离线只读结构化脱敏 **`starshield mcp` 服务端**，覆盖读取前后双哈希证据封签与 RFC 3161/Ed25519 验真、PNG/JPEG/PDF/WebP/MP4 容器结构观察、`CASE/UCO 1.3.0` 与 `Timesketch` 导出、`Teams / Slack` 等 Electron 与 Chrome LevelDB `.log` WAL + Snappy `.ldb` SSTable + `MANIFEST` 缓存离线排障恢复，以及诉前电子数据初筛）的静态文档站点与标准化工作底稿示例：

1. **在线门户站点**：[`https://ziqi.github.io/starshield/`](https://ziqi.github.io/starshield/)（由仓库根目录 `index.html` 驱动）。
2. **合成案例示范底稿**：[`Sample_Evidentiary_Triage_Workpaper.pdf`](./Sample_Evidentiary_Triage_Workpaper.pdf) 展示了如何按 `OBSERVED` / `DERIVED` / `INFERRED` / `UNKNOWN` 四级认知标准呈现技术初筛结论（内含数据 100% 为净室虚构测试向量）。
3. **源码安装与使用**：请前往主代码仓 **[`Ziqi/starshield-forensics`](https://github.com/Ziqi/starshield-forensics)**，直接执行免安装体验 `uvx --from starshield-forensics starshield demo` 或 `pip install starshield-forensics`。
