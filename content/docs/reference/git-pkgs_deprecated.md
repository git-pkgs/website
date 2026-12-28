---
title: "git-pkgs deprecated"
description: "Find deprecated or withdrawn dependency versions"
weight: 10
---

Find deprecated or withdrawn dependency versions

Check installed dependency versions against registries and report deprecated, yanked, or retracted versions.

```
git-pkgs deprecated [flags]
```

### Options

```
  -b, --branch string       Branch to query (default: current branch)
  -c, --commit string       Check dependencies at specific commit (default: HEAD)
  -e, --ecosystem string    Filter by ecosystem
  -f, --format string       Output format: text, json (default "text")
  -h, --help[=true|false]   help for deprecated
```

### Options inherited from parent commands

```
      --color string                      When to colorize output: auto, always, never (default "auto")
      --include-submodules[=true|false]   Include git submodules when scanning for manifests
  -p, --pager[=true|false]                Use pager for output
  -q, --quiet[=true|false]                Suppress non-essential output
```
