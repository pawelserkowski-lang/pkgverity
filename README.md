# PkgVerity

**Deterministic multi-registry package metadata and source-to-artifact parity verifier for `npm`, `PyPI`, and `Cargo`.**

PkgVerity inspects published package tarballs, wheels, and crate archives against upstream source repositories, lockfiles, and signed provenance attestations without executing package install scripts or relying on probabilistic heuristics.

---

## Problem Statement

Modern software ecosystems routinely distribute build artifacts that diverge from tagged source commits—whether due to unreviewed prepublish scripts, stale lockfiles, stripped metadata, or silent maintainer takeovers. Existing vulnerability scanners primarily match CVE feeds after compromise, leaving teams without a lightweight, deterministic tool to verify whether a resolved dependency matches its declared upstream source revision across `npm`, `PyPI`, and `Cargo`.

## Core Capabilities (Planned)

- **Zero-execution inspection:** Extracts and hashes registry archives (`.tgz`, `.whl`, `.tar.gz`, `.crate`) strictly inside read-only archive parsers—never running `preinstall`, `setup.py`, or `build.rs`.
- **Source-to-artifact parity verification:** Compares normalized file trees, canonical manifests (`package.json`, `PKG-INFO`/`METADATA`, `Cargo.toml`), and declared VCS commit references against upstream Git tags or tarballs.
- **Provenance & lockfile audit:** Cross-checks `npm` provenance (Sigstore/SLSA), PyPI PEP 740 attestations, Cargo `Cargo.lock` checksums, and reproducible normalization rules.
- **Standards-compliant machine output:** Emits deterministic `CycloneDX 1.5` / `SPDX 2.3` JSON reports and reproducible exit codes for CI pipelines and offline air-gapped reviews.

## Planned CLI Usage

```bash
# Verify a single published package against its declared upstream Git tag
pkgverity verify npm:example-pkg@1.4.2 --strict

# Audit a lockfile offline using cached registry tarballs and tag mirrors
pkgverity lockfile ./package-lock.json --cache ./mirror --format cyclonedx > sbom-parity.json

# Compare Cargo.lock and crates.io .crate archives
pkgverity lockfile ./Cargo.lock --strict-parity
```

## Roadmap & Milestones (NLnet NGI0 Commons / CodeSupply Proposal)

- **M1 — Specification & Canonical Archive Diff Engine:** RFC-001 lock-in, deterministic archive canonicalizer for `.tgz`, `.whl`, `.crate`, and normalized manifest parser in Rust.
- **M2 — Multi-Registry Connectors & Source Parity:** Read-only `npm`, `PyPI`, and `crates.io` metadata adapters, Git tag/tree checkout comparison, and `install-script` / binary payload anomaly detection.
- **M3 — Provenance, Lockfile Audit & SBOM Export:** Signature/attestation verification (Sigstore/SLSA/PEP 740), `package-lock.json` / `poetry.lock` / `uv.lock` / `Cargo.lock` parsers, and CycloneDX/SPDX emitters.
- **M4 — Hardening, Air-Gapped Bundle & Reproducible Packaging:** Debian/Nix/OCI reproducible release builds, fuzz testing of archive parsers, documentation, and reference CI action.

## Governance & Steward

- **Steward:** EPS AI SOLUTIONS Sp. z o.o.
- **Architecture:** Strictly deterministic, offline-capable verification (no cloud SaaS dependency, no LLM/AI inference in verification paths).
- **License:** [Apache-2.0](./LICENSE)
