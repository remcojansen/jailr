# TODO

## Auto-mount Git metadata for linked worktrees

**Status:** proposed, not implemented.

### Problem

A linked Git worktree is not self-contained. Its `.git` entry is a file that
points to administrative metadata in the original repository, for example:

```text
gitdir: /path/to/main-repo/.git/worktrees/my-worktree
```

Git needs both of these locations:

- The worktree's per-worktree metadata: `HEAD`, `index`, `commondir`, and
  related files under `.git/worktrees/<name>`.
- The original repository's common Git directory: `objects`, `refs`, `config`,
  `packed-refs`, and related files, usually at `<main-repo>/.git`.

When jailr mounts only the linked worktree, the absolute `gitdir` pointer in
its `.git` file resolves to a path that does not exist inside the container.
Git commands then fail with errors such as:

```text
fatal: not a git repository: /path/to/main-repo/.git/worktrees/my-worktree
```

This was observed in a Herdr/launched jailr container with only the worktree
mounted. Hunk still worked because its daemon runs on the host, where both
locations are accessible. GitHub authentication is independent of the
repository mounts and also continued to work.

### Proposed behavior

Let jailr detect and mount the required Git administrative directories on the
host before creating the container:

1. Use host-side Git discovery rather than parsing `.git` files manually:

   ```sh
   git -C "$project" rev-parse --path-format=absolute --git-dir --git-common-dir
   ```

2. If the required administrative directories are not already covered by a
   project mount, add them as additional mounts.
3. Preserve the same absolute path on the host and in the container. This
   keeps `.git`, `gitdir`, and `commondir` links valid and avoids requiring
   `git worktree repair`.
4. For a typical linked worktree, mounting the common directory (usually
   `<main-repo>/.git`) should also cover the per-worktree directory beneath
   `.git/worktrees/<name>`.
5. Do **not** mount the original repository's entire working tree. Only its
   Git administrative directory is needed; mounting the whole checkout would
   expose unrelated source files.

Start with the primary project mount. Support for additional mounts and for
projects mounted from a subdirectory of a repository can be considered
separately.

### Permission and security considerations

The common Git directory is shared by all worktrees and branches. It can
contain the repository's full history and configuration, not just metadata for
the primary project.

- Read-only metadata is suitable for inspection commands such as `status`,
  `diff`, `log`, and review, although some commands may attempt optional index
  writes.
- Commits, fetches, and other mutating operations require write access.
- Read-write access to the common directory can affect every linked worktree,
  not only the container's primary project.
- Project-controlled Git metadata can point outside the project. Canonicalize
  and validate discovered paths before automatically mounting them, especially
  if write access is granted.

Recommended usability policy: mirror the primary project's mount mode
(read-write project → read-write Git metadata; read-only project → read-only
Git metadata), show the automatic mounts in the startup summary, and provide
an opt-out. The stricter alternative is read-only by default with an explicit
opt-in such as `--git-metadata-rw` for mutating operations. The final policy
and flag names remain open for implementation.

### Implementation and test checklist

- Detect normal repositories without adding redundant mounts.
- Detect linked worktrees and mount their common/per-worktree metadata.
- Preserve host paths containing spaces and relative Git indirection.
- Reject or safely handle missing, invalid, or suspicious Git directory paths.
- Verify read-only inspection and read-write commit/fetch behavior according
  to the chosen policy.
- Verify the opt-out and startup-summary output.
- Cover failure diagnostics when the original repository is unavailable.
- Update `bin/jailr` help and `README.md` with the behavior and security
  implications.
