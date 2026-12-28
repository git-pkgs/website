---
title: "git-pkgs hooks"
description: "Manage git hooks for automatic updates"
weight: 10
---

Manage git hooks for automatic updates

Install or uninstall git hooks that automatically update the
dependency database after commits and merges.

```
git-pkgs hooks [flags]
```

### Options

```
  -h, --help[=true|false]        help for hooks
      --install[=true|false]     Install hooks
      --uninstall[=true|false]   Uninstall hooks
```

### Options inherited from parent commands

```
      --color string                      When to colorize output: auto, always, never (default "auto")
      --include-submodules[=true|false]   Include git submodules when scanning for manifests
  -p, --pager[=true|false]                Use pager for output
  -q, --quiet[=true|false]                Suppress non-essential output
```
