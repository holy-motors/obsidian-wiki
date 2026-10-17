---
name: wiki-threadify
description: >
  Retrofit existing wiki notes into the thread model — extract reusable failure modes and moves as
  first-class nodes, wire the typed edges between them, and assemble a spined want→fail→move→new-fail
  thread page. Use when the user says "/wiki-threadify <topic>", "threadify offline RL", "convert my
  notes on X into a thread", "retrofit this into the failure/move structure", or wants an existing
  cluster of concept/reference pages restructured around failure modes. This is RETROFIT-ONLY: it
  reworks pages already in the vault. Brand-new papers get the same structure automatically at ingest
  time via the Thread Extraction Protocol (see wiki-ingest) — do not use this skill to read new sources.
---

# Wiki Threadify — Retrofit Notes into Threads

You are converting an existing cluster of wiki pages into the **thread model**: a subfield told as a chain of `want → obvious move → it fails → why → move → its new failure → …`, ordered by tension rather than dependency. Your job is to lift the reusable **failure modes** and **moves** out of flattened concept/reference pages into their own first-class nodes, wire the typed edges, and write the spined **thread** page — non-destructively, with a dry-run and explicit confirmation before any write.

Read the **Thread Model Templates**, the **Thread Extraction Protocol**, and the `defeats`/`induces`/`instance_of` edge types in `llm-wiki/SKILL.md` first. This skill applies that protocol to *existing notes* and adds the cross-paper narrative on top.

## Before You Start

1. **Resolve config** — follow the Config Resolution Protocol in `llm-wiki/SKILL.md` (walk up CWD for `.env` → `~/.obsidian-wiki/config` → prompt setup). This gives `OBSIDIAN_VAULT_PATH` and `OBSIDIAN_LINK_FORMAT` (default: `wikilink`). Then read `$OBSIDIAN_VAULT_PATH/AGENTS.md` if it exists for owner conventions.
2. Read `index.md` for the page inventory, and `hot.md` if present for active threads.
3. Use the **Retrieval Primitives** table in `llm-wiki/SKILL.md` — prefer `summary:`-field reads and section-anchored greps over full-page reads.
4. Apply `OBSIDIAN_LINK_FORMAT` to every link you write (Link Format section in `llm-wiki/SKILL.md`).
5. **Staged writes:** if `WIKI_STAGED_WRITES=true`, new/updated pages go to `_staging/<category>/` (updates as `.patch.md`); tell the user to run `/wiki-stage-commit` after.

**This skill is retrofit-only.** It never reads a source outside the vault. If the user points it at a paper that isn't ingested yet, tell them to run `wiki-ingest` first (which deposits the atoms automatically), then threadify the topic.

## Step 1: Resolve the Seed and Gather the Cluster

The user names a seed — a topic ("offline RL") or a specific page (`concepts/offline-reinforcement-learning`).

1. Find the anchor page(s) via `index.md` / title grep.
2. Gather the related cluster: pages that share the anchor's primary tags, pages the anchor links to, and pages that link to the anchor (`grep -rl "\[\[.*<anchor>.*\]\]"`). Cap at the ~15–25 most relevant.
3. Read the cluster with the cheapest sufficient primitive. You are looking for the raw material of a thread: the want, the obvious move, the failure that started the subfield, and the sequence of fixes.

## Step 2: Reconstruct the Spine

From the cluster's existing content, reconstruct the thread spine (from `llm-wiki/SKILL.md` → Thread Template):

**want → obvious move → it fails → mechanism (compression sentence) → moves (each with its new failure) → reckoning → open end.**

The single most important artifact is the **compression sentence** — the one line the whole subfield is organised around. If you can't write it from the notes, the cluster isn't a coherent thread yet; tell the user and stop.

## Step 3: Classify and Plan (no writes yet)

Run the **classification** step of the Thread Extraction Protocol over the cluster and produce a *plan*:

- **New failure-mode nodes** to create in `failure-modes/` (grep first to dedup).
- **New move nodes** to create in `moves/` (grep first to dedup), each with its `defeats` and `induces` targets.
- **Existing pages misfiled** — a `concepts/` page that is really a failure mode or a move. **Do not move it silently.** Propose it as a reclassification the user approves in the dry-run.
- **Papers to layer** — `references/` pages that get an `instance_of` edge + `threads:` pointer. **Bodies stay intact.**
- **The thread page** to write in `threads/`.

Mark every causal claim ("X was a response to Y") `^[inferred]` — these are the fragile, hallucination-prone links.

## Step 4: Dry-Run and Confirm

**Always dry-run first. Never write before explicit confirmation.** Print the plan as a structured list:

