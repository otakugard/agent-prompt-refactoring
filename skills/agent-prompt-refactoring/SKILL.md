---
name: agent-prompt-refactoring
description: >
  Refactor an agent prompt, system prompt, AGENTS.md, shared rule base, skill, or SOP
  without behavior drift. Use when the task asks to shorten, deduplicate, reorganize,
  move rules to canonical sources, audit prompt permissions, or set a prompt size target.
  Runs five steps: read, classify, rewrite, audit, verify.
---

# Agent Prompt Refactoring

## Purpose

Change prompt text and keep behavior. Apply this workflow to agent files, shared rule bases, skills, SOPs, and instruction documents.

Treat these items as behavior:

- explicit and effective permissions;
- permission order;
- workflows and step order;
- recovery and retry paths;
- acceptance gates and stop conditions;
- canonical ownership;
- protocol identifiers, fixed schemas, commands, and test anchors.

## Entry conditions

- Confirm the target, write scope, owner, effect, and acceptance.
- Read the actual file and diff. Do not use a summary as the source.
- Do not edit protected product, design, ADR, security, or release text without explicit scope, owner, source, and review.
- Do not change production code or product behavior. Change a permission block only when the task requires it and the scope names it.
- Stop when the five steps pass. Do not continue with cosmetic edits.

## 1. Read

1. List the target and the sources that govern it. Read in this order:
   - target file;
   - shared base or include;
   - root baseline, such as `AGENTS.md` or `CLAUDE.md`;
   - rule catalog and routing table;
   - permission configuration;
   - referenced skills, SOPs, ADRs, and schemas;
   - tests and check scripts that assert prompt text;
   - Git state and recent history for the target.
2. Record a source table: path, owner, authority, activation, bytes, and function.
3. Extract explicit permissions: action, resource, effect, and order.
4. Extract effective permissions: defaults, wildcards, agent scope, inheritance, and last-match-wins.
5. Extract dependencies: includes, references, skill IDs, protocol identifiers, schemas, commands, paths, and test anchors.
6. Inspect active changes with `git status --short`, `git diff -- <path>`, and `git log -n 10 -- <path>`. Preserve unknown or unowned changes.
7. Measure the baseline with `wc -c`, `wc -l`, and `wc -w`.
8. Set a measurable target size before editing.
   - Use the project budget when one exists.
   - Default: no byte increase for the target.
   - Keep `AGENTS.md` and a shared behavior base within 10 KiB when the project sets that budget.
   - Use a larger reduction only when behavior and ownership stay intact.
9. Write the inventory and target size in the report. Start the rewrite only after this record exists.

Stop if the canonical source is unclear, the permission source is unreadable, or the target has unowned edits.

## 2. Classify

Assign one class to each existing rule, paragraph, or section.

| Class | Use | Test |
| --- | --- | --- |
| KEEP | The target owns a current requirement. | The rule is unique, active, and role-owned. |
| MERGE | Two or more statements carry one rule. | One canonical statement remains. The others become a reference or are removed. |
| MOVE | Another canonical source fully preserves the rule. | The destination exists and states the same rule with the same effect. |
| DELETE | The text is history, an example, an obsolete mechanism, or a duplicate with no unique behavior. | No current requirement and no test anchor depends on it. |

Rules:

- MOVE only after you read the destination. A missing, partial, or weaker destination makes the class KEEP or MERGE.
- Do not DELETE safety rules, destructive-action guards, secret-handling rules, or force-push bans.
- Do not DELETE verification gates, permission order, protocol identifiers, fixed schemas, or test anchors.
- Move a protected rule only when another canonical source fully preserves it.
- Separate current requirements from history, examples, and obsolete mechanisms. Git keeps history.
- Keep an example only when a test asserts it or it fixes a parsing ambiguity.
- Give a task-required new rule a separate `ADD (task-required)` row. Do not add a speculative rule.
- Resolve conflicts by authority order. Do not invent a resolution. Report an unresolved conflict as `spec_gap`.
- Record each row: ID, current location, class, rule, destination, evidence.
- Count each class. No text stays unclassified.

## 3. Rewrite

Style:

- Use ASD-STE100 English. Use active voice and literal words.
- Write one action per sentence. Limit a procedure sentence to 20 words.
- Do not use contractions, metaphors, or idioms. Do not use a semicolon to join two clauses. Split the sentence.
- Use one term for one concept. Define an abbreviation on first use.
- Name the actor, action, object, and limit. Replace `handle`, `ensure`, `consider`, and `as needed` with a concrete action or condition.
- Example:
  - Weak: `Handle errors appropriately.`
  - Strong: `Stop the run after two failed attempts. Record the exit code.`

Preserve exactly:

