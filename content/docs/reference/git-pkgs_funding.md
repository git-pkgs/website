---
title: "git-pkgs funding"
description: "Show dependency funding information"
weight: 10
---

Show dependency funding information

Check package metadata for funding links and show dependencies that have or need funding information.

```
git-pkgs funding [flags]
```

### Options

```
  -b, --branch string          Branch to query (default: current branch)
  -c, --commit string          Check dependencies at specific commit (default: HEAD)
  -e, --ecosystem string       Filter by ecosystem
  -f, --format string          Output format: text, json (default "text")
  -h, --help[=true|false]      help for funding
      --lockfile string        Read dependencies from a local lockfile instead of the repository
      --missing[=true|false]   Show dependencies without funding links
```

### Options inherited from parent commands

```
      --color string                      When to colorize output: auto, always, never (default "auto")
      --include-submodules[=true|false]   Include git submodules when scanning for manifests
  -p, --pager[=true|false]                Use pager for output
  -q, --quiet[=true|false]                Suppress non-essential output
```