```
wiki-threadify: <topic> — Dry Run

Thread:      threads/<topic>.md  (new)
Compression: "<the one-sentence root cause>"

Create failure-modes/ (N):
  [1] failure-modes/ood-action-overestimation.md
Create moves/ (M):
  [2] moves/conservatism-penalty.md   defeats [1]  induces [3]
  [3] failure-modes/conservatism-tuning.md  (induced by [2])
  [4] moves/expectile-regression.md   defeats [1]
Layer papers (K, bodies untouched):
  [5] references/cql.md         + instance_of [1]  + threads: <topic>
Reclassify (needs approval):
  [6] concepts/distribution-shift.md → failure-modes/  (looks like a failure mode)

Apply these changes? [yes / no / select]
```

Proceed only after confirmation. If the user selects a subset, apply only those. **Never delete or merge pages** — only create, link, and (on approval) reclassify.

## Step 5: Materialize the Atoms

After confirmation, create/patch pages using the **Failure-Mode** and **Move** templates in `llm-wiki/SKILL.md`:

1. **Failure-mode nodes** in `failure-modes/` — compression sentence, mechanism, `## Appears in`, `## Defeated by`.
2. **Move nodes** in `moves/` — what it does, `## Defeats`, `## Induces` (create the induced failure-mode node if new), `## Seen in`.
3. **Typed edges** in each node's `relationships:` — `defeats`, `induces`, `defeated_by` and the paper `instance_of` edges. Apply `OBSIDIAN_LINK_FORMAT`.
4. **Layer the papers** — add the `instance_of` edge and a `threads: [[threads/<topic>]]` pointer to each `references/` page. **Do not touch the paper body.**
5. **Reclassifications** (only those approved) — move the page to the new folder, set `node_type`, and leave a note in the dry-run report.

## Step 6: Write the Thread

Create `threads/<topic>.md` (`category: thread`) following the **Thread Template** spine. Requirements:

- Open on the want; end on the open unsolved problem (the re-entry point).
- Carry the **compression sentence** verbatim near the top.
- Each move appears as `[[moves/…]]`, indexed by the failure it defeats, with its induced failure.
- Include the **`> [!warning] Verify the spine`** callout: list the causal claims the user must check against the papers' introductions.
- Threads skew `^[inferred]` — mark cross-paper causal conclusions accordingly.

## Step 7: Back-link and Update Special Files

1. **Back-links** — from each failure-mode and move node, link to the thread; from the anchor concept page(s), add a `## Related` link to the thread and to the new nodes.
2. **`index.md`** — add entries for every new page (space after `( #tag)`).
3. **`log.md`** — append:
   ```
   - [TIMESTAMP] THREADIFY topic="<topic>" failure_modes_created=N moves_created=M papers_layered=K thread=threads/<topic>.md
   ```
4. **`hot.md`** — update **Recent Activity** ("Threadified <topic>: N failure modes, M moves, thread page"), refresh **Active Threads** with the open end, bump `updated`.
5. **`manifest.json`** — record the created/updated page paths under the source pages' provenance where applicable; bump `stats.total_pages`.

## Quality Checklist

- [ ] The thread has a compression sentence, and every move carries an `induces` failure (no dead-end moves).
- [ ] Every `defeats`/`induces`/`instance_of` edge is supported by the source note — no fabricated causal links; the fragile ones are `^[inferred]` and listed in the Verify-the-spine callout.
- [ ] No failure-mode or move node duplicates an existing one (grepped before create).
- [ ] Paper bodies are untouched; papers only gained edges + a `threads:` pointer.
- [ ] No page was moved or merged without explicit user approval.
- [ ] `index.md`, `log.md`, `hot.md`, `manifest.json` updated.

## Tips

- **Failure modes are the compounding surface.** Before creating one, grep hard — if `averaging-over-modes` already exists from another thread, link it and add to its `## Appears in`. Reuse is the whole point.
- **A move with no `induces` isn't finished.** If the notes don't state the new failure, infer the most likely one and mark it `^[inferred]` — a dead-end move breaks the thread.
- **Don't over-extract.** A definitional concept that isn't a failure or a move stays a concept. Not every page in the cluster becomes an atom.

## QMD Refresh After Vault Writes

QMD is a search index, not the source of truth. If `$QMD_WIKI_COLLECTION` is empty or unset, skip. Run only after this skill has written vault markdown. If refresh fails, keep the vault changes and report QMD status separately. Use `$QMD_CLI` if set, else `qmd`:

```bash
${QMD_CLI:-qmd} update
```

If vectors are stale, run `${QMD_CLI:-qmd} embed`, then verify with `${QMD_CLI:-qmd} ls "$QMD_WIKI_COLLECTION"`. Record one of: `QMD refreshed: update + embed + verified` / `QMD refreshed: update only + verified` / `QMD skipped: QMD_WIKI_COLLECTION unset` / `QMD skipped: qmd CLI unavailable` / `QMD failed: <error>`.

## Reference

- `llm-wiki/SKILL.md` — Thread Model Templates, Thread Extraction Protocol, typed relationships (`defeats`/`induces`/`instance_of`), Config Resolution, Retrieval Primitives, Link Format, provenance markers.
- `wiki-synthesize/SKILL.md` — the cross-paper thread-assembly pass that also builds threads from accumulated atoms.
