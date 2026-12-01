# Documentation contribution guidelines

This repository contains the public reciTAL documentation published with GitBook. Apply these rules to every documentation change.

## Editorial principles

- Write for people first and make the same content reliable for AI/agent retrieval. Prioritize accuracy, usefulness, clarity, and ease of reading. Make documentation engaging through relevant information, practical examples, and meaningful explanations, not artificial storytelling or marketing language.
- Start from the reader's goal. Explain what they can accomplish, why it matters when useful, and how to proceed. Lead with the information that matters most to them.

## Writing and content structure

- Match the level of detail to the intended audience and purpose of the page: a quick-start guide, a task-based guide, a conceptual explanation, an API reference, and a changelog serve different needs. Be complete for that purpose, not exhaustive by default.
- Follow the existing page language—currently French for customer documentation—unless the issue explicitly requests otherwise. Use a natural, direct, professional tone, concrete language, active voice, and short paragraphs where appropriate. Avoid filler, repetitive introductions, unnecessary caveats, artificial enthusiasm, and unsupported benefit claims.
- Use stable terminology, preserve exact UI labels and API identifiers, and define unavoidable product-specific or internal terms on first use. Use realistic examples when they help readers understand or apply a feature.
- Make content easy to scan with descriptive headings, meaningful link text, and sections that remain understandable when retrieved independently. Provide only the context needed for each section; avoid repetition that disrupts the reading flow. Maintain canonical explanations and link to them when helpful, without making readers follow unnecessary links to complete a task.

## Product accuracy and verification

- Describe the verified current product behavior. Use the confirmed production release as the authority for current guides; for documentation prepared for an upcoming release, verify against the designated release target and do not publish it as current before deployment is confirmed. Do not infer released behavior from unreleased code or screenshots.
- Use the GitHub issue to define scope and acceptance criteria, not as factual authority. Verify its product assumptions and flag conflicts with confirmed behavior. Verify links, commands, examples, API names, prerequisites, expected outcomes, and product behavior against authoritative sources. Do not guess.
- Verify broadly, but publish selectively. Describe customer-observable capabilities and tasks, including information needed to understand, use, or troubleshoot the product. Keep internal investigation details out of customer documentation unless they are relevant to the reader; retain evidence and uncertainties in the issue or PR.
- Assume all reciTAL products are available for the purposes of customer documentation, except Search. Do not qualify ordinary features with statements such as “when Extract is available” or describe internal activation, entitlement, packaging, or role mechanics unless genuinely necessary for the reader. For Search, document verified availability restrictions only where relevant. Preserve actual permissions, setup requirements, and functional limitations that affect the customer's task or explain why a capability is unavailable.
- Do not add generic instructions to check the installed version or narrate differences with older releases in current user guides. When a new feature warrants an introduction-version indicator, use a concise, factual availability note only when its version is verified; follow the approved formatting convention, if any. Do not invent a first patch from the version used for verification. Keep historical changes in changelogs and retain genuine version-dependent technical requirements when they are necessary for the task.

## Changelogs

- Write changelogs from the customer's perspective, not as a transcription of commits or engineering tickets. Start with a brief summary of the most meaningful changes, followed by compatibility impacts and required customer actions, then customer-facing changes and optional advanced technical/API details.
- Explain new capabilities through concrete use cases when useful. Prioritize changes that affect real customer tasks and integrations. Distinguish breaking changes, required adaptations, compatible additions, and internal changes; do not imply that every technical change affects customers.
- Keep relevant technical details accessible without overwhelming the main reading experience. Preserve all relevant breaking changes and migration requirements, regardless of their prominence. Retain the exhaustive technical investigation and reasons for exclusions in the issue or PR rather than reproducing it in the public changelog.

## Documentation maintenance

- Preserve explicit issue requirements and keep changes scoped to the issue; make broader edits only when required for correctness or consistency.
- Preserve GitBook-compatible Markdown, frontmatter, directives, and asset references. When changing headings or page paths, update `SUMMARY.md`, incoming links, and fragment identifiers; preserve existing public URLs where practical.
- Check surrounding and linked pages when changing terminology, concepts, links, or navigation so the documentation remains consistent.

## Final review

Before delivery, perform both a technical and an editorial review. Read the resulting documentation from the perspective of its intended audience:

- Is the information accurate and sufficient for the task?
- Is it relevant to the reader's goal?
- Can the reader quickly find and understand what matters?
- Are the examples useful and realistic?
- Can anything be removed or simplified without losing important information?

Review the rendered structure where practical. Confirm that the change is concise, accurate, discoverable, and complete for the issue. Successful technical checks do not establish editorial quality.

## Git workflow for agents

### Synchronize feature and PR branches by rebasing

- Before creating or synchronizing a branch, verify the remote head and the PR's actual base branch. For stacked PRs, use the immediate parent branch, not automatically `main`; preserve the parent-relative diff.
- Work on a feature branch, never directly on `main`. Fetch with `git fetch origin`, then synchronize with `git rebase origin/<actual-base>`. When a stacked PR needs an explicit `git rebase --onto` to preserve its focused diff, identify the old parent boundary and new base before proceeding.
- Never refresh a feature branch with `git merge main`, `git merge origin/main`, `git merge --no-commit origin/main`, a merge-producing `git pull`, or an automatic update-branch operation that creates a merge commit. If rebase conflicts occur, resolve them or stop and report the blocker; do not substitute a merge.
- Rebasing a published branch rewrites history. Before pushing rewritten commits, verify the remote repository, branch, and expected remote head, and obtain explicit authorization for that history rewrite. Use `--force-with-lease`, never plain `--force`; if the lease fails, stop and inspect the remote changes rather than overriding them. Never rewrite `main`.

### Integrate approved PRs into main with merge commits

Merge commits (`--no-ff`) are reserved for final integration of an approved PR into `main`, with explicit merge authorization. They are not a way to synchronize a working branch. Opening or updating a PR does not authorize merging it.

### Verify branch history and scope before delivery

After fetching, substitute the verified actual base branch for `<actual-base>`:

```bash
git merge-base --is-ancestor origin/<actual-base> HEAD
git rev-list --merges origin/<actual-base>..HEAD
git diff --check origin/<actual-base>...HEAD
git diff --name-status origin/<actual-base>...HEAD
git diff origin/<actual-base>...HEAD
git rev-parse HEAD origin/<actual-base>
```

The ancestry check must succeed, the merge list must be empty, and the whitespace check must pass. Review the changed files and full diff for issue scope; for stacked PRs, review only the immediate-parent-relative changes. Report validation results and the exact head and base commit IDs used.