- role identity and ownership boundaries;
- protocol identifiers, markers, status tokens, and field names;
- fixed schemas and command syntax;
- permission blocks, values, and order;
- workflow order, recovery ladders, stop conditions, and acceptance gates;
- test anchors and asserted examples.

Merge and reference:

- State one rule once at its canonical source.
- Reference a canonical source by exact path and section.
- A reference must resolve and must state the rule. `See docs` is not a valid MOVE.
- Do not create a new file to hold a moved rule.
- Do not add a new tool, abstraction, mechanism, or hypothetical failure case.

Edit:

- Change one target at a time. Use unique anchors.
- Keep the frontmatter valid. Keep keys and values unless the task requires a change.
- Read back each changed section.
- If the target size conflicts with a required rule, keep the rule. Report the size gap. Do not delete a requirement to meet a byte target.
- Do not change a test anchor or its test without explicit scope. Report the conflict.

## 4. Audit

Compare behavior in both directions.

- Old to new: list each removed or weakened behavior. Name the canonical source that preserves it, or mark it obsolete.
- New to old: list each added or strengthened behavior. Confirm the task requires it. Remove an unrequested rule.
- Build a behavior matrix: capability, old behavior, new behavior, verdict (`same`, `stronger`, `weaker`, `gap`), evidence.
- Check these dimensions:
  - explicit permissions: entries, values, and order;
  - effective permissions: defaults, wildcards, scopes, inheritance, last match;
  - workflows and step order;
  - recovery, retries, and stop conditions;
  - acceptance gates and completion signals;
  - canonical ownership and authority;
  - references: path, section, skill ID, and test name;
  - test anchors and asserted text;
  - role identity, handoff, and required fields.
- Read every reference. Read every test anchor in its test source.
- Classify findings P0, P1, or P2. Fix P0 and P1. Fix P2 only when acceptance requires it.
- A weaker behavior with no canonical source is P0. Restore it.
- A prompt audit proves the text and the explicit permissions only. Do not claim runtime, build, device, or remote evidence unless you ran that check.

## 5. Verify

Run the checks that apply. Use the fastest sufficient check.

1. Syntax: parse the YAML frontmatter. Check fences and table pipes. Check that every path reference exists.
2. Permission parity: compare the explicit rule list before and after. Resolve effective permissions for glob, grep, edit, shell, subagent, skill, webfetch, and websearch actions. Require no unexpected change. Quote the old and new entries. OpenCode applies configuration changes live. Do not instruct a restart. Verify the live effective configuration.
3. Reference parity: confirm each path, section, skill ID, and test anchor.
4. Tests: run the prompt or workflow gate and each affected test. Quote the command, exit code, and counts.
5. Size: record bytes, lines, and words before and after. Compare them with the target.
6. Project gate: run the gate named by the project. Record the command, result, and evidence path.
7. Report: state the verdict, evidence, and remaining gaps.

PASS requires all of these:

- syntax is valid;
- no P0 or P1 finding remains;
- explicit and effective permission parity holds;
- every moved rule is preserved at a canonical source;
- affected tests and the project gate pass;
- size is recorded, and a target gap names the required rule that prevents it;
- no required action remains.

On PASS, freeze the target. Do not edit it for style. A new requirement starts a new run with a new baseline.

On FAIL, fix the failing item only. Rerun the affected check. Update the report.

On BLOCKED, record the cause, evidence, owner, and next action.

## Report template

Write the report to the file named by the task. If no file is named, return the report in the response.

```markdown
# Agent Prompt Refactor - <target>

- Owner:
- Authority:
- HEAD:
- Target size: <before> -> <after> (target <size>)
- Verdict: PASS | FAIL | BLOCKED

## 1. Sources

| Path | Owner | Authority | Activation | Bytes | Function |
| --- | --- | --- | --- | --- | --- |

## 2. Classification

| ID | Location | Rule (old) | Class | Destination | Evidence |
| --- | --- | --- | --- | --- | --- |

Counts: KEEP <n>, MERGE <n>, MOVE <n>, DELETE <n>, ADD <n>.

## 3. Behavior parity

| Capability | Old | New | Verdict | Evidence |
| --- | --- | --- | --- | --- |

## 4. Permissions

- Explicit: <before> -> <after>
- Effective: <result>
- Difference: <none or finding>

## 5. Verification

| Check | Command | Result | Evidence |
| --- | --- | --- | --- |

## 6. Gaps

- <none or gap>
```

## Failure patterns

- Moving a rule to a new file to avoid deleting it.
- Deleting a safety rule to meet a byte target.
- Rewriting permissions from memory.
- Paraphrasing an identifier, schema, or command.
- Dropping an example that a test asserts.
- Declaring PASS without running the gate.
