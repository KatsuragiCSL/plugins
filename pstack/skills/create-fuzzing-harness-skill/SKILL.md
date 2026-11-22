---
name: create-fuzzing-harness-skill
description: "Generate a project-local fuzzing harness skill that targets the code where malformed or adversarial inputs cause the most harm, in any language, with the smallest practical fuzzer. Use for /create-fuzzing-harness-skill, \"add a fuzz target\", or \"build a fuzzing harness\"."
disable-model-invocation: true
---

# Create a fuzzing harness skill

Fuzzing runs generated or mutated inputs through real code and preserves the inputs that expose crashes, hangs, sanitizer findings, protocol violations, or broken properties. It complements tests and formal verification: tests encode examples, fuzzing searches large input spaces, and formal verification proves properties over a stated model or bound.

## Choose the target from the code

Answer from the codebase, and ask the user only what you cannot observe. If the user named an area or bug, start there.

Prefer a narrow, real input boundary where malformed or adversarial input can cause severe harm and tests reach few cases:

- parsers, decoders, deserializers, and file formats;
- network, protocol, RPC, or message handling;
- compilers, interpreters, templating, and query engines;
- compression, cryptography, image, audio, and archive code;
- stateful APIs and lifecycle or retry logic;
- native memory-management, unsafe, or foreign-function boundaries.

Do not choose a target merely because fuzzing is available. A bad target is an isolated utility with no meaningful invariant, a network endpoint that requires production secrets, or a thin wrapper that never reaches risky code.

## Let the question choose the tool

Inspect existing build and test infrastructure first. Use the least complex fuzzer that reaches the target and reports useful failures:

- coverage-guided coverage in a language's ecosystem for parsers and native code;
- property or stateful fuzzing for APIs and state machines;
- generated-data tooling for typed or structured protocols;
- snapshot or differential fuzzing when two implementations should agree;
- sanitizers and race or hang detection alongside the fuzzing engine, when practical.

Common choices include libFuzzer, AFL++, Honggfuzz, cargo-fuzz, go-fuzz, Jazzer, or property-based fuzzers. Do not assume a tool or package is installed. Prefer the project’s existing toolchain and lock the exact engine version or container image.

Avoid fuzzing production systems unless the user explicitly approves it and isolation and authorization are unambiguous. Default to local builds, temporary state, fake dependencies, and resource limits.

## Define the harness contract

Before writing code, identify:

- the exact public or internal entry point;
- the input format and all protocol or size constraints;
- reachable code and external effects to isolate;
- failure modes: crash, timeout, sanitizer finding, non-termination, wrong output, or broken invariant;
- valid and invalid inputs, including partial, truncated, and boundary cases;
- a reproducible seed corpus and corpus directory;
- the minimum build flags and resource limits;
- which package, function, file, commit, and engine version are covered.

For a stateful harness, describe actions and model invariants separately from random input generation. Record preconditions and cleanup for each action. Never let a harness accidentally mutate a user's database, files, account, or production service.

## What makes a good harness

- **Reaches real code.** Call the target implementation through the normal public or closest production entry point. Do not write the result only in terms of a mock or copied model.
- **Fast and coverage-friendly.** Keep setup outside the hot loop, reject invalid inputs cheaply, preserve useful structure, and reset state between executions.
- **Determininistic reproduction.** One artifact reproduces one finding: seed, engine flags, dependencies, build version, and command.
- **Able to fail.** Demonstrate that it finds a deliberate broken variant, mutation, or known-bad seed. A harness that has never found a failure proves no bug-finding capability.
- **Honest about scope.** Record target time, input space, coverage, engine, resources, sanitizers, assumptions, and known exclusions. A run proves only what it exercised.
- **Does not hide failures.** Detect crashes, non-zero exits, sanitizer reports, panics, hangs, invariant violations, and unexpected external effects.
- **Keeps state isolated.** Clean temporary files and reset globals, databases, sockets, clocks, and processes between executions.
- **Readable without the fuzzer.** State each invariant and harmful outcome in plain language, then provide the exact failing input or minimized reproduction.
- **Cheap to rerun.** One command, pinned dependencies, bounded runtime, and artifacts that survive cleanup.

## Generate the project-local skill

Write `.cursor/skills/fuzz-<target>/SKILL.md` with YAML frontmatter:

- `name: fuzz-<target>`;
- a description naming the target and stating when to use it.

The skill must be usable by itself and contain:

1. the covered files, entry points, and target commit;
2. the exact harness and corpus locations;
3. pinned tool and build requirements;
4. setup and build commands;
5. local and CI-sized run commands;
6. seed-corpus policy and artifact paths;
7. timeout, memory, input-size, and process limits;
8. exact pass and failure criteria;
9. crash minimization and reproduction commands;
10. sanitizer or debugger instructions when relevant;
11. cleanup and isolation rules;
12. what is in scope and what is not.

Also create executable harness files and seed corpora as appropriate. Keep engine configuration in reproducible files. Do not add generated corpora or crash artifacts containing secrets to source control.

Prefer scripts that support a short smoke run for normal agents and a long campaign for dedicated CI or developer runs:

```text
fuzz-<target> smoke --timeout=60
fuzz-<target> campaign --timeout=... 
```

## Prove the harness before handoff

Follow the generated skill once as the next agent would:

1. Build the target with the documented configuration.
2. Run a short smoke campaign.
3. Add or create a scratch break that causes the specified failure, such as removing a bounds check, corrupting a parser branch, or violating a property.
4. Confirm the harness finds a crash or invariant violation and produces a reproducible artifact.
5. Minimize and replay the artifact if the engine supports it.
6. Drop the scratch change and rerun the smoke check against the real code.

A pass here means the smoke run found no failure in the reached code under the supplied limits. It is not a claim that no defects exist.

Do not weaken the harness or failure oracle simply to make it pass. If the engine does not reach the risky code, report that and improve the harness or choose a more suitable target.

## Preserve findings

When fuzzing finds a crash or property violation:

- minimize it before reporting;
- replay it against an ordinary build and the instrumented build;
- record the input, exact command, engine, commit, build flags, and stack trace or invariant failure;
- explain the harmful outcome and a short real-input sequence;
- distinguish a real bug from an unsupported harness assumption or generated test artifact;
- keep the minimized artifact privately if it contains sensitive data;
- do not modify product code during this skill unless the user separately asks.

## Hand off

Tell the user:

- the target and why it was chosen;
- the engine and tool version used;
- which code and entry points the harness reaches;
- the input format and invariants;
- setup and run commands;
- smoke-run duration and outcome;
- how the scratch break was detected and removed;
- any bug found, with the minimized reproducer and harm;
- coverage or reachedness evidence, if available;
- resource limits and assumptions;
- what remains untested.

Suggest a second target only if code review found a clearly stronger or adjacent risk that was not covered.
