---
name: create-opengrep-rule-skill
description: "Generate and test project-local or organization-local OpenGrep rules for concrete unsafe-code patterns, with positive and negative fixtures in any supported language. Use for /create-opengrep-rule-skill, \"create a Semgrep rule\", or \"add an OpenGrep rule\"."
disable-model-invocation: true
---

# Create an OpenGrep rule skill

A static-analysis rule should turn a recurring, reviewable risk into a precise, reproducible detector. A rule that is not tested against matching and non-matching examples can create false positives or give developers false confidence.

This skill generates an OpenGrep rule and its fixtures. It does not replace security review. The goal is a narrowly stated, executable rule that a reviewer can understand and maintain.

## Choose the target from the code

Answer from the codebase, and ask the user only what you cannot observe. If the user named a bug or vulnerability, start there.

Prefer a pattern with a concrete harm and limited, understandable context:

- secret-bearing functions or credentials in logs;
- unsafe deserialization or dynamic execution;
- missing authorization or tenant checks;
- shell, SQL, LDAP, template, or URL injection;
- insecure cryptographic settings;
- dangerous file or path operations;
- framework-specific security or lifecycle mistakes;
- deprecated or prohibited APIs.

Avoid a pattern based only on a keyword or coding style. Identify at least:

- which code constructs cause harm;
- which harmless constructs look similar;
- the language and framework context;
- whether taint analysis or structural matching is required;
- the likely false-positive and false-negative mechanisms.

## Inspect the repository before writing

Reuse repository conventions first:

- existing OpenGrep, Semgrep, or static-analysis configuration;
- test and fixture layout;
- CI invocations and pinned tool versions;
- supported source directories and exclusions;
- existing suppressions and triage conventions;
- project security or coding guidelines.

Do not invent a framework idiom. Find real examples of the risky construct and real examples that resemble it but are safe.

## Define the rule contract

Before writing YAML, state in plain language:

- the pattern that triggers;
- the source or sink involved;
- the required and excluded context;
- the harmful outcome;
- known language/framework assumptions;
- expected match locations;
- expected non-match locations;
- severity and remediation guidance;
- scan scope and exclusions.

Be explicit when a rule detects a coding pattern rather than proving exploitability. A pattern match is not automatically a vulnerability finding.

## Choose the smallest sufficient technique

Prefer the simplest OpenGrep construct that accurately expresses the risk:

- structural or metavariable matching for syntax patterns;
- `patterns` and `pattern-inside` for required context;
- `pattern-not` and `pattern-not-inside` for narrow exceptions;
- taint mode when data flow is essential;
- `metavariable-regex`, type, or analysis features only when justified;
- YAML alternatives or multiple rules only when one rule would become unreadable or ambiguous.

Do not use broad regular expressions in place of language-aware matching when a structural rule is practical.

Prefer a small set of readable rules over a monolithic rule containing many unrelated findings. Give one rule one security or correctness question.

## What makes a good rule

- **True to source syntax.** It uses real language constructs and framework APIs found in the repository.
- **Tested both ways.** Every rule has positive fixtures that must match and negative fixtures that must not.
- **Scoped.** It minimizes matches outside the relevant files, functions, and data flows.
- **Explainable.** Metadata, title, message, and remediation state why the finding matters.
- **Stable.** It uses meaningful metavariables and avoids accidental matches on formatting or variable names alone.
- **Reproducible.** The OpenGrep version, command, and configuration are pinned or explicitly recorded.
- **Honest.** It says what context or taint assumptions are missing and where false negatives are expected.
- **Cheap to rerun.** A one-command test and normal CI-sized scan complete quickly.

## Generate the rule and fixtures

Create a project-local layout consistent with existing repository conventions. A typical layout is:

```text
.semgrep/
  rules/<area>-<risk>.yaml
  tests/<area>-<risk>/positive.<language>
  tests/<area>-<risk>/negative.<language>
```

OpenGrep and existing Semgrep ecosystems may support or expect a different layout. Use repository conventions if present; otherwise choose one documented layout and keep rule and test paths close.

The rule YAML should contain:

- a stable rule ID;
- a concise human-readable title;
- the supported language or languages;
- severity and category metadata;
- a short message that names the risk and remediation;
- the exact patterns;
- no placeholder values or repository-specific secrets.

Fixtures should be minimal, realistic, compilable or parseable examples. Do not copy proprietary or sensitive source. Mark expected findings precisely where the installed tool's test format requires it.

Negative fixtures must include likely false positives, not only unrelated code:

- already-sanitized values;
- allowlisted constants;
- safe APIs or secure alternatives;
- values that never reach the sink;
- methods or fields on unrelated objects;
- framework versions or branches where the construct is not unsafe;
- comments or strings that resemble the pattern.

## Test it before handoff

Follow this sequence:

1. Confirm the exact OpenGrep executable and version.
2. Run rule tests against the positive and negative fixtures.
3. Confirm every positive fixture triggers exactly once unless the test format deliberately defines another count.
4. Confirm every negative fixture has no findings.
5. Run the rule against the relevant repository directories.
6. Inspect every unexpected repository match.
7. Adjust scope or exceptions from real code, never by weakening the test oracle without reason.
8. Rerun the rule tests and repository scan.

Use a deliberate broken or vulnerable fixture to prove that the rule detects the risk. Prefer a fixture based on real code or a minimal reduction of it.

A passing test only demonstrates that the rule matches its fixtures. It does not establish that all vulnerable code is found or that every production finding is exploitable.

## Scan responsibly

Avoid network endpoints, hidden services, credentials, generated secrets, and non-source artifacts unless explicitly in scope.

When running a repository scan:

- honor source-control exclusions and `.semgrepignore`-style patterns;
- exclude vendor, build, dependency, and generated directories unless intentionally testing them;
- avoid outputting source or secrets into public logs;
- use bounded file and result limits for large repositories;
- save only the result summary needed to review findings.

## Preserve findings

When the rule produces an unexpected match:

- report the file, line, rule ID, matched construct, and harm;
- classify it as a real finding, safe exception, missed context, or rule drift;
- add a negative fixture for a genuine safe exception;
- add a positive fixture for a missed vulnerable variation;
- do not remove a finding merely because it is inconvenient.

When it misses a known vulnerable example:

- first verify the example is valid source and in scope;
- identify whether the gap is syntax, taint, framework context, or scope;
- update the rule or add an explicit documented limitation;
- do not claim the rule found something it does not.

## Generate a maintenance skill when useful

For an important rule, also create or update a project-local usage skill with:

- the exact test command;
- the exact repository scan command;
- expected false-positive patterns;
- the relevant files and framework assumptions;
- suppression guidance;
- the last reviewed commit;
- the OpenGrep version and configuration used.

Do not encourage blanket suppressions. Require a reason tied to the safe code context and preserve the negative fixture.

## Hand off

Tell the user:

- the target pattern and the harm it represents;
- the rule ID and file location;
- which OpenGrep/OpenGrep-compatible features were used;
- the exact test and scan commands;
- the tool version and language targets;
- positive and negative fixture coverage;
- findings in the real repository, classified honestly;
- known false negatives and false-positive risks;
- what was left outside the rule.
