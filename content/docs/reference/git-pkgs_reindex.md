---
title: "git-pkgs reindex"
description: "Update database with new commits"
weight: 10
---

Update database with new commits

Incrementally update the git-pkgs database with commits since
the last analysis. Use this after pulling new changes.

When no branch is specified, all tracked branches are updated.

```
git-pkgs reindex [flags]
```

### Options

```
  -b, --branch string       Branch to reindex (default: all tracked branches)
  -h, --help[=true|false]   help for reindex
```

### Options inherited from parent commands

```
      --color string                      When to colorize output: auto, always, never (default "auto")
      --include-submodules[=true|false]   Include git submodules when scanning for manifests
  -p, --pager[=true|false]                Use pager for output
  -q, --quiet[=true|false]                Suppress non-essential output
```
