# Drosera Trap Skill

Community Codex/Claude skill for building, reviewing, fixing, testing, and dryrunning Drosera Network traps.

The skill bundles Drosera MCP server context, official Drosera documentation snapshots, trap examples, protocol data, and a hardened review workflow based on practical trap review guidance. It is designed to help agents build traps that are stronger than quick demos: invariant-driven, bounded, non-reverting on malformed samples, response-safe, test-backed, and honest about deployment limits.

## What This Skill Does

When invoked, the skill instructs the agent to run the full trap delivery loop by default:

1. Build the trap, response contract, realistic mocks, config template, and docs.
2. Use the bundled Drosera MCP context for official docs, examples, prompts, protocol data, and ABI references.
3. Review the trap against Bjorn-style quality criteria.
4. Fix weaknesses found during review.
5. Run Foundry build and tests, including malformed data and containment tests.
6. Run `drosera dryrun` when the Drosera CLI and configured `drosera.toml` are available.
7. Report remaining limitations only after verification attempts.

## Skill Location

The actual skill lives in:

```text
drosera-trap-builder/
```

Install that folder into your agent skill directory.

For Codex:

```bash
mkdir -p ~/.codex/skills
cp -R drosera-trap-builder ~/.codex/skills/
```

For Claude or another skill-compatible agent, copy `drosera-trap-builder/` into the tool's configured skills directory.

## How To Invoke

Example prompt:

```text
Use $drosera-trap-builder to build, review, fix, test, and dryrun a Drosera trap for this protocol invariant: totalSupply must never exceed supplyCap.
```

For best results, give the agent:

- protocol name and chain
- target contract addresses
- relevant ABIs or repo paths
- exploit or failure mode
- intended response action
- expected `block_sample_size`
- RPC environment details, if dryrun should be executed

## Bundled Knowledge

The skill includes:

- Drosera MCP server source and data snapshot from `drosera-network/drosera-mcp-server`
- MCP context index
- MCP trap-generation prompts
- Drosera docs snapshot
- Drosera trap examples
- bundled protocol data and ABIs
- trap quality standard
- Bjorn-style review rubric
- adversarial testing checklist

Primary bundled MCP path:

```text
drosera-trap-builder/references/drosera-mcp-server/
```

The skill's `SKILL.md` points to all bundled resources and tells agents when to load each one.

## Quality Bar

The skill pushes agents toward traps that:

- start from a concrete threat model
- monitor one real, measurable invariant
- keep `collect()` bounded and realistic
- encode degraded reads explicitly
- respect Drosera newest-first sample ordering
- align `block_sample_size` with Solidity window logic
- avoid reverting on malformed sample bytes
- separate alert-only reasons from response-critical reasons
- use permissioned and idempotent response contracts
- verify mitigation actually took effect
- include realistic mocks and adversarial tests
- document assumptions, limits, and deployment requirements honestly

## Drosera CLI Dryrun

If `drosera` is installed and `drosera.toml` is configured, the skill tells the agent to run:

```bash
drosera dryrun
```

or:

```bash
drosera dryrun --block-number <block_number>
```

Dryrun should not be faked. If the CLI or config is missing, the agent should report what is missing and provide the exact command to run later.

## Repository Contents

```text
drosera-trap-builder/
  SKILL.md
  agents/openai.yaml
  references/
    mcp-resource-map.md
    trap-quality-standard.md
    review-rubric.md
    testing-checklist.md
    drosera-mcp-server/
```

## Notes

This skill gives the agent the workflow and context needed to produce stronger traps. It does not guarantee that every generated trap is production-safe. Human review, protocol-specific validation, real permissions, live RPC checks, and deployment-specific dryruns remain necessary before protecting real funds.
