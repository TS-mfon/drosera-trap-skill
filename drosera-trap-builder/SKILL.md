---
name: drosera-trap-builder
description: Build, review, test, and harden Drosera Network traps. Use when creating or improving Drosera security traps, Trap contracts, response contracts, drosera.toml configs, operator-ready trap deployments, Foundry tests, realistic mocks, protocol-risk invariants, or Bjorn-style trap review fixes.
---

# Drosera Trap Builder

Use this skill to design and implement review-ready Drosera traps. Treat trap work as security engineering, not demo generation.

Default to the full loop: build the trap, review it against the bundled Drosera and Bjorn-style guidance, fix weaknesses, run tests, and dryrun with the Drosera CLI when `drosera` and a usable `drosera.toml` are available.

## Start Here

1. Read [references/mcp-resource-map.md](references/mcp-resource-map.md) when you need official Drosera MCP context, docs, examples, protocol data, or resource URI behavior.
2. Read [references/trap-quality-standard.md](references/trap-quality-standard.md) before designing or editing trap logic.
3. Read [references/review-rubric.md](references/review-rubric.md) before judging whether a trap is PoC, production-like, or production-grade.
4. Read [references/testing-checklist.md](references/testing-checklist.md) before writing or reviewing Foundry tests.

Bundled Drosera MCP files live under [references/drosera-mcp-server](references/drosera-mcp-server). Use that directory as the local copy of the Drosera MCP server data when a live MCP server is unavailable.

Key bundled MCP paths:

- [references/drosera-mcp-server/README.md](references/drosera-mcp-server/README.md): upstream MCP server overview.
- [references/drosera-mcp-server/mcp-server-example/mcp-trap-generator/src/server/simple_main.rs](references/drosera-mcp-server/mcp-server-example/mcp-trap-generator/src/server/simple_main.rs): resource URI behavior.
- [references/drosera-mcp-server/mcp-server-example/mcp-trap-generator/src/data/index.json](references/drosera-mcp-server/mcp-server-example/mcp-trap-generator/src/data/index.json): context index.
- [references/drosera-mcp-server/mcp-server-example/mcp-trap-generator/src/data/prompts](references/drosera-mcp-server/mcp-server-example/mcp-trap-generator/src/data/prompts): MCP trap-generation prompts.
- [references/drosera-mcp-server/mcp-server-example/mcp-trap-generator/src/data/drosera-context](references/drosera-mcp-server/mcp-server-example/mcp-trap-generator/src/data/drosera-context): Drosera docs snapshot.
- [references/drosera-mcp-server/mcp-server-example/mcp-trap-generator/src/data/trap-examples](references/drosera-mcp-server/mcp-server-example/mcp-trap-generator/src/data/trap-examples): bundled trap examples.
- [references/drosera-mcp-server/mcp-server-example/mcp-trap-generator/src/data/protocols](references/drosera-mcp-server/mcp-server-example/mcp-trap-generator/src/data/protocols): bundled protocol data and ABIs.

## Required Workflow

Use this order for every trap:

1. Define the exploit or failure mode precisely.
2. Classify it as atomic, progressive, repeated, delayed settlement, governance-based, accounting-based, approval-based, oracle-based, bridge-based, or access-control based.
3. State one measurable invariant that protects real protocol safety.
4. Define the minimal `CollectOutput`, including schema version, status, invariant id, environment id, target identity, block number, and compact metrics.
5. Implement bounded `collect()` reads only for data needed by the invariant.
6. Encode degraded read states explicitly; never fabricate healthy defaults.
7. Validate Drosera sample semantics in Solidity. `data[0]` is newest, `data[1]` is previous, and the last item is oldest.
8. Keep `block_sample_size` in `drosera.toml` exactly aligned with the Solidity window logic.
9. Make `shouldRespond()` and `shouldAlert()` non-reverting on malformed, short, oversized, or exact-length-invalid sample bytes.
10. Separate warning-only reasons from response-critical reasons.
11. Return uniform incident payloads from all alert paths.
12. Implement a permissioned response contract that validates caller, invariant, environment, target, executor, and actionable reason bitmap.
13. Make responses idempotent and prove mitigation took effect.
14. Build realistic mocks that reproduce protocol roles, state transitions, events, attack path, and emergency response.
15. Test healthy, warning-only, exploit, malformed-data, boundary, authorization, replay, and containment paths.
16. Review the completed trap against [references/review-rubric.md](references/review-rubric.md) and list concrete weaknesses.
17. Fix every material weakness found in review before calling the trap done.
18. Re-run build and tests after fixes.
19. If the Drosera CLI is available, run `drosera dryrun` from the trap project when a real or local `drosera.toml` is configured. If the CLI or config is unavailable, report exactly what is missing and how to run the dryrun later.
20. Write honest README/deployment notes that state assumptions, limits, configured addresses, and whether the trap can only contain follow-on damage.

## Mandatory Completion Loop

Do not stop after generating a first draft. For every trap build or major edit:

1. Build: implement the trap, response contract, mocks, config template, and docs.
2. Review: score the result against invariant quality, `collect()` quality, `shouldRespond()` safety, response safety, testing depth, and deployment readiness.
3. Fix: patch weak areas found during review.
4. Test: run Foundry build/tests and targeted adversarial tests.
5. Dryrun: run `drosera dryrun` when the CLI and config are available.
6. Report: summarize remaining limitations only after the fixes and verification attempts.

## Hard Rules

- Prefer one focused trap per invariant over monolithic monitoring.
- Do not use vague "suspicious activity" logic. Convert protocol risk into a measurable invariant.
- Do not let failed calls, inactive registries, missing targets, or invalid metrics become healthy state.
- Do not let warning-only issues trigger pause/freeze/mitigation.
- Do not rely on cooldowns as a substitute for idempotency and reason validation.
- Do not emit success when mitigation failed.
- Do not let alert sinks block containment.
- Do not claim a reactive trap prevents an atomic exploit unless tests and protocol timing prove that.

## Expected Output Shape

When building a trap repo, prefer this layout unless the existing repo already has a stronger convention:

```text
src/
  Trap.sol
  Response.sol
  Types.sol
  TrapDeployConfig.sol
  Registry.sol
  mocks/
test/
  Trap.t.sol
README.md
drosera.toml.example
foundry.toml
```

For deployment configs, use `drosera.toml.example` unless real deployed addresses are known and verified.
