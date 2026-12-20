# Huggingface CLI helper scripts

Small bash helpers for working with the Hugging Face hub cache.

## hf-move

Move files out of the Hugging Face hub cache (`~/.cache/huggingface/hub`) to
their real filenames in a target directory. The HF cache stores downloads as
hash-named blobs referenced by symlinks under `snapshots/<revision>/`;
`hf-move` follows each symlink and moves the blob under its actual filename,
so you end up with plain usable files (e.g. GGUF shards) instead of an opaque
cache tree — freeing cache space on your system drive.

After moving, the snapshot symlink is replaced with a small text stub noting
where the file went, so cache listings still show the entry. Existing files in
the destination are never overwritten.

Requires bash 4+ (Linux is fine; on macOS install a newer bash via Homebrew).
The interactive listing uses the `hf` CLI (huggingface_hub >= 1.0) when
available and falls back to its own directory scan otherwise.

### Install

One-liner straight from GitHub:

```sh
curl -fsSL https://raw.githubusercontent.com/jarkko-hautakorpi/huggingface-scripts/refs/heads/main/hf-move \
  -o ~/.local/bin/hf-move && chmod +x ~/.local/bin/hf-move
```

(make sure `~/.local/bin` is on your PATH, or install to any other PATH dir)

Or clone the repo:

```sh
git clone https://github.com/jarkko-hautakorpi/huggingface-scripts
cd huggingface-scripts
chmod +x hf-move && mv hf-move ~/.local/bin/
```

### Usage

```
hf-move [-n] [-y] [-a] REPO_ID[:SUBDIR] [DEST_DIR]
```

- No arguments: prints `hf cache ls --revisions`, then interactively pick a
  repo, revision and files to move into the current directory.
- `REPO_ID`: e.g. `SomeOrg/SomeModel-GGUF`; append `:SUBDIR` to move only part
  of a revision (e.g. one quantization folder).
- `DEST_DIR`: defaults to the current directory.

Options:

```
-n, --dry-run   show what would happen, change nothing
-y, --yes       skip the confirmation prompt
-a, --all       move every file in the revision without asking
-h, --help      show help
```

Cache location is resolved like huggingface_hub itself: `HUGGINGFACE_HUB_CACHE`,
then `$HF_HOME/hub`, then `~/.cache/huggingface/hub`.

Example:

```sh
cd /path/to/put/files
hf-move SomeOrg/SomeModel-GGUF:Q4_K_XL -a -y
```

Note: after moving, that revision is no longer a complete cache snapshot. If a
library later re-references the repo id it will re-download; move the files
back and restore the symlinks to undo.

## License

MIT — see [LICENSE](LICENSE).
