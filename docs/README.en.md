<div align="center">

[Deutsch](../README.md)　/　**English**

<img src="../assets/tresor-beta-hero.svg" alt="Tresor experimental beta — made for testing, not storing real data. Original concept artwork; not a product screenshot." width="100%" />

# Tresor · Beta Lab

**Experimental Windows desktop project for local file handling · Synthetic data only**

</div>

> [!CAUTION]
> ### STRICTLY FOR TESTING — DO NOT STORE REAL DATA
>
> **Tresor is an unfinished experimental beta, not a production product, secure-storage service, reliable backup system, or certified security tool.**
>
> **Never store, encrypt for real-world safekeeping, back up, share, or protect actual data with Tresor.** Do not import real documents, personal photos, credentials, financial information, business information, or confidential material.
>
> Only use **synthetic, disposable test files in an isolated test environment**. Beta builds may contain security weaknesses, corrupt files, lose data, or break compatibility. **No guarantee of confidentiality, integrity, recoverability, availability, or support is provided.**
>
> **The presence of cryptography, installers, signed artifacts, checksum files, or an update mechanism does not make these builds safe for real-world use.**

## What am I testing?

Can I export a file with exactly the same contents after importing it? What happens if the operation stops halfway through? Tresor is my test project for these questions. The interface uses React and TypeScript, with Tauri and Rust on the desktop.

[Public test builds](https://github.com/rootkid-code/tresor-releases/releases)　·　[Project guide (DE)](PROJECT_OVERVIEW.md)　·　[Documented build from 23 December 2026](https://github.com/rootkid-code/tresor-releases/releases/tag/v0.1.1-beta.14)

## A test with a disposable file

![Test export of demo.txt. Record the result if the contents match. Stop if they differ.](../assets/file-check.en.svg)

1. In an **isolated test environment**, create `demo.txt` containing `TEST-042`. Keep the synthetic original for comparison.
2. Import it into an empty test vault. Lock the vault, reopen it and export the file to a separate empty folder.
3. Compare the files byte for byte. Stop if they differ or an error occurs. Record the version, step and observation without private paths or raw logs.
4. Remove the test vault and all test files.

**What a match tells you** — The same bytes came back in this particular test. That tells you nothing about confidentiality, resilience or future recovery.

<img src="../assets/tresor-test-workflow.svg" alt="Three-step test workflow: prepare synthetic data, test in isolation, discard test outputs. Original conceptual illustration." width="100%" />

## Status and limitations

| Area | What to keep in mind |
| --- | --- |
| **Windows x64** | [Beta 14](https://github.com/rootkid-code/tresor-releases/releases/tag/v0.1.1-beta.14) documents updater signature and SHA-256 checks. This build lacks Authenticode certification and GitHub build attestation. |
| **Recovery** | Interrupted writes, damaged files, backups and migrations require further testing. A complete rollback to an older vault state may go undetected. |
| **Environment** | No assurance against compromised operating systems, malware, keyloggers or screen capture. |
| **Release** | No independent security clearance, stable version or promised release date. |

<details>
<summary><strong>What still needs to be checked?</strong></summary>

- Independent review of security mechanisms, system boundaries and dependencies, followed by fixes and retesting.
- Installation, upgrades, rollback and removal across Windows environments.
- Usability, accessibility, resource use and clear error messages.
- Documented support boundaries, reporting channels and acceptance criteria.

</details>

This repository hosts documentation and test builds. The application source remains private. The diagrams illustrate test scenarios and do not report actual test results.

[All beta packages](https://github.com/rootkid-code/tresor-releases/releases) · [Presentation notes (DE)](GITHUB_PRESENTATION.md) · **Never use real data.**

---

<div align="center">

[Deutsch](../README.md)　/　**English**

</div>
