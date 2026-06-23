# Testing Checklist

Use this checklist before calling a Drosera trap strong or review-ready.

## Core Trap Tests

- Healthy window does not trigger.
- Insufficient samples do not trigger.
- Oversized window behavior matches the design.
- Newest-first sample ordering is enforced.
- Descending block numbers are enforced when the window depends on block order.
- Maximum block gap is enforced when timing matters.
- Stable schema version is enforced.
- Stable environment id is enforced.
- Stable monitored target is enforced.
- Failed reads are encoded explicitly.
- Warning-only reasons alert but do not respond.
- Critical reasons trigger response.
- Response payload ABI matches `response_function`.

## Malformed Data Tests

`shouldRespond()` and `shouldAlert()` should not revert on:

- empty `bytes[]`
- missing current sample
- short sample bytes
- oversized sample bytes
- exact-length malformed static struct
- invalid small integer or boolean encoding
- one bad sample in an otherwise healthy window
- stale sample
- future block sample

Use fuzzing where practical. At minimum, add targeted malformed byte arrays.

## Boundary Tests

For thresholds and windows, test:

- below threshold
- exactly at threshold
- above threshold
- one-block breach when persistence is required
- persistent breach across the full window
- normal same-block activity
- multi-block activity

For routing or approval traps, test:

- new recipient with small value
- allowlisted recipient with high value
- approval below limit
- approval above limit
- nonce jump without outflow
- balance cliff without matching event summary

## Response Contract Tests

The response must reject:

- wrong caller
- wrong invariant id
- wrong environment id
- wrong target
- wrong response executor
- inactive registry
- stale incident
- future incident
- warning-only incident
- duplicate incident

The response must prove:

- mitigation call succeeds
- protective protocol state changed
- unsafe attacker completion path is blocked after response
- alert sink failure does not block containment
- repeated incident handling is idempotent

## Mock Quality Tests

Mocks should exercise real behavior:

- real roles and permissions
- normal state transitions
- attack state transitions
- realistic events and view functions
- failure cases
- paused or halted states
- response permission grants
- attacker path before response
- blocked attacker path after response

Avoid mock-only exploit flags such as `isBeingExploited`.

## Fork And Replay Tests

Use fork tests when the trap claims production readiness or targets real contracts.

Fork tests should verify:

- target address exists on the configured chain
- target ABI exposes every `collect()` read
- collected values decode correctly
- real protocol state does not immediately false-positive
- response permissions are possible or explicitly documented as required setup
- threshold units and decimals match the real protocol

Historical exploit replay is preferred when practical, but a focused fork test proving ABI compatibility and healthy behavior is still useful.

## Foundry Commands

Use commands appropriate to the repo:

```bash
forge build
forge test
forge test -vvv
forge test --gas-report
forge test --fuzz-runs 5000
forge test --fork-url "$ETH_RPC_URL"
```

If installing `forge-std`, use:

```bash
forge install foundry-rs/forge-std
```

Some Foundry versions in this environment do not accept `forge install --no-commit`.

## Drosera CLI Dryrun

Use Drosera CLI dryrun as part of the default completion loop when available.

First check whether the CLI exists:

```bash
which drosera
drosera --help
```

Run dryrun from the trap project directory only after `drosera.toml` is present and configured for the intended RPC, chain, trap path, response contract, response function, and `block_sample_size`.

```bash
drosera dryrun
drosera dryrun --block-number <block_number>
```

Dryrun behavior from the bundled Drosera docs:

- It fetches the latest `block_sample_size` blocks from `ethereum_rpc` in `drosera.toml`.
- It calls `collect()` for each sampled block.
- It passes the collected outputs into `shouldRespond`.
- It reports whether the configured response would execute.
- It does not actually execute the `response_function`.

If `drosera` is unavailable, do not silently skip dryrun. Report that the CLI is missing and include the command the user should run after installing it.

If `drosera.toml` is only a template, do not fake a dryrun. Report which fields must be configured first.

## Deployment Config Tests

Validate `drosera.toml.example` or real `drosera.toml`:

- `block_sample_size` equals Solidity `REQUIRED_SAMPLES` when exact windows are used.
- `response_contract` is the intended response contract.
- `response_function` matches the encoded payload exactly.
- chain id is correct.
- Drosera caller expected by response is correct for the deployment environment.
- operator quorum is justified; avoid `min_number_of_operators = 1` for mainnet-like use.
- placeholders are clearly marked if the file is a template.

## Documentation Checks

Confirm docs explain:

- threat model
- invariant
- detection data
- response action
- trusted assumptions
- out-of-scope cases
- deployment sequence
- required permissions
- sample-size coupling
- limitations around atomic exploits
