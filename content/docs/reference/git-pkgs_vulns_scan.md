---
title: "git-pkgs vulns scan"
description: "Scan dependencies for vulnerabilities"
weight: 10
---

Scan dependencies for vulnerabilities

Check all dependencies against the OSV database for known vulnerabilities.
Results are grouped by severity.

By default, syncs vulnerability data from OSV before scanning. The sync uses a
24-hour cache so repeated scans won't re-fetch everything.
Use --live to query OSV directly for each dependency version.
Use --no-sync to skip the sync and use only previously cached data.
Use --lockfile to scan a local lockfile directly, without git history or the
index. It always queries OSV live.
Use --fail-on to exit with status 1 for findings at or above a severity threshold.
The report is written before exiting; --severity only filters the report.

```
git-pkgs vulns scan [flags]
```

### Options

```
  -b, --branch string          Branch to query (default: current branch)
  -c, --commit string          Scan dependencies at specific commit (default: HEAD)
  -e, --ecosystem string       Filter by ecosystem
      --fail-on string         Fail for findings at or above: critical, high, medium, low
  -f, --format string          Output format: text, json, sarif (default "text")
  -h, --help[=true|false]      help for scan
      --live[=true|false]      Query OSV directly instead of using cached data
      --lockfile string        Read dependencies from a local lockfile instead of the repository
      --no-sync[=true|false]   Skip auto-sync and use only cached vulnerability data
  -s, --severity string        Minimum severity to report: critical, high, medium, low
```

### Options inherited from parent commands

```
      --color string                      When to colorize output: auto, always, never (default "auto")
      --include-submodules[=true|false]   Include git submodules when scanning for manifests
  -p, --pager[=true|false]                Use pager for output
  -q, --quiet[=true|false]                Suppress non-essential output
```
