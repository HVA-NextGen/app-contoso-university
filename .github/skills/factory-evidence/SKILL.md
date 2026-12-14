---
name: factory-evidence
description: Required format for modernization factory pull request descriptions and evidence files. Use for every pull request created in a factory repository, by any station.
---

# Factory evidence

Every factory pull request must let a reviewer answer three questions in two minutes:
*What changed? How do we know behavior is preserved? How do we undo it?*

## Pull request description

Use these headings exactly (the **Factory evidence** check looks for them):

```markdown
## Slice
Closes #<issue> · Station: <Discover | Plan | Safety net | Transform | Validate | Deploy>

## What changed
- <bullet per meaningful change>

## Evidence
- Evidence file: docs/modernization/slices/<NN>-<slug>.md   (or the discovery / plan / validation document)
- Behaviors preserved: BH-xx → <test names>
- Build and tests: `<command>` → <pass/fail>, <n> tests, <n> failures

## Security
- <secrets check, passwordless access, new dependencies>

## Rollback
<how to undo safely>
```

## Evidence file

Code-changing slices write `docs/modernization/slices/<NN>-<slug>.md` (`NN` = the
two-digit number at the start of the issue title):

1. **Slice** – issue link and one-sentence goal.
2. **Changes** – files and why.
3. **Behavior evidence** – table: `BH-xx` | test | result.
4. **Build and test output** – command and trimmed summary (no secrets, no full logs).
5. **New seams or legacy quirks** – anything a reviewer should know.
6. **Risks and rollback.**

Also add one line for the slice to the index in `docs/modernization/README.md`.

Documentation-only stations (Discover, Plan, Validate) put their output in their own
document and reference it in the **Evidence** section instead.
