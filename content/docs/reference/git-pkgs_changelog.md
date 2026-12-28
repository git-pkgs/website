---
title: "git-pkgs changelog"
description: "Show changelog entries for a package"
weight: 10
---

Show changelog entries for a package

Fetch and display changelog entries for a package between two versions.

Uses the ecosyste.ms API to locate the package's repository and changelog file,
then parses entries between the specified versions.
If --from is omitted, the version in a PURL argument or the unique installed
version at HEAD supplies the lower bound. Use --from to resolve multiple
installed versions, or --from= to request an open lower bound.

Examples:
  git-pkgs changelog lodash -e npm --from 4.17.20 --to 4.17.21
  git-pkgs changelog pkg:cargo/serde --from 1.0.0 --to 1.0.200
  git-pkgs changelog express -e npm

```
git-pkgs changelog <package> [flags]
```

### Options

```
  -e, --ecosystem string    Filter by ecosystem
  -f, --format string       Output format: text, json (default "text")
      --from string         Current/old version (defaults to PURL or installed version)
  -h, --help[=true|false]   help for changelog
  -m, --manager string      Override package manager (for ecosystem detection)
      --to string           Target/new version (defaults to latest)
```

### Options inherited from parent commands

```
      --color string                      When to colorize output: auto, always, never (default "auto")
      --include-submodules[=true|false]   Include git submodules when scanning for manifests
  -p, --pager[=true|false]                Use pager for output
  -q, --quiet[=true|false]                Suppress non-essential output
```
