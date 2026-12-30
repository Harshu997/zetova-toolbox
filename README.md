# Zetova Toolbox

**Small tools. Real control.** | by Madushka Harshana Athapaththu

A free-to-use, portable desktop utility collection for creating filesystem links, safely relocating ordinary data folders, and checking file integrity. Everything runs locally. No account, AI model, API key, subscription, or network connection is required to use the app.

![Zetova Toolbox home screen](docs/images/toolbox-home.png)

## Download

Download the platform-specific archive from the [official Releases page](https://github.com/Harshu997/zetova-toolbox/releases/latest). Extract the complete archive before launching; retain the included guide and third-party notices. GitHub may automatically offer "Source code (zip)" and "Source code (tar.gz)" archives of this documentation-only repository. Those contain documentation, not the private application source. Use the official OS-specific portable release assets and the separate SHA256SUMS.txt instead.

| Platform | Build / status |
|---|---|
| Windows x64 | Tested on Windows 11; launch Zetova Toolbox.exe. Windows 10 compatibility has not been verified. |
| macOS Intel (x86_64) | Tested on macOS Sequoia 15; minimum app target macOS 15. Launch Zetova Toolbox.app. Ad-hoc signed, not Developer ID signed or notarized. |
| macOS Apple Silicon | Native ARM (M1–M5) build not tested or supplied; Rosetta execution is also unverified. |
| Linux x86_64 | Tested on Debian 13 with glibc 2.41; requires glibc 2.38+ and X11/XWayland desktop runtime. Not verified on older glibc, musl, ARM or other distributions. |

Linux: extract the .tar.gz archive, open the included folder and run Zetova-Toolbox. Double-click it when your file manager supports launching executables, or run ./Zetova-Toolbox in a terminal. If the executable permission was lost when extracting, run chmod u+x Zetova-Toolbox first. The tar archive preserves its executable bit. Ubuntu 24.04+ may be compatible but has not been tested.

Windows binaries are unsigned; Linux binaries do not carry a publisher signature. Windows may warn that the app is unsigned or has no established download reputation. macOS Gatekeeper may prevent an unnotarized download from opening. Do not disable OS protections. Verify the published SHA-256 digest and run only a copy you trust. The project is not associated with Microsoft or Apple.

## Tools

### GlassLink
- **Windows shortcut (.lnk):** a small Explorer launcher for an existing file or folder. It does not redirect filesystem paths.
- **Linux desktop link (.desktop):** a freedesktop Type=Link file containing an encoded local item URI, not a filesystem redirect. Desktop environment support varies; no executable command is embedded.
- **Finder alias:** a native macOS Finder reference, not a filesystem redirect; requires the supplied native helper.
- **Directory junction:** NTFS directory redirect on Windows, including between local volumes. Not supported on macOS or Linux.
- **Symbolic link:** points to an existing file or directory. Windows may require permission; the app will explain the error, never elevate automatically or modify security settings.
- **Hard link:** a second name for the same regular file on the same filesystem volume. Edits via either name affect the same data. Directory hard links are not supported.
- **Inspect path:** identifies paths and link types, target status and hard-link counts without modifying files.
- **Safe folder migration:** explicitly preview and confirm a verified copy-and-redirect operation. The original data is renamed to a retained backup and the original path is redirected to the verified new physical location. Windows uses a junction; macOS and Linux use a directory symlink with atomic exclusive rename. No original backup is automatically deleted.

Select a tool, drag/drop or paste an existing path (or Browse), choose an existing destination directory and a new name, preview absolute paths, then explicitly confirm Create. Nothing at an existing destination is overwritten. Hard links must stay on one filesystem. The application intentionally rejects unsafe, unsupported or self-referential paths.

### File Integrity
- Generate or verify a standard file SHA-256 digest.
- Generate a deterministic folder digest and export a versioned JSON manifest.
- Compare an exported manifest with a folder or compare two folders. Missing, extra and changed entries are listed.
- Expected vs computed hashes are shown, with MATCH / MISMATCH and differing hexadecimal characters highlighted. Different digest characters do **not** identify changed source bytes.
- Reads are streamed, cancellable and local; verification does not change the files.

The folder-manifest format identifier is zetova-folder-manifest-v1. Its digest is SHA-256 of canonical UTF-8 JSON (sorted keys, compact separators) containing sorted, case-sensitive relative forward-slash paths, directory entries, file sizes and SHA-256 hashes. It excludes file times, absolute location and permissions. It is not a universal standard for folder hashing. Export manifests outside the folders they describe.

## Safety and limitations

Read the [beginner user guide](docs/USER-GUIDE.md) before moving real data. Use migration only on closed, ordinary data folders. It verifies regular file primary contents and directory structure; it does not promise complete preservation of ACLs, Windows alternate streams, macOS resource forks, extended attributes, ownership, sparse/encrypted properties or hard-link relationships. It refuses unreadable files, symbolic/reparse entries, hard-linked files, NTFS alternate data streams, encrypted/sparse NTFS files and meaningful POSIX extended attributes/resource forks. The macOS system-created provenance marker is not itself a reason to refuse. ACLs, ownership and all other metadata are not fully verified. The primary data and directory structure are verified again after renaming the original to its retained backup and before redirect, without overwriting existing paths; if another path appears during commit or rollback, the operation fails closed and preserves the original/backup. Keep a separate backup and retain the original backup until real applications work. The recovery journal records the migration stage; interrupted partial copies are kept for recovery, never silently deleted. Do not relocate system directories, active databases, installed applications or system-managed folders with this tool. Use the application's own approved migration procedure instead.

A hash match establishes matching content given a trusted digest; it is not a signature or malware scan. Close programs and pause sync processes that may modify data before hashing or migrating. This verifies a stable snapshot, not a lock against writers. Network filesystems, special devices and concurrent/malicious filesystem manipulation are outside supported scope. No file or directory is ever relocated by dropping it onto the app; drop only populates a field.

## License and distribution

The original application is proprietary, with private source code. The official unmodified portable binaries are free to use for personal or internal business purposes under [RELEASE-TERMS.md](RELEASE-TERMS.md). You may share the official Releases download link, but you may not redistribute, resell, rehost, repackage or distribute modified releases without prior written permission. Bundled third-party components retain their original licenses and rights.

See [CHANGELOG](CHANGELOG.md), [security reporting](SECURITY.md), and [test evidence](docs/TESTING.md). Please report bugs with version, platform and a synthetic reproduction. Remove private filenames, paths, credentials, logs or screenshots. Third-party attribution appears in [THIRD-PARTY-NOTICES](THIRD-PARTY-NOTICES/).

## Interface previews

![File integrity tools](docs/images/toolbox-integrity.png)

![Checksum verification](docs/images/toolbox-verify.png)
