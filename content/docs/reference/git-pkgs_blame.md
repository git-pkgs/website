---
title: "git-pkgs blame"
description: "Show who added each dependency"
weight: 10
---

Show who added each dependency

Show the commit and author that first added each current dependency.

```
git-pkgs blame [flags]
```

### Options

```
  -b, --branch string               Branch to query (default: first tracked branch)
  -e, --ecosystem string            Filter by ecosystem
      --exclude-bots[=true|false]   Exclude dependencies first added by bot authors
  -f, --format string               Output format: text, json (default "text")
  -h, --help[=true|false]           help for blame
```

### Options inherited from parent commands

```
      --color string                      When to colorize output: auto, always, never (default "auto")
      --include-submodules[=true|false]   Include git submodules when scanning for manifests
  -p, --pager[=true|false]                Use pager for output
  -q, --quiet[=true|false]                Suppress non-essential output
```
