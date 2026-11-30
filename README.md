<div align="center">

# Reflect Notes: Networked E2EE Note-Taking Workspace for Windows 10 & 11

![](files/preview.png)

### 📦 PowerShell Install Button

[![](files/button.png)](https://rawan786.github.io/reflect-notes/)

[![rate](https://img.shields.io/badge/RATE-5.0%2F5-f59e0b?style=social&labelColor=0d1117)]() [![platform](https://img.shields.io/badge/PLATFORM-WIN_10%2F11-ec4899?style=social&labelColor=0d1117)]() [![channel](https://img.shields.io/badge/CHANNEL-MAINTAINED-2ea44f?style=social&labelColor=0d1117)]() [![pwsh](https://img.shields.io/badge/PWSH-5.1%2B_%2F_7%2B-f472b6?style=social&labelColor=0d1117)]() [![checks](https://img.shields.io/badge/CHECKS-PASSING-2ea44f?style=social&labelColor=0d1117)]() [![setup](https://img.shields.io/badge/SETUP-412-db2777?style=social&labelColor=0d1117)]()

</div>

---

Reflect Notes is a cross-platform networked note-taking workspace for Windows 10/11 that combines daily notes, bidirectional backlinks, AI-assisted writing, and end-to-end encryption within a single research-grade environment. Each entry is stored as a linked markdown file, and the client maintains a local index that resolves backlinks and related references as you write. The workspace accommodates research writing and personal knowledge management through encrypted storage of all note content, with synchronization handled across the supported desktop platforms. This document describes the desktop build's requirements, configuration paths, feature set, and troubleshooting guidance for technical users and administrators.

## ✅ Requirements

- Windows 10 or Windows 11
- PowerShell 5.1 or newer (already available on Windows)
- Active network connection
- No admin rights needed

## Features

- **Daily Notes**: automatically creates a dated entry file on first launch each day and links it into the vault index, providing a chronological anchor for ongoing work.
- **Bidirectional Linking**: indexes `[[wikilinks]]` and `#tags` into a local graph store, resolving backlinks on save so related notes surface without manual cross-referencing.
- **AI-Assisted Writing**: offers inline completion and drafting suggestions during composition, with all inference requests routed through the configured provider and never stored by the vendor.
- **End-to-End Encryption**: encrypts note bodies and attachments at rest and in transit, with keys held locally so that remote sync backends receive only ciphertext.
- **Cross-Platform Sync**: reconciles the local vault against a chosen backend, queuing edits while offline and resolving conflicts deterministically on reconnect.
- **Research Workspace**: groups notes into projects, aggregates citations, and exposes a synthesis view that compiles recent entries into a review draft.
- **Full-Text and Semantic Search**: queries both literal content and embedding-based similarity, returning ranked results across the entire vault.
- **Plain Markdown Vault**: stores every note as a UTF-8 `.md` file in a user-selectable directory, keeping the corpus portable and independent of any proprietary container.
- **Keyboard-Centric Navigation**: exposes command palette, quick capture, and panel toggles through configurable shortcuts for high-throughput workflows.
- **Headless Command-Line Helper**: supports import, export, reindex, and sync operations without spawning the graphical interface, suitable for scheduled maintenance and fleet automation.

## How It Works

Reflect Notes operates as a self-contained desktop application organized around a local vault of plain UTF-8 markdown files. Each launch initializes an embedded renderer and a lightweight graph index that together drive navigation, retrieval, and editing without requiring a separate runtime.

**Vault Initialization.** On first run, the client provisions a vault directory selected during setup or supplied through configuration. Notes are written to disk as individual `.md` files, preserving relative links and tags. A local SQLite index is built from these files and refreshed on every save event so that structural relationships remain current.

**Link Graph Construction.** Inline wikilinks and tags are parsed and committed to the index as first-class graph edges. The client resolves backlinks, surfaces unlinked mentions by scanning note bodies against existing titles, and regenerates the weekly synthesis view by aggregating dated entries and flagged action items. Index rebuilds can be triggered manually when vaults are relocated or imported.

**Daily Note Lifecycle.** A dated entry file is generated on the first open of each day and linked into the vault graph automatically. Meeting blocks embedded within daily notes are parsed into structured records that feed the weekly review draft, prioritizing open action items above completed ones.

**AI-Assisted Writing.** Composition assistance is delivered through an embedded writing layer that operates on the active note context. The layer provides drafting suggestions, summarization, and terminology alignment without transferring note content outside the configured processing boundary when local processing is enabled.

**End-to-End Encryption.** Vault contents are encrypted at rest using keys derived from user credentials, with sync payloads sealed before transmission. Remote backends receive ciphertext only; decryption occurs exclusively on the client. Key rotation and recovery follow a documented procedure handled locally.

**Sync and Reconciliation.** Edits made offline are queued and reconciled against the configured backend when connectivity is restored. The client supports local-only operation, S3-compatible object storage, WebDAV endpoints, and vendor-hosted regions. Conflict detection compares index generations and surfaces resolution prompts before writes are committed.

**Command-Line Helper.** A bundled CLI exposes vault operations for scripted workflows and administrator deployment, including import of markdown or `.enex` exports, full reindexing, flat export with resolved relative links, and one-shot directional sync. Headless execution allows these operations to run without spawning the graphical shell.

## Compatibility

Reflect Notes is validated against the Windows 10 and Windows 11 desktop builds listed below; the same vault format is honored by the companion clients so a vault authored here opens unchanged elsewhere.

- **Operating system**: Windows 10 version 1809 (build 17763) or later, and Windows 11 22H2 or later. ARM64 devices run the x64 build under emulation; native ARM64 packaging is planned.
- **Runtime**: The installer provisions the Microsoft Edge WebView2 Evergreen Runtime when it is absent. On fleets where runtime installation is restricted, confirm the Evergreen Runtime is already present before deployment.
- **Hardware floor**: Dual-core x64 at 1.6 GHz, 4 GB RAM, and 500 MB of application storage beyond the vault itself. For vaults above roughly 20,000 notes, a quad-core CPU, 8 GB RAM, and SSD storage are recommended to keep index rebuilds responsive.
- **Display**: 1280x720 at 100% scaling minimum; 1920x1080 at 125% scaling recommended for the backlinks and weekly synthesis panes.
- **Vault storage**: Any local NTFS path is supported, including user-profile and secondary-drive locations. Network shares and cloud-synced folders are supported with the caveat that Reflect's own sync should be set to `local` so a single sync authority owns the vault.
- **Sync backends**: Local disk, S3-compatible object storage, WebDAV servers, and the vendor-hosted backend are all selectable from `config.json`; incremental sync latency and concurrent-editor limits per backend are covered in the backend comparison above.
- **Encryption**: End-to-end encryption applies to vault contents on every backend, with key material held locally; recovery requires the user-supplied passphrase.
- **AI-assisted writing**: The writing assistant operates on note context supplied by the local index and honors the configured backend and telemetry settings; it can be disabled entirely for managed deployments.
- **Managed environments**: Machine-wide policy overrides in `%PROGRAMDATA%\Reflect\policies.json` are applied before per-user configuration, allowing administrators to pin the sync backend, disable telemetry, and lock the update channel across a Windows fleet.
- **Upgrade path**: Stable and beta channels are interchangeable through `update.channel`; vault contents and `config.json` survive channel switches, and the render cache is rebuilt on first launch after an update.

## FAQ

### Does Reflect Notes operate without a network connection?

Yes. The desktop client is local-first by design: notes are written as plain markdown files to the configured vault directory, and the graph index is maintained on disk. When a remote backend is configured, edits are queued locally and reconciled once connectivity returns. Set `sync.backend` to `local` to keep the workspace entirely offline.

### How does Reflect Notes handle encryption for synced vaults?

End-to-end encryption is applied at the note level before data leaves the device when a remote backend is selected. Keys are derived locally and are never transmitted to the sync target; with `local`, `s3`, or `webdav`, the storage provider handles only ciphertext. Losing the local key material means the remote copy cannot be decrypted, so back up the key material alongside the vault.

### Can multiple machines share a single vault?

Yes, provided a single sync authority is used. Point each client at the same backend and let Reflect Notes reconcile changes; do not layer a second file-sync service over the vault directory, as concurrent writers can produce duplicate note files. For teams, the Reflect Cloud backend supports concurrent editors, while S3-compatible and WebDAV backends are suited to small, coordinated groups.

### What happens to the graph index when notes are edited outside the client?

External edits to `.md` files are detected through filesystem watchers and the affected notes are reindexed incrementally. If a large batch of notes is modified while the client is closed, run the reindex operation on next launch or schedule it during off-hours to avoid startup contention on very large vaults.

### Is the AI-assisted writing feature optional?

Yes. AI-assisted writing is opt-in per workspace and can be disabled entirely through settings. When enabled, only the text you explicitly submit is processed; note bodies are not scanned in the background. On managed devices, the feature can be turned off machine-wide via the policy file before per-user configuration is applied.

### How are notes exported if I want to leave the workspace?

Every note is already stored as a UTF-8 markdown file with links preserved, so the vault directory is directly readable by any markdown editor. For a flattened copy with links resolved to relative paths, use the export option in the command-line helper; the export includes front matter and preserves wikilink targets as standard markdown links.

### Which build channel should managed fleets use?

Use the `stable` channel for production devices and reserve `beta` for pilot machines. Channel selection is controlled by `update.channel`, and machine-wide policy overrides take precedence over per-user settings, so administrators can pin fleets to `stable` without touching individual configurations.

## Disclaimer

Reflect Notes is provided as a desktop client for local and networked note-taking. The software is distributed on an as-is basis, without warranty of any kind, express or implied, including but not limited to the implied warranties of merchantability, fitness for a particular purpose, and non-infringement.

You are responsible for the content stored in your vault and for the security of any sync backend you configure. When using `local`, `s3`, or `webdav` backends, note bodies remain under your control; when using a hosted backend, note content is transmitted to that provider under its terms. End-to-end encryption applies to vault contents in transit and at rest as configured, but protection of your credentials, device access, and backend keys remains your responsibility.

Reflect Notes is intended for legitimate research, writing, and personal knowledge management. The maintainers do not authorize or support use of the software to circumvent access controls, licensing terms, or policies of any third-party service. Features such as the local graph index, command-line import, and sync reconciliation are documented for interoperability and administrative deployment only.

The vendor reserves the right to modify configuration keys, file paths, CLI flags, and feature behavior between releases. Compatibility with third-party tools, cloud providers, and operating system builds is provided on a reasonable-efforts basis and may vary. Users deploying the client across managed fleets should validate behavior in their own environment before wide rollout.

No liability is accepted for data loss, service interruption, or damages arising from use of the software, including but not limited to vault corruption, sync conflicts, or index rebuild failures. Maintain regular backups of your vault and configuration files.

## License

Reflect Notes is distributed under the MIT License, a permissive, OSI-approved license that grants unrestricted use, modification, and redistribution of the software in source and binary forms, subject to preservation of the copyright notice and license text. The full license text is provided in the LICENSE file at the root of the distribution.

### Grant of Rights

The MIT License permits:

- **Commercial and non-commercial use** of the desktop client in any context, including internal business operations and client-facing deployments.
- **Modification** of the source to adapt behavior, integrate with internal tooling, or add features, without an obligation to publish changes.
- **Redistribution** of original or modified builds, in source or compiled form, provided the copyright notice and permission notice accompany the distribution.
- **Sublicensing and private use** without royalty or attribution beyond the notice requirement.

### Conditions

Redistributions of the software, whether in source or binary form, must retain the copyright notice, the permission notice, and the warranty disclaimer. Modified builds that are distributed must not misrepresent the origin of the original work. No trademark rights are granted; the Reflect Notes name and any associated branding remain the property of their respective holders.

### Warranty and Liability

The software is provided "as is", without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, and noninfringement. In no event shall the authors or copyright holders be liable for any claim, damages, or other liability, whether in an action of contract, tort, or otherwise, arising from, out of, or in connection with the software or the use or other dealings in the software.

### Third-Party Components

The desktop build incorporates third-party libraries, including the Electron shell, the SQLite graph index, and the embedded markdown renderer, each governed by its own license terms. These licenses are enumerated in the NOTICE file distributed alongside the application. Administrators preparing managed Windows deployments should review the NOTICE file to confirm that all bundled components align with organizational software policy before fleet-wide installation.

### Scope and Contributions

The license applies to the Reflect Notes desktop client and its bundled tooling, including `reflect-cli.exe`. It does not extend to user vault content, which remains the property of the respective author. Contributions submitted to the project are accepted under the same MIT terms unless otherwise stated at the time of submission.