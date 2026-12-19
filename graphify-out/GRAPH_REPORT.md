# Graph Report - omarchy-which-key  (2026-12-19)

## Corpus Check
- cluster-only mode — file stats not available

## Summary
- 105 nodes · 115 edges · 13 communities (8 shown, 5 thin omitted)
- Extraction: 99% EXTRACTED · 1% INFERRED · 0% AMBIGUOUS · INFERRED: 1 edges (avg confidence: 0.85)
- Token cost: 22,052 input · 184 output

## Graph Freshness
- Built from commit: `fba0cdb4`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- JS Model Test Harness
- Which-Key Row Model
- Plugin Manifest
- Install and Uninstall Tests
- Compound Modmap Install Tests
- Bar Widget Metadata
- Lifecycle Test Environment
- Bindings Script Tests
- Settings Script Tests
- Settings Normalization and Mask
- Source Tests

## God Nodes (most connected - your core abstractions)
1. `buildRows()` - 7 edges
2. `test_install.sh script` - 6 edges
3. `barWidget` - 6 edges
4. `test_settings_script.sh script` - 4 edges
5. `load()` - 3 edges
6. `normalize()` - 3 edges
7. `entryPoints` - 3 edges
8. `test_install_compound_modmap.sh script` - 3 edges
9. `chunkRows()` - 2 edges
10. `compareRows()` - 2 edges

## Surprising Connections (you probably didn't know these)
- `test_install.sh script` --calls--> `install-bindings script`  [EXTRACTED]
  tests/test_install.sh → scripts/install-bindings  _Bridges community 3 → community 4_

## Import Cycles
- None detected.

## Communities (13 total, 5 thin omitted)

### Community 0 - "JS Model Test Harness"
Cohesion: 0.10
Nodes (16): fs, load(), path, ROOT, vm, alt, assert, bindings (+8 more)

### Community 1 - "Which-Key Row Model"
Cohesion: 0.22
Nodes (9): buildRows(), chunkRows(), compareRows(), isRecord(), isSpecialKey(), keyLabel(), modifierTitle(), specialRank() (+1 more)

### Community 2 - "Plugin Manifest"
Cohesion: 0.15
Nodes (12): author, description, entryPoints, barWidget, overlay, id, keepLoaded, kinds (+4 more)

### Community 3 - "Install and Uninstall Tests"
Cohesion: 0.22
Nodes (3): assert_equal(), assert_file_contains(), test_install.sh script

### Community 5 - "Bar Widget Metadata"
Cohesion: 0.33
Nodes (6): barWidget, allowMultiple, category, defaultSection, description, displayName

### Community 6 - "Lifecycle Test Environment"
Cohesion: 0.33
Nodes (5): HOME, OMARCHY_WHICH_KEY_LIFECYCLE_LOG, OMARCHY_WHICH_KEY_TEST_PLUGIN_DIR, PATH, test_lifecycle.sh script

### Community 9 - "Settings Script Tests"
Cohesion: 0.70
Nodes (4): assert_equal(), fail(), read_settings(), test_settings_script.sh script

### Community 10 - "Settings Normalization and Mask"
Cohesion: 0.60
Nodes (3): maskEnabled(), normalize(), toggleMask()

## Knowledge Gaps
- **4 isolated node(s):** `HOME`, `OMARCHY_WHICH_KEY_LIFECYCLE_LOG`, `OMARCHY_WHICH_KEY_TEST_PLUGIN_DIR`, `PATH`
  These have ≤1 connection - possible missing edges. (Counts symbols only; 55 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **5 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `test_install.sh script` connect `Install and Uninstall Tests` to `Compound Modmap Install Tests`?**
  _High betweenness centrality (0.021) - this node is a cross-community bridge._
- **What connects `HOME`, `OMARCHY_WHICH_KEY_LIFECYCLE_LOG`, `OMARCHY_WHICH_KEY_TEST_PLUGIN_DIR` to the rest of the system?**
  _4 weakly-connected nodes found - possible missing edges._
- **Should `JS Model Test Harness` be split into smaller, more focused modules?**
  _Cohesion score 0.09881422924901186 - nodes in this community are weakly interconnected._
- **Why does `barWidget` connect `Bar Widget Metadata` to `Plugin Manifest`?**
  _High betweenness centrality (0.014) - this node is a cross-community bridge._