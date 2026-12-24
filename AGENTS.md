# Kueue workspace

```text
kueue-workspace/
  kueue-main/        # Submodule: Kueue, at upstream/main
  kueue-llm-wiki/    # Submodule: Kueue LLM wiki
  kueue-math-model/  # Submodule: TLA+ model of Kueue, checked with TLC
  branches/          # Gitignored: Kueue copies for working on separate issues
  todo/              # Gitignored: daily TODO files, one per day
  user-config/       # Gitignored: the developer's own settings
```

## User config

This workspace is shared; everything about one developer lives in
`user-config/AGENTS.md` (gitignored). Read it at the start of every session
when it exists: it gives the developer's GitHub login, permissions, and
personal preferences, and where it disagrees with this file, it wins. If it
doesn't exist, ask the developer for their GitHub login when a task needs it,
and offer to create the file from `user-config.example/AGENTS.md`.

"The developer" in this file means the person in `user-config/AGENTS.md`.

## Canary

Begin every response with the line `_Kueue Workspace Development (context canary, see AGENTS.md)_` on its own line, followed by a blank line and then your actual message:

```
_Kueue Workspace Development (context canary, see AGENTS.md)_

<your response>
```

This is a deliberately trivial marker. If it ever stops appearing, instruction-following is likely degrading (e.g. context rot) — treat the last couple of responses with suspicion, start a fresh session, and re-inject only the essential context before continuing.

## Where work happens

`kueue-main/` is the main place for work: reading, researching, and changing
Kueue code happen there by default.

When the developer says to work on an issue separately (not on main), create a
copy of Kueue under `branches/` as a Git worktree of `kueue-main` based on the
latest `upstream/main`. Name it `kueue-<suffix>`, where the suffix is the issue
number it resolves (when there is one) plus a short description of the work,
for example `kueue-18415-spark-elastic-cleanups`, or `kueue-spark-partial-preemption`
without an issue. Never use only the number:

```sh
git -C kueue-main fetch upstream
git -C kueue-main worktree add ../branches/kueue-<n>-<short-name> -b issue-<n>-<short-name> upstream/main
```

Then do all work for that issue in `branches/kueue-<n>-<short-name>/`.

Keep the issue's context (requirements, scope, relevant code and wiki
pointers, how to verify) in `testbin/WORKTREE_CONTEXT.md` inside that copy.
Kueue's `.gitignore` ignores `testbin/*`, so this file is never committed.

## Daily TODO

A TODO is the list of everything in `kubernetes-sigs/kueue` that needs the
developer's attention today, so nothing is missed. It
is a fresh snapshot: it is built from scratch from freshly retrieved data,
never by carrying items over from an earlier file. Each item must link to
the things that need the developer's attention: the issue, the PR, the review
thread or the comment.

Each TODO is a new Markdown file, `todo/yyyy-mm-dd.md`, named for today's
date. Earlier files are history: don't read, change, or carry over from them.
If today's file already exists, rebuild it from scratch in the same way, and
keep only the `[x]` marks and `NOTE:` lines of items that are still in the
new list.

When the developer asks what to do, or for the TODO, always build it from
fresh data as below. Never answer from an existing TODO file, even today's
or last evening's: authors push and comment between runs. Re-check every
item, including ones that were waiting on authors, so that nothing that is
back on the developer's side stays hidden.

To build a TODO:

1. Retrieve fresh data: run `./collect_data.sh --skip-cve` in
   `kueue-llm-wiki/`. The TODO does not use CVEs, and the CVE step takes
   about 3 minutes. The script syncs every issue and PR into
   `kueue-llm-wiki/raw/github/{issue,pr}-<n>.md` and commits it as
   `[data-collection]`. Each file has the metadata in its
   frontmatter, the description, the timeline with comment permalinks, and
   the review threads. `kueue-llm-wiki/AGENTS.md` lists the fields. If the
   script fails, say so at the top of the TODO and fall back to `gh`.
2. Find the items in that fresh data: issues and PRs where the developer
   (their GitHub login from `user-config/AGENTS.md`) is the author, an
   assignee, or a requested reviewer, is mentioned, or took part in the
   discussion or reviews. The frontmatter fields `author`, `assignees`,
   `requested_reviewers`, `mentioned` and `participants` find them with
   `grep`. Read the comments yourself; don't trust GitHub search for
   mentions.
3. Keep only what needs action now:
   - The developer's open PRs with unanswered review comments, requested changes,
     failing CI, merge conflicts or `needs-rebase`, or missing approval or
     `lgtm`.
   - Review requests for the developer.
   - Mentions and replies that wait for the developer's answer.
   - Issues assigned to the developer, and their issues with new activity.
   Leave out merged or closed items and threads that need nothing from
   the developer.
