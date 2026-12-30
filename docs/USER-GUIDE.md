# Zetova Toolbox · by Madushka Harshana Athapaththu

**Version 1.0.0 — Portable local tools**

This tool needs no account, cloud API, network or installer. It uses standard platform filesystem APIs and SHA-256. Extract the release archive if one was provided. On Windows, double-click **Zetova Toolbox.exe**. On macOS, open the native **Zetova Toolbox.app** built for your architecture; the Mac build does not include the Windows executable. Windows may show reputation/unsigned-app warnings because this is an unsigned portable application. Only run a copy you trust and verify its release digest. A Windows build does not run on macOS and an Intel Mac build is not automatically an Apple Silicon-native build. On Linux x86_64, extract the .tar.gz and run Zetova-Toolbox, double-click if supported or use ./Zetova-Toolbox; chmod u+x Zetova-Toolbox only if permission was lost. Debian 13, glibc 2.41 was tested. The bundle requires glibc 2.38+ and an X11/XWayland desktop; older libraries, ARM and musl are unverified.

## GlassLink

1. Select the link type on the GlassLink page. The description tells you what it does.
2. Paste the full source path, drag and drop an existing file/folder into the input, or click File/Folder to browse. Press Enter/Continue.
3. Select the existing destination **folder**, then enter the **new item name**. Nothing already at that destination is overwritten.
4. Review the two absolute paths and select **Create**.

| Link | Meaning |
| --- | --- |
| Windows shortcut (.lnk) | Explorer launcher; it does not preserve a program's old filesystem path. Windows only. |
| Linux desktop link (.desktop) | A freedesktop Type=Link reference (a local URI), not a filesystem redirection. Support varies by desktop. |
| Finder alias | Native Finder reference. Available on macOS when the bundled Foundation helper is present. Not a filesystem redirection. |
| Directory junction | NTFS directory redirection on Windows. It can link a folder to another local drive. |
| Symbolic link | Filesystem pointer to an existing file or folder. macOS normal user permissions generally suffice; on Windows, link creation may be denied without the appropriate privilege. The toolbox never enables Developer Mode, disables UAC, or elevates itself. |
| Hard link | Another name for the same **file** on the **same filesystem volume**. It is not a copy; edits affect both names. Directory hard links are not supported. |
| Inspect | Reports a path type, target status for junctions/symlinks, and hard-link count. It never deletes the link or target. |

### Safe folder migration

This is a separate wizard because folder relocation has more consequences. Choose an ordinary data folder and a new, unused destination directory on the same or another drive. Close applications writing to the folder. Confirm the preview, which shows the original path, new permanent path, retained original backup, and recovery journal.

The toolbox scans the folder without following reparse points/symlinks, creates a uniquely named staging copy, SHA-256 hashes and compares its regular file contents and relative directory entries, checks the original again, then renames the staging copy to its final destination. It renames the original folder to a **unique sibling backup** and creates a junction at the old Windows path (directory symlink on macOS and Linux). It verifies the new link resolves to the correct physical folder. The original backup is always retained. The app NEVER deletes this backup. A primary data hash does not prove metadata equivalence. Keep the backup unless you have independently verified all metadata/application needs and created another backup.

**Limitations:** In v1 this is a verified copy of regular file primary data streams and directory structure; it is not a full filesystem backup and does not preserve all ACLs, alternate data streams, resource forks/extended metadata, hard-link relationships, ownership, sparse/encryption metadata, or application-specific state. Do not use this workflow for Windows/system installation folders or applications that require those attributes. For active data, use the application's official relocation process. Unreadable items, reparse points, hard-linked files, NTFS alternate streams, encrypted/sparse NTFS entries and meaningful POSIX extended attributes/resource forks abort rather than being silently skipped. The macOS system-created provenance marker is not treated as meaningful for this check. ACLs, ownership and all other metadata are not fully verified. Exclusive native renames refuse any newly appeared destination or rollback collision. After renaming both trees, the app rechecks the backup and destination again before redirect; if a late edit is detected, it restores the original when safe and retains all copies. This verifies a stable snapshot; it cannot lock a folder against writers. Close applications and pause sync processes before starting. Change-detection uses file identity, size, modification and change timestamps; no portable app can reliably prevent active or malicious concurrent filesystem modification, so shut down active writers first.

Cancel during hashing/copying/verifying before the final redirect. The source remains or is restored. A partial staging folder or verified destination is retained, not silently removed. If interrupted, read the recovery journal next to the original folder. If the old path is absent and a backup exists, first verify the backup data and consult the journal before restoring; use Windows Explorer only after understanding which item is a junction vs actual folder. Never recursively delete a junction target by mistake.

## File Integrity

- **Generate SHA-256:** Choose a file for the standard 64 hexadecimal character SHA-256 digest. Choose a folder to generate a *Zetova v1 folder digest* and export its manifest.
- **Verify a known digest:** Paste an expected 64-character hexadecimal value, choose the matching file or folder type, and select Verify. MATCH green means the two digest strings agree; MISMATCH means they differ. Differing hexadecimal characters are highlighted — cryptographic avalanche effects mean these characters do **not** identify altered file byte locations.
- **Compare manifest and folder:** Choose an exported JSON manifest and its corresponding current directory. Reports missing, extra and changed paths (including empty directories).
- **Compare two folders:** Hash both independently and compare their deterministic records. No files are modified.

The folder manifest's exact format identifier is **zetova-folder-manifest-v1**. Its folder digest is SHA-256 of canonical UTF-8 JSON with keys sorted, no extra spaces, and entries sorted by relative forward-slash path (case-sensitive). Records include file size and SHA-256, plus directory entries for empty directories. It does not include the absolute location, timestamps or permissions. Store exported manifests **outside** the folder they describe to avoid adding a file to the next digest. Other programs may use different folder hash conventions. The actual file digest is standard SHA-256 and matches other standard implementations. The result is only as trustworthy as the expected digest/manifest source.

Drop populates a path only, never moves the item. Hash reading is local, streamed in 4 MiB chunks, cancellable, and refuses unreadable items, symbolic links, junctions, or other reparse entries. Close programs that are modifying your files before hashing. File hashes verify normal file content only; they do not establish authenticity, malware safety or trust in an unknown publisher.

## Verification

Windows native tests covered the standard SHA-256 abc vector, read-only cancellation, stable folder digests, empty directories, export/no overwrite, missing/extra/changed comparisons, junction and .lnk creation, hard-link identity, symlink permission handling, and safe verified folder relocation with an original backup and recovery journal. The graphical app smoke test covered drag-drop initialization, tool and step navigation, the integrity forms, and theme switching. Successful Windows symbolic-link creation requires the relevant privilege; it was not available in the test account. macOS and Linux platform test evidence is recorded separately. New adversarial regressions cover exact path spelling, same-size late edits, native no-replace commit and rollback, and extra data streams/attributes refusal.

Portable binaries are free to use under the release terms. The original project source is private. No online accounts, AI models or hidden credentials are embedded.
