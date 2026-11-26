# StarShield Documentation & Evidentiary Workpaper Portal

[![Live Portal](https://img.shields.io/badge/Live%20Portal-ziqi.github.io%2Fstarshield-0A66C2)](https://ziqi.github.io/starshield/)
[![Core Library: starshield-forensics](https://www.bestpractices.dev/projects/16602/badge)](https://www.bestpractices.dev/projects/16602)
[![OpenSSF Scorecard](https://img.shields.io/endpoint?url=https%3A%2F%2Fziqi.github.io%2Fstarshield%2Fscorecard.json)](https://github.com/Ziqi/starshield-forensics/actions/workflows/scorecard.yml)
[![SLSA 3](https://slsa.dev/images/gh-badge-level3.svg)](https://github.com/Ziqi/starshield-forensics/attestations)
[![OSPS Baseline](https://img.shields.io/badge/OpenSSF%20OSPS%20Baseline-Level%203%20%28EU%20CRA%20Aligned%29-brightgreen)](https://github.com/Ziqi/starshield-forensics/blob/main/SECURITY.md#5-openssf-osps-baseline-level-3--eu-cyber-resilience-act-cra-alignment)
[![UK FSR Statutory Code / ISO 17025 Validation](https://img.shields.io/badge/Validation-UK%20FSR%20%28FSA--DIG--100%29%20%26%20ISO%2017025%20Aligned-blue)](https://github.com/Ziqi/starshield-forensics/blob/main/VALIDATION_REPORT_FSR_ISO17025.md)
[![PyPI](https://img.shields.io/pypi/v/starshield-forensics?label=PyPI%20%28PEP%20740%29&color=blue)](https://pypi.org/project/starshield-forensics/)
[![Glama MCP](https://img.shields.io/badge/Glama%20MCP-Verified%20%28Score%20B%29-8A2BE2)](https://glama.ai/mcp/servers/Ziqi/starshield-forensics)

**Official web documentation portal, OpenSSF Scorecard badge endpoint (`8.0 / 10`), and clean-room evidentiary triage workpaper repository for [`starshield-forensics`](https://github.com/Ziqi/starshield-forensics) (covering FinTech/e-commerce screenshot & PDF structural screening, developer diagnostics for Chromium & Electron desktop LevelDB caches such as `Microsoft Teams` and `Slack`, UK FSR / ISO 17025 DFIR triage, and a zero-dependency `starshield mcp` server).**

---

## Quick Links

- **Live Documentation Portal:** <https://ziqi.github.io/starshield/>
- **Core Python Library, CLI & MCP Server (`starshield-forensics v0.4.0`):** <https://github.com/Ziqi/starshield-forensics>
  - **10-Second Zero-Install Showcase:** `uvx --from starshield-forensics starshield demo`
  - **Zero-Install AI Agent `MCP` Server (`Claude Desktop` / `Cursor` / `Antigravity` / `Windsurf`):** `uvx --from starshield-forensics starshield mcp` *(8 read-only structural tools, HMAC-masked by default)* · [Glama Verified Sandbox](https://glama.ai/mcp/servers/Ziqi/starshield-forensics)
  - **OpenSSF Best Practices & OSPS Baseline:** [`Project #16602 (Silver — 226%)`](https://www.bestpractices.dev/projects/16602) · [`OSPS Baseline Level 3 (EU CRA)`](https://github.com/Ziqi/starshield-forensics/blob/main/SECURITY.md#5-openssf-osps-baseline-level-3--eu-cyber-resilience-act-cra-alignment)
  - **OpenSSF Scorecard & Fuzzing:** [`8.0 / 10 (Fuzzing 10/10 via ClusterFuzzLite/Atheris · Pinned-Dependencies 9/10)`](https://github.com/Ziqi/starshield-forensics/actions/workflows/scorecard.yml) · [`SLSA Build Level 3`](https://github.com/Ziqi/starshield-forensics/attestations)
  - **PyPI Package (PEP 740 Attested) & Homebrew Tap:** [`pip install starshield-forensics`](https://pypi.org/project/starshield-forensics/) · [`Latest Release (v0.4.0)`](https://github.com/Ziqi/starshield-forensics/releases/latest) · `brew install Ziqi/tap/starshield-forensics`
  - **Method Validation:** [`UK FSR Statutory Code (FSA – DIG 100) / ISO 17025 Summary`](https://github.com/Ziqi/starshield-forensics/blob/main/VALIDATION_REPORT_FSR_ISO17025.md)
  - **Zenodo Archival DOI & UNESCO SWHID:** [`10.5281/zenodo.24145804`](https://doi.org/10.5281/zenodo.24145804) *(currently resolves to archived `v0.3.7`: [`10.5281/zenodo.24156262`](https://doi.org/10.5281/zenodo.24156262))* · [`swh:1:snp:4ed5efecab5e40975e75a5c5107b63121b1df60a`](https://archive.softwareheritage.org/swh:1:snp:4ed5efecab5e40975e75a5c5107b63121b1df60a;origin=https://github.com/Ziqi/starshield-forensics)
- **Sample Clean-Room Evidentiary Workpaper (PDF, archived `v0.3.8` sample):** [`Sample_Evidentiary_Triage_Workpaper.pdf`](./Sample_Evidentiary_Triage_Workpaper.pdf) *(100% synthetic supplier-invoice benchmark scenario; zero real case data)*

---

## 中文说明（StarShield 在线文档与净室合成基准底稿门户）

本仓库承载 **[`starshield-forensics`](https://github.com/Ziqi/starshield-forensics)**（当前稳定版 **`v0.4.0`**，获颁 Linux 基金会 **OpenSSF Best Practices `Silver` 银牌 `#16602` [226%]**、**OpenSSF OSPS Baseline Level 3**、**OpenSSF Scorecard `8.0/10` [含 `ClusterFuzzLite` 持续模糊测试 `Fuzzing 10/10`]** 及 **SLSA Level 3**，内置只读结构化脱敏 **`starshield mcp` 服务端**，覆盖财务/电商截图与 PDF 容器结构初筛、`Teams / Slack` 等 Electron 与 Chrome LevelDB `.log` WAL + Snappy `.ldb` SSTable + `MANIFEST` 缓存离线排障恢复，以及诉前电子证据初筛）的静态文档站点与标准化证据初筛工作底稿示例：

1. **在线门户站点**：[`https://ziqi.github.io/starshield/`](https://ziqi.github.io/starshield/)（由仓库根目录 `index.html` 驱动）。
2. **合成案例示范底稿**：[`Sample_Evidentiary_Triage_Workpaper.pdf`](./Sample_Evidentiary_Triage_Workpaper.pdf) 展示了如何按 `OBSERVED` / `DERIVED` / `INFERRED` / `UNKNOWN` 四级认知标准向律所与调查机构呈现技术初筛结论（内含数据 100% 为净室虚构测试向量）。
3. **源码安装与使用**：请前往主代码仓 **[`Ziqi/starshield-forensics`](https://github.com/Ziqi/starshield-forensics)**，直接执行免安装体验 `uvx --from starshield-forensics starshield demo` 或 `pip install starshield-forensics`。