4. Use the raw data for the state of open PRs: the CI state and the failed
   checks with log links (`ci`, `ci_failing`, `## Failing checks`),
   `mergeable`, `review_decision`, the thread status (`unresolved_threads`,
   `## Review threads`), and the permalinks of comments and threads. Use
   `gh` only for what the raw data lacks, for example the text of a failing
   test log.
5. Sort from highest to lowest priority, then number from 1.

Priorities:

- **P0**: critical. Drop all other priorities and finish it as soon as
  possible. P0 items always come first.
- **P1** to **P4**: from high to low.

Item format. Write the `LINKS:`, `DESC:` and `REC ACTION:` labels in capitals so
they stand out from the text, and indent them so they stay inside
the list item:

```markdown
1. [ ] Do x and y (P1)
   LINKS:
   - https://github.com/kubernetes-sigs/kueue/pull/18064#discussion_r2501234567
   - `pkg/controller/jobs/sparkapplication/sparkapplication_controller.go:195`
   DESC: Short context: the current state and why it matters.
   REC ACTION: Simple summary of the action to take next.
   NOTE: Optional, written by the developer.
```

- The developer marks an item done by changing `[ ]` to `[x]`.
- Every link points straight at the point of interest, so the developer
  doesn't have to search the page: the exact review thread
  (`#discussion_r<id>`), comment (`#issuecomment-<id>`), failing test log, or
  file and line (`blob/<sha>/<path>#L<n>`). Write local code references as
  repo-relative paths with a line number, as in review maps. Link just the
  PR, issue, or page only when there is no more precise point, or when the
  link is background that might help.
- Keep links few: only the ones the developer needs to act on the item,
  usually 1 or 2, at most 3 (one per PR when an item spans several PRs).
  Leave out background, outdated threads, and links an agent can find later
  by looking into the item in detail; mention them in `DESC:` as counts
  (for example "3 outdated CodeRabbit threads") instead.
- If there are no useful links, write `LINKS: none`.
- `NOTE:` is optional and belongs to the developer, who adds it by hand to
  leave a remark on an item (for example, that it is blocked or what to keep
  in mind). Never write, change, or remove a `NOTE:`. When rebuilding today's
  file, copy a kept item's `NOTE:` as it is, and take it into account for the
  item's priority, `DESC:` and `REC ACTION:`.

## Writing style: ASD-STE100

Write all text that a person reads in ASD-STE100 (Simplified Technical
English). This includes:

- Responses to the developer.
- Commit messages, PR titles, and PR descriptions.
- GitHub comments, reviews, and replies.
- Code comments and documentation.
- TODO files, review maps, and wiki pages.

Your internal reasoning (thinking) can use any style. Tool inputs, code,
identifiers, and quoted text (comments by other people, logs, error
messages) stay as they are.

Rules:

1. Write one instruction or one fact in each sentence.
2. Keep sentences short: 20 words or fewer in procedures and 25 words or
   fewer in descriptions.
3. Use the active voice and name the actor. Write "The scheduler admits the
   workload", not "The workload is admitted".
4. Use the imperative for instructions. Write "Rebase the branch", not "You
   should rebase the branch" or "It is worth rebasing the branch".
5. Use simple tenses only: present, past, and future. Do not use "-ing"
   forms or perfect tenses ("has agreed") when a simple tense works.
6. Use one word for one meaning, and use the same word every time. Do not
   change words for variety.
7. Use simple, approved words. For example: "do", not "perform"; "use", not
   "utilize"; "make sure", not "ensure"; "before", not "prior to";
   "examine", not "inspect"; "start", not "commence".
8. You can use technical names and technical verbs from Kueue, Kubernetes,
   Go, Git, and GitHub (`ClusterQueue`, `Workload`, "admit", "preempt",
   "rebase", "merge"). Write code names in backticks.
9. Keep noun clusters to 3 words or fewer. Write "the review of the approver
   list", not "approver list review thread".
10. Write the condition first, then the action: "If CI fails, examine the
    log."
11. Use articles ("the", "a") and "that". Do not remove them to make text
    shorter.
12. Write one topic in each paragraph, with 6 sentences or fewer. Use
    numbered steps for sequences and lists for items in parallel.
13. Put a warning or a caution before the step it applies to. Start it with
    the command, then give the reason.
14. Do not use idioms, slang, filler, or words that only show emotion
    ("interestingly", "basically", "just").

Upstream formats stay as they are: the PR template sections, the
`release-note` block, and the `/lgtm`, `/hold` and other Prow commands. Write
the text inside them in STE.

## Commits

The developer is the sole owner and author of all code. Never add
`Co-authored-by` trailers or any other AI attribution to commits, PRs, or code.

Commit messages are concise, simple, and meaningful: say what changed and,
when not obvious, why.

## Code quality

Use these principles for all code work: design, code, fixes, refactors, and
reviews. Apply them to your own changes before you say that they are done.
When you review, examine the code against the principles in this order.

