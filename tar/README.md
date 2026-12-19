# tar — Verified POSIX USTAR Archive Reader & Writer

Pure-Rattle, `#![total]`, zero-panic POSIX USTAR `.tar` archive builder and safe extractor. Rejects absolute paths, `..` / `.` traversal components, backslashes, NUL bytes, bad header checksums, and non-regular/non-directory entry types (symlinks, hardlinks, devices).
