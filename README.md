<!-- SPDX-FileCopyrightText: 2026 Ziqi Xiao -->
<!-- SPDX-License-Identifier: MIT -->

# StarShield Documentation & Workpaper Portal (`v0.6.0`)

[![PyPI](https://img.shields.io/pypi/v/starshield-forensics?label=PyPI%20%28PEP%20740%29&color=blue)](https://pypi.org/project/starshield-forensics/)
[![OpenSSF Best Practices](https://www.bestpractices.dev/projects/16602/badge)](https://www.bestpractices.dev/projects/16602)
[![SLSA 3](https://slsa.dev/images/gh-badge-level3.svg)](https://github.com/Ziqi/starshield-forensics/attestations)

**Models extract; deterministic code decides.** Static documentation portal (<https://ziqi.github.io/starshield/>), OpenSSF Scorecard endpoint (`8.0 / 10`), and synthetic pre-screening workpaper archive for **[`Ziqi/starshield-forensics`](https://github.com/Ziqi/starshield-forensics)** (`v0.6.0` · pure `Python >= 3.10` stdlib · `0` dependencies).

## 1. Quickstart (`starshield-forensics`)

```bash
uvx --from starshield-forensics starshield demo
uvx --from starshield-forensics starshield ingest-velo-zip Collection.zip
uvx --from "starshield-forensics==0.6.0" starshield mcp
```

## 2. Portal & Specification Index

| Resource | Deterministic Scope | Entry |
| :--- | :--- | :--- |
| **Core Engine & 11-Tool MCP** | Velociraptor 4-gate ZIP reconciler, LevelDB WAL/`.ldb` carver, PDF `/ObjStm` & CMap diffing, media screening & `RFC 3161` / `Ed25519` sealing | [`Ziqi/starshield-forensics`](https://github.com/Ziqi/starshield-forensics) · [`PyPI`](https://pypi.org/project/starshield-forensics/) · `brew install Ziqi/tap/starshield-forensics` |
| **IndexedDB Spec (`v1.0`)** | Clean-room Chromium LevelDB & Blink binary format specification + 20-vector verifier | [`SPEC_CHROMIUM_INDEXEDDB_BINARY_FORMAT_V1.md`](https://github.com/Ziqi/starshield-forensics/blob/main/docs/specs/SPEC_CHROMIUM_INDEXEDDB_BINARY_FORMAT_V1.md) · [DOI `10.5281/zenodo.25553596`](https://doi.org/10.5281/zenodo.25553596) |
| **`StarShield-Bench-24`** | 24-case seeded benchmark (`python3 benchmark/benchmark_suite.py`) & 611-vector validation | [`VALIDATION_REPORT_FSR_ISO17025.md`](https://github.com/Ziqi/starshield-forensics/blob/main/VALIDATION_REPORT_FSR_ISO17025.md) · [Zenodo `10.5281/zenodo.24145804`](https://doi.org/10.5281/zenodo.24145804) |
| **Synthetic Workpaper** | 100% clean-room supplier-invoice benchmark workpaper (`0` real case data) | [`Sample_Evidentiary_Triage_Workpaper.pdf`](./Sample_Evidentiary_Triage_Workpaper.pdf) |
| **Upstream Integrations** | Merged Velociraptor VQL/LevelDB engine PRs & DFIR directory listings | [`Exchange #1375`](https://docs.velociraptor.app/exchange/artifacts/pages/generic.forensics.starshieldleveldb/) · [`go-leveldb#1`](https://github.com/Velocidex/go-leveldb/pull/1) · [`velociraptor#5257`](https://github.com/Velocidex/velociraptor/pull/5257) |

## 3. 中文导览

本仓库承载 **[`Ziqi/starshield-forensics`](https://github.com/Ziqi/starshield-forensics)**（`v0.6.0`，**OpenSSF Silver `#16602`**、**Scorecard `8.0/10`**、**SLSA L3**，`Python >= 3.10` 纯标准库零依赖，内置 `11` 项离线只读 `MCP` 工具）的静态文档门户（<https://ziqi.github.io/starshield/>）与净室合成工作底稿示例。