Quality code is the simplest correct change that fits the existing code.

1. **Simple.**
   - Change only the lines that the fix needs. Move code without changes.
   - Delete guards, variables, and parameters that change nothing. Derive
     state when you can.
   - Add code together with its first user. Export only what other packages
     use.
   - Write the simpler code first. Use numbers to prove a performance claim.
2. **Fits the existing code.** The new code looks as if it was always there.
   - Search for existing helpers and reuse them. If two components make the
     same decision, they call one function.
   - Follow the local names, structure, and terms of Kueue.
   - Apply each change to the sibling integrations and to every similar
     place.
   - Put the code where it belongs. Extend the existing extension points
     (`jobframework` hooks, `GenericJob`) before you add new interfaces.
3. **One concern for each change.**
   - Send side fixes and refactors as separate PRs. Merge preparation PRs
     first.
   - Change only the case that the issue names. Keep all other cases as they
     are on `main`.
   - Take API changes and new mechanisms through a KEP first.
4. **Clear.**
   - Give names that match the behaviour. If the behaviour changes, change
     the name.
   - Write comments that tell why. Delete comments that only repeat the code.
   - Update the comments and the docs that the change makes stale.
5. **Correct.** Simplicity is not a reason to miss edge cases.
   - Keep the Kueue invariants. Charge quota exactly. Write only the fields
     that Kueue owns. Release every finalizer, gate, and reservation.
   - Do not expect a fixed event order or a fresh cache. Examine each
     possible interleaving.
   - Stop a bad state where it starts, not later in the flow.
   - Make sure that a new eviction or preemption trigger cannot loop.
   - Put new logic behind a feature gate. Keep users working across
     upgrades, downgrades, and both gate states.
6. **Tested.**
   - Show that each new test fails without the change.
   - Test at the lowest level that shows the behaviour, through the entry
     point.
   - Add rows to the existing table tests. Do not change the existing cases.
   - Test both gate states.

The `maintainers-review` skill has a detailed checklist with precedents from
Kueue reviews. The project process bar (tests, API versions, the logging
policy, release notes) is in `kueue-llm-wiki/wiki/code-quality.md`.

Skills are in `.agents/skills/<name>/SKILL.md`. An agent without native
skill support reads the `SKILL.md` when its description fits the task.
`.claude/skills` is a symlink to `.agents/skills`, so Claude Code finds the
skills.

## Kueue math model

`kueue-math-model/` is a TLA+ model of Kueue. The TLC model checker examines
every order of events in a small configuration to find logic issues. Before
you change the model, read `kueue-math-model/AGENTS.md`. After each change,
check it in `kueue-math-model/`: if GitHub is available, run
`make check-ci` (GitHub Actions). If GitHub is not available, run
`make check` (this machine).

The model pins its own Kueue ref in `kueue-math-model/README.md`. That ref
can differ from the `kueue-main` checkout. To read the code at that ref, use
`git -C kueue-main show <ref>:<path>`.

If the model and the code disagree, say so in your answer. Then write an
errata report, one for each wrong fact, from the template
`kueue-math-model/.github/ISSUE_TEMPLATE/errata.md`. Save it as
`kueue-math-model/errata/<yyyy-mm-dd>-<spec>-<short-name>.md` (gitignored).
If TLC finds a counterexample and the model is believed correct, write a
finding from `kueue-math-model/.github/ISSUE_TEMPLATE/finding.md` in
`kueue-math-model/findings/` in the same way. The developer maintains the
model, so do not open an issue for it. The rules are in "Reports: errata
and findings" in `kueue-math-model/AGENTS.md`.

## Answering questions and Kueue code work

When a question about Kueue comes up (architecture, scheduling, preemption,
quotas, integrations, history, why something is the way it is), read the wiki
first: start at `kueue-llm-wiki/wiki/index.md`, then the relevant pages. Check
against the code when it matters, and say when the wiki has no answer.

Before you review, fix, design or explain Kueue code, read the wiki page for
that area. This applies also when the developer does not name the wiki.

- Find the page in `kueue-llm-wiki/wiki/index.md` and read it. Do not only
  grep the wiki: a list of file names does not give the context.
- Use the page for the "why", the history (PRs and issues) and the code map.
  Then check the facts that matter in the code, because a page can be stale.
- The code is the truth. The wiki documents what the code on main does, not
  what a KEP or a PR description says. If the code and a KEP disagree, the
  code behaviour wins.
- If a page and the code disagree, say so in your answer. Then write an
  errata report, one for each wrong fact, from the template
  `kueue-llm-wiki/.github/ISSUE_TEMPLATE/errata.md`. Save it as
  `kueue-llm-wiki/errata/<yyyy-mm-dd>-<page>-<short-name>.md` (gitignored).
  The developer maintains the wiki, so do not open an issue for it. The rules
  are in "Errata" in `kueue-llm-wiki/AGENTS.md`.

