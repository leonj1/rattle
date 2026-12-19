## Intent-driven verification with Rattle

Use this workflow for Rattle changes and requests for formal verification.
First identify the code that will be checked. If this project uses another
language, keep its normal build and tests. A proof of a separate Rattle model
covers that model alone. Compare the application and model on shared cases
and report any gap between them.

### Find the tools and references

Look for the project's Bazel module, build instructions and Rattle dependency.
If `MODULE.bazel` has a `local_path_override` for `rattle`, its path points to
the compiler directory. Its parent is the upstream checkout root containing
`skills/`, `rattle/` and `antt/`. Check for `build/rattle` in the compiler
directory and for Bazel before considering a multi-hour bootstrap.

Before writing Rattle code, contracts or proofs, read the first three
references in order. For standalone AnTT work, read the AnTT skill.
Prefer the files in the project's Rattle checkout. If absent, fetch these
URLs, substituting the project's pinned Rattle commit if it differs.

1. [Rattle skill](https://raw.githubusercontent.com/anthropics/rattle/3237c1496bb7566637d2bacf51c67d8c984d4e56/skills/rattle/SKILL.md)
2. [AnTT skill](https://raw.githubusercontent.com/anthropics/rattle/3237c1496bb7566637d2bacf51c67d8c984d4e56/skills/antt/SKILL.md)
3. [Language and proof guide](https://raw.githubusercontent.com/anthropics/rattle/3237c1496bb7566637d2bacf51c67d8c984d4e56/rattle/docs/GUIDE.md)
4. [Compiler setup](https://raw.githubusercontent.com/anthropics/rattle/3237c1496bb7566637d2bacf51c67d8c984d4e56/rattle/README.md)
5. [External Bazel module](https://raw.githubusercontent.com/anthropics/rattle/3237c1496bb7566637d2bacf51c67d8c984d4e56/rattle/tests/outside/MODULE.bazel) and [build target](https://raw.githubusercontent.com/anthropics/rattle/3237c1496bb7566637d2bacf51c67d8c984d4e56/rattle/tests/outside/BUILD.bazel)

Resolve relative links against the document URL. Paths in the Rattle skill
start at the upstream checkout root. Paths in the AnTT skill start in
`antt/`. The external example's `../..` depends on its location. Adjust it
and the matching [Bazel configuration](https://raw.githubusercontent.com/anthropics/rattle/3237c1496bb7566637d2bacf51c67d8c984d4e56/rattle/tests/outside/.bazelrc)
to the actual dependency location.

### Turn intent into checkable claims

1. Restate each rule in plain English, give it an ID and flag unresolved
   decisions. Write Given/When/Then scenarios for success, rejection,
   boundaries and any state that must stay unchanged.
2. Map each ID to its scenarios and contract clauses. Specify when success
   is mandatory, the exact result and state changes for each outcome, and
   termination where required. Keep inputs that require rejection inside
   the contract's domain.
3. Try to satisfy the contract while breaking the rule. Could an implementation
   reject everything, return a constant, mishandle equality or change unrelated
   state? Record counterexamples, close gaps supported by the requirements and
   paraphrase the revised guarantees for review.

### Implement, check and report

- Implement the Rattle code and AnTT proofs. From the consuming Bazel module,
  substitute the actual target in `bazel run //PACKAGE:NAME.dev` to inspect
  open goals. Use the names and facts the tool prints.
- Run `bazel build //PACKAGE:NAME` with proofs enabled and confirm the target
  checks the changed code. Run relevant tests separately. A diagnostic run,
  `--nobuild`, a code-only build or passing tests cannot establish a proof.
  Never weaken guarantees, exclude required inputs, disable proofs, add
  unapproved axioms or leave holes to get a pass.
- In an isolated copy, introduce one relevant implementation error at a time
  while keeping the contract fixed. Check that the expected proof obligation
  fails. Discard those edits and recheck the correct version.
- Report each requirement's scenarios, contract, test results and proof
  status separately. Include commands, counterexamples, assumptions and
  uncovered behavior. If the toolchain is unavailable, complete the feasible
  work and label unchecked claims **unverified**. A proof cannot establish
  that the specification captures every intended rule.
