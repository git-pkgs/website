---
title: "git-pkgs licenses"
description: "Show license information for dependencies"
weight: 10
---

Show license information for dependencies

Retrieve license information for all dependencies in the project.
Licenses are normalized to SPDX identifiers when possible.

```
git-pkgs licenses [flags]
```

### Options

```
      --allow strings               Only allow these licenses (exit 1 on violation)
  -b, --branch string               Branch to query (default: current branch)
  -c, --commit string               Check licenses at specific commit (default: HEAD)
      --copyleft[=true|false]       Flag copyleft licenses (GPL, AGPL)
      --deny strings                Deny these licenses (exit 1 if found)
      --dependencies string         Dependencies to include: direct, indirect, all (default "direct")
      --drift[=true|false]          Detect dependencies whose license changed between installed and latest versions
  -e, --ecosystem string            Filter by ecosystem
  -f, --format string               Output format: text, json, csv (default "text")
      --group[=true|false]          Group output by license
  -h, --help[=true|false]           help for licenses
      --license-text[=true|false]   Include license and notice text from package artifacts in JSON output
      --offline[=true|false]        Use cached metadata without making network requests
      --permissive[=true|false]     Flag non-permissive licenses
      --unknown[=true|false]        Flag packages with unknown licenses
```

### Options inherited from parent commands

```
      --color string                      When to colorize output: auto, always, never (default "auto")
      --include-submodules[=true|false]   Include git submodules when scanning for manifests
  -p, --pager[=true|false]                Use pager for output
  -q, --quiet[=true|false]                Suppress non-essential output
```