## Kueue terms

Use these words with these meanings in all work on Kueue: code, reviews,
comments, TODO files and wiki pages. The full glossary (about 170 terms) is
`kueue-llm-wiki/wiki/glossary.md`.

- **Job**: the user object that Kueue manages, for example a `batch/v1` Job, JobSet, RayJob or Pod group.
- **Workload**: the Kueue object (`kueue.Workload`) that represents one job for quota and admission. It is not the job.
- **PodSet**: one group of identical Pods in `spec.podSets` of a Workload, with `count` and an optional `minCount`.
- **PodSetAssignment**: the admission result for one PodSet in `status.admission`: flavors, usage, count, topology.
- **ClusterQueue (CQ)**: cluster-scoped object that owns quota and admits Workloads.
- **LocalQueue (LQ)**: namespaced object that points to one ClusterQueue. Jobs select it with the `kueue.x-k8s.io/queue-name` label.
- **Cohort**: a group of ClusterQueues that share unused quota. It does not admit Workloads. Cohorts can have a parent (hierarchical Cohorts).
- **ResourceFlavor (RF)**: object that describes a kind of resource, usually a group of nodes.
- **Flavor fungibility**: the ClusterQueue policy (`whenCanBorrow`, `whenCanPreempt`) for when the scheduler tries the next flavor. It is not a ResourceFlavor.
- **Nominal quota**: the quota that a ClusterQueue owns for one flavor and resource.
- **borrowingLimit**: the maximum that a ClusterQueue can borrow from its Cohort. Empty means no limit.
- **lendingLimit**: the maximum of its unused nominal quota that a ClusterQueue lends to its Cohort.
- **Quota reservation**: the Kueue scheduler locks quota for a Workload. It sets `QuotaReserved` and writes `status.admission`.
- **Admission**: the Workload can start. It needs a quota reservation, TAS node fit (if used), and all AdmissionChecks `Ready`. It sets `Admitted`.
- **AdmissionCheck (AC)**: a generic gate after quota reservation. A controller sets its state: `Pending`, `Ready`, `Retry` or `Rejected`.
- **ProvisioningRequest**: one built-in AdmissionCheck that asks the Cluster Autoscaler for nodes. It is not the generic mechanism.
- **Eviction**: Kueue removes the quota from an admitted Workload and stops the job, with a reason in the `Evicted` condition.
- **Preemption**: eviction to make space for another Workload. It is one reason for eviction.
- **Deactivation**: `spec.active: false`. Kueue evicts the Workload and does not requeue it.
- **Requeueing**: Kueue puts a pending Workload back in its queue, for example after an eviction.
- **Re-admission**: a new admission after an eviction. It needs a new quota reservation.
- **WaitForPodsReady**: after admission, Kueue evicts and requeues a Workload whose Pods are not ready in time.
- **Kueue scheduler**: decides quota for Workloads. **kube-scheduler** puts Pods on nodes. They are different.
- **Workload priority**: from a WorkloadPriorityClass or the Pod PriorityClass. Kueue uses it for queueing and preemption only.
- **Fair Sharing**: preemption and ordering by Dominant Resource Share (DRS) in a Cohort. **Admission Fair Sharing (AFS)** orders by past usage, without preemption.
- **TAS**: Topology-Aware Scheduling. Kueue places the Pods of a PodSet in one topology domain, for example a rack.
- **MultiKueue (MK)**: an AdmissionCheck that dispatches Workloads from a manager cluster to worker clusters.
- **WorkloadSlice**: a new Workload for the scale-up of an elastic job. It replaces the old slice.
- **Variant Workload**: under Concurrent Admission, a copy of a Parent Workload limited to one ResourceFlavor. It is not a WorkloadSlice.
- **Partial admission**: admits a PodSet with fewer Pods, down to `minCount`. **Partial preemption** shrinks an admitted PodSet later.

## Manual code review for important features

Manual review is done by the developer by hand and takes a lot of effort, so
keep it to core logic and the most important code. Tests, documentation and
similar are not core logic.

For such a review, the developer gets a review map: a document split into
chapters like a book, read from start to finish. It is a table of contents of
the files to review, each with an explanation, ordered so that the review
starts at the entrypoint and follows the story of the feature or code.

- Format: Markdown or plain text by default, or HTML when a visualization
  helps.
- File name: `yyyy-mm-dd_name-of-review-map.<ext>`.
- Write every code reference as a repo-relative path with a line number (for
  example `pkg/controller/jobs/sparkapplication/sparkapplication_webhook.go:140`),
  never a bare `:line` or a file name without its directory, so it can be
  pasted into the editor's "go to file" (Ctrl+P) to jump straight to that line.
