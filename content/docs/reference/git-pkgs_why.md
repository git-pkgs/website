---
title: "git-pkgs why"
description: "Show why a dependency was added"
weight: 10
---

Show why a dependency was added

Show the commit that first added a dependency, including the author and commit message.

```
git-pkgs why <package> [flags]
```

### Options

```
  -e, --ecosystem string    Filter by ecosystem
  -f, --format string       Output format: text, json (default "text")
  -h, --help[=true|false]   help for why
```

### Options inherited from parent commands

```
      --color string                      When to colorize output: auto, always, never (default "auto")
      --include-submodules[=true|false]   Include git submodules when scanning for manifests
  -p, --pager[=true|false]                Use pager for output
  -q, --quiet[=true|false]                Suppress non-essential output
```
