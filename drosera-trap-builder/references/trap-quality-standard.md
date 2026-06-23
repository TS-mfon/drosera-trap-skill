# Trap Quality Standard

Use this as the default bar for "strong" Drosera traps.

## Core Standard

A strong trap must:

- Monitor a real invariant, not just a threshold story.
- Respect Drosera execution and sample semantics exactly.
- Encode failures explicitly instead of silently treating them as healthy.
- Avoid reverting on malformed, missing, or degraded inputs that can be rejected safely.
- Separate warning conditions from response-critical incidents.
- Use an authorized, validated, idempotent response contract.
- Prove mitigation took effect.
- Test detection and containment against a believable exploit path.
- Document assumptions and limits without overclaiming.

## Threat Model First

Before writing code, answer:

- What exact exploit or failure mode is monitored?
- What state proves the exploit is underway?
- What response can still reduce damage once the trap fires?
- What is out of scope?
- Is the exploit atomic, progressive, repeated, delayed settlement, governance-based, accounting-based, approval-based, oracle-based, bridge-based, or access-control based?

Atomic exploits often cannot be prevented reactively. Frame those traps as detection and containment unless protocol timing proves prevention.

## Real Invariants

Good invariants are measurable protocol safety rules:

- `creditedStake <= backing`
- `mintedAmount <= verifiedInboundValue`
- `oracleDeviation <= allowedDeviation` while collateral is unsafe
- `proposalExecutableTime >= proposalQueuedTime + governanceDelay`
- `windowOutboundValue <= rollingWindowLimit`
- `allowanceToRouter <= approvedAllowanceCap`
- `hookReserveDelta >= mintedOutputExpectedReserveDelta - tolerance`
- A message must not execute unless verified.
- `totalSupply <= supplyCap`
- Deprecated contracts must not become active again.

Weak signals like "TVL dropped", "price moved", "nonce jumped", or "activity looks suspicious" are not enough unless tied to a protocol safety rule.

For every threshold, document exact units, why it exists, what property it protects, whether equality is safe, and whether it is protocol-specific or demo-specific.

## Bounded `collect()`

Strong `collect()` design:

- Reads a small fixed set of fields.
- Avoids unbounded loops and arbitrary history scans.
- Avoids dynamic arrays without hard caps.
- Uses protocol adapters, registries, fixed watchlists, or bounded summaries.
- Returns explicit status on failure.
- Reflects real protocol state, not fake convenience state.

Recommended `CollectOutput` fields:

- `schemaVersion`
- `status`
- `invariantId`
- `environmentId`
- monitored target identity
- observed block number
- compact metrics

Common status examples:

```solidity
uint8 constant STATUS_OK = 1;
uint8 constant STATUS_REGISTRY_INACTIVE = 2;
uint8 constant STATUS_TARGET_MISSING = 3;
uint8 constant STATUS_METRICS_CALL_FAILED = 4;
uint8 constant STATUS_INVALID_METRICS = 5;
uint8 constant STATUS_ALREADY_PAUSED = 6;
```

Failed reads should be visible, testable, and decodable. Do not return healthy defaults from `catch`.

## Sample Semantics

Drosera sample ordering is a hard rule:

- `data[0]` is newest.
- `data[1]` is previous.
- `data[data.length - 1]` is oldest.

If the trap uses a semantic window, validate:

- exact sample count when required
- descending block numbers
- maximum block gap
- stable environment id
- stable monitored target
- stable schema version

When Solidity requires exactly three samples, use `block_sample_size = 3`. Do not accept arbitrary longer windows if the meaning of `oldest` matters.

## Non-Reverting Decode

`shouldRespond()` and `shouldAlert()` must not revert on malformed sample bytes that can be rejected or surfaced as alerts.

Avoid blind `abi.decode(sample, (CollectOutput))` for attacker-controlled or externally supplied sample bytes. Same-length samples can still be malformed when structs contain small integer types, booleans, or nested ABI values.

Preferred static-struct pattern:

1. Check exact encoded byte length.
2. Read words manually.
3. Parse booleans as `word != 0`.
4. Cast smaller integer types manually.
5. Return `(ok, output)` instead of reverting.

Example helpers:

```solidity
function _wordAt(bytes calldata raw, uint256 index) internal pure returns (bytes32 word) {
    assembly {
        word := calldataload(add(raw.offset, mul(index, 32)))
    }
}

function _uintAt(bytes calldata raw, uint256 index) internal pure returns (uint256) {
    return uint256(_wordAt(raw, index));
}

function _addressAt(bytes calldata raw, uint256 index) internal pure returns (address) {
    return address(uint160(uint256(_wordAt(raw, index))));
}
```

For static structs, prefer exact encoded-size checks over "minimum length" checks.

## Alert And Response Separation

Response-critical reasons may include:

- underbacked reserves
- unauthorized migrator
- large unauthorized outflow
- approval escalation
- unsafe oracle divergence with extractable risk
- governance integrity breach
- bridge mint mismatch

Alert-only reasons may include:

- invalid sample window
- registry inactive
- target missing
- metrics call failed
- invalid metrics schema
- already paused

`shouldRespond()` should return true only for actionable incidents. `shouldAlert()` can surface warning and operational reasons. Every successful `shouldAlert()` path should return the same ABI type, usually an encoded `Incident`.

Use compact incident payloads:

- invariant id
- environment id
- target
- block number
- reason bitmap
- severity
- current metrics snapshot
- optional extra data

Prefer reason bitmaps over long strings for response logic.

## Response Contract Rules

The response contract must validate at least:

- `msg.sender == droseraCaller`
- invariant id
- environment id
- target
- response executor
- registry active status
- actionable reason bitmap

It must reject non-actionable incidents:

```solidity
if ((incident.reasonBitmap & RESPONSE_REASONS) == bytes32(0)) {
    revert NonActionableIncident();
}
```

Use incident-hash deduplication:

```solidity
bytes32 incidentHash = keccak256(abi.encode(incident));
if (handledIncident[incidentHash]) revert DuplicateIncident();
handledIncident[incidentHash] = true;
```

Cooldowns can reduce noise but do not replace idempotency.

After mitigation, verify the protective state changed. Examples:

- `emergencyPaused() == true`
- approval was revoked
- unsafe execution path now reverts
- affected module is closed while safer exits remain open when appropriate

Alert sinks must not block containment. Call mitigation first or wrap alert calls in `try/catch`.

## Realistic Mocks

Mocks must reproduce security-relevant behavior, not expose fake exploit flags.

Bad:

```solidity
bool public isBeingExploited;
```

Good:

```solidity
function transferOut(address to, uint256 amount) external onlySigner {
    totalOutflow += amount;
    emit TransferOut(msg.sender, to, amount);
}
```

Strong mocks model:

- realistic roles and permissions
- realistic state transitions
- realistic events and indexed fields
- realistic view functions the production target actually exposes
- normal and malicious flows
- multi-block behavior
- edge cases and failure cases
- response execution path
- attacker completion path

The mock should prove the dangerous step is blocked after response, not merely that a pause flag flipped.

## Documentation Requirements

README or deployment notes should state:

- what the trap detects
- enforced invariant
- response action
- trusted assumptions
- out-of-scope cases
- exploit timing model
- whether response can only contain follow-on damage
- adapter trust boundary, if any
- required configured addresses
- exact deployment sequence

Avoid saying "this would have stopped the exploit" unless timing and tests prove it.
