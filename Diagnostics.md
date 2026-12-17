# Diagnostics

Start with `/ma validate`, then `/ma preview <species>`. Record the file, line, severity and message. Resolve the first broken reference before chasing downstream failures. Validation sees disk content; `/ma inspect` sees a live animal.

| Diagnostic | Check first |
|---|---|
| `MA-CFG-002`, `MA-CFG-003` | Compare the declared ID, relative path, namespace and expected content folder. |
| `MA-CFG-012`, `MA-CFG-022` | Trace unused parameters to their consumers; supply missing keys after template merging. |
| `MA-CFG-023` | Check whether the gene accepts a mean in this layer. |
| `MA-CFG-030`, `MA-CFG-031` | Check plugin startup, optional dependencies and seasonal configuration. |
| `MA-BHV-010`, `MA-BHV-011` | Check the target or action against `/ma docs export`. |
| `MA-BHV-012` | Compare the requested animation with the active model's clips. |
| `MA-BHV-020` | Break a cycle of immediate transitions; require a real wait or event. |
| `MA-BHV-030`, `MA-BHV-031` | Trace incoming and outgoing edges from the initial state. Check intended terminal states. |
| `MA-BHV-040` | Select a concrete state instead of an abstract definition. |
| `MA-COS-001`, `MA-COS-010`, `MA-COS-011`, `MA-COS-020` | Check render configuration and compare bone tags across stages, equipment and skins. |

## The animal stands still

1. Confirm the body is loaded and `/ma inspect` resolves it. Check `/ma time` and `/ma debug lod` before changing behavior.
2. Compare `/ma behavior graph <species>` with active paths and scores. Enable `/ma behavior trace on` while pointing at the animal. Reproduce once and use `/ma behavior trace off` on the same target.
3. If a goal fails, check radius, target tags, reachable blocks and station contents. If the goal succeeds but the pose never changes, check [animation roles](Models).
4. On a test server only, use `/ma behavior emit petted` to isolate event handling from interaction handling. A forced state does not prove that its normal entry condition is true.

## Reporting a problem

Include Paper, Java, MAnimals, BetterModel and relevant bridge versions, a minimal YAML example, diagnostics and the shortest reproduction. Remove database credentials and player identifiers. For timing issues include player distance, loaded population and the observed LOD counts.

---

[← Performance and scheduling](Region-Scheduling) · [Home](Home) · [FAQ →](FAQ)
