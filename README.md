# StarShield Documentation & Clean-Room Workpaper Portal (`v0.6.0`)

[![PyPI](https://img.shields.io/pypi/v/starshield-forensics?label=PyPI%20%28PEP%20740%29&color=blue)](https://pypi.org/project/starshield-forensics/)
[![Core Library: starshield-forensics](https://www.bestpractices.dev/projects/16602/badge)](https://www.bestpractices.dev/projects/16602)
[![SLSA 3](https://slsa.dev/images/gh-badge-level3.svg)](https://github.com/Ziqi/starshield-forensics/attestations)

**Official static documentation portal (<https://ziqi.github.io/starshield/>), OpenSSF Scorecard badge endpoint (`8.0 / 10`), and clean-room evidentiary pre-screening workpaper repository for [`starshield-forensics`](https://github.com/Ziqi/starshield-forensics) (`v0.6.0` — pure-stdlib in-memory Velociraptor collection ZIP 4-gate reconciler, ISO 32000 PDF `/ObjStm` & CMap revision inspector, Chromium & Electron LevelDB `.log`/Snappy `.ldb`/`MANIFEST` carver, PNG/JPEG/WebP/MP4 container inspector, RFC 3161/Ed25519 evidence sealer, CASE/Timesketch exporter, check-digit verifier, and 11-tool offline read-only `starshield mcp` server).**

---

## Quick Links

- **Core Python Library, CLI & 11-Tool MCP Server (`starshield-forensics v0.6.0`):** <https://github.com/Ziqi/starshield-forensics>
  - **Zero-Install Showcase:** `uvx --from starshield-forensics starshield demo`
  - **Velociraptor Offline ZIP 4-Gate Triage & Seal:** `uvx --from starshield-forensics starshield ingest-velo-zip Collection.zip`
  - **Offline Read-Only AI Agent `MCP` Server (`11` Tools):** `uvx --from 'starshield-forensics==0.6.0' starshield mcp`
  - **PyPI (PEP 740 Attested) & Homebrew Tap:** [`pip install starshield-forensics`](https://pypi.org/project/starshield-forensics/) · `brew install Ziqi/tap/starshield-forensics`
  - **Supply-Chain & Verification:** [`OpenSSF Best Practices Silver #16602 (226%)`](https://www.bestpractices.dev/projects/16602) · [`OpenSSF Scorecard 8.0/10`](https://github.com/Ziqi/starshield-forensics/actions/workflows/scorecard.yml) · [`SLSA Build Level 3`](https://github.com/Ziqi/starshield-forensics/attestations) · [`611-Vector Validation Summary`](https://github.com/Ziqi/starshield-forensics/blob/main/VALIDATION_REPORT_FSR_ISO17025.md) · Zenodo Concept DOI [`10.5281/zenodo.24145804`](https://doi.org/10.5281/zenodo.24145804)
- **Upstream Ecosystem & DFIR Mentions:** Rapid7 Velociraptor [`Artifact Exchange #1375`](https://docs.velociraptor.app/exchange/artifacts/pages/generic.forensics.starshieldleveldb/), [`Velocidex/go-leveldb#1`](https://github.com/Velocidex/go-leveldb/pull/1) & [`Velocidex/velociraptor#5257`](https://github.com/Velocidex/velociraptor/pull/5257) · Featured in [**This Week in 4n6 (Week 48)**](https://thisweekin4n6.com/2026/11/29/week-48-2026/) & [**Forensic Focus Directory**](https://www.forensicfocus.com/)
- **Sample Clean-Room Evidentiary Workpaper (PDF):** [`Sample_Evidentiary_Triage_Workpaper.pdf`](./Sample_Evidentiary_Triage_Workpaper.pdf) *(100% synthetic supplier-invoice benchmark scenario; zero real case data)*

---

## 中文说明（StarShield 在线文档与净室合成基准门户）

本仓库承载开源数字取证旗舰库 **[`Ziqi/starshield-forensics`](https://github.com/Ziqi/starshield-forensics)**（`v0.6.0`，Linux 基金会 **OpenSSF Silver `#16602` [226%]**、**Scorecard `8.0/10`**、**SLSA Build Level 3**，内置 `11` 项纯离线只读 `MCP` 工具，支持 Velociraptor 离线采集 ZIP 四重防残卷核销、PDF `/ObjStm` 对象流增量篡改深审、Chromium/Electron LevelDB 四态墓碑恢复及 `RFC 3161 / Ed25519` 证据链封存）的静态文档站点（<https://ziqi.github.io/starshield/>）与净室合成工作底稿示例。源码安装与完整命令说明请直接访问主仓 **[`Ziqi/starshield-forensics`](https://github.com/Ziqi/starshield-forensics)**。
