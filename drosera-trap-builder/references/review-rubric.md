# Bjorn-Style Review Rubric

Use this file to classify trap maturity and review traps before calling them done.

## Maturity Stages

### Stage 1: PoC Trap

A PoC proves the idea can work. It usually has simple mocks, hardcoded thresholds, limited edge-case handling, basic tests, and simplified response action.

PoC success questions:

- Can this risk be detected with a trap?
- Can `collect()` gather the needed data?
- Can `shouldRespond()` identify the broken invariant?
- Can a response payload be generated?

PoC traps are educational. Do not present them as production-ready.

### Stage 2: Production-Like Mock

A production-like mock is still not a real deployment, but it models real behavior closely. It should include realistic roles, state transitions, events, failure cases, end-to-end tests, response validation, replay protection, cooldowns, and malformed input tests.

The mock must not be built merely to make the trap pass. It should force the trap to infer risk from behavior, not fake exploit signals.

### Stage 3: Production Concept

A production concept is designed around real protocols, contracts, permissions, and operator execution.

It should include:

- real contract addresses
- verified target ABI compatibility
- no constructor args if Drosera cannot supply them
- safe `collect()` behavior
- pure deterministic `shouldRespond()`
- clear incident payload structure
- response contract validation
- permissioned response path
- operator-ready TOML
- realistic thresholds
- false-positive analysis
- failure-mode analysis
- fork tests where possible

Production readiness questions:

- Does the target expose the data `collect()` needs?
- Will `collect()` revert if protocol state changes?
- Does `shouldRespond()` handle malformed or missing samples?
- Can the response contract execute the intended action?
- Has the protocol granted response permissions?
- Are thresholds safe enough to avoid unnecessary pauses?

## Review Categories

### 1. Invariant Quality

High score: a specific, measurable safety rule tied to real protocol risk.

Low score: vague "suspicious activity" or threshold-only monitoring without safety context.

### 2. `collect()` Quality

Good:

- view-only calls
- real protocol state
- careful missing or unexpected data handling
- clean ABI-encoded struct
- no hidden off-chain assumptions
- collected values are used by `shouldRespond()`

Weak:

- irrelevant reads
- easy reverts
- mock-only helper functions
- mismatch with target ABI
- unbounded scans

### 3. `shouldRespond()` Quality

Good:

- pure and deterministic
- newest-first ordering handled correctly
- multiple blocks checked when needed
- malformed data does not revert
- structured incident payload
- false positives considered

Weak:

- blind decode
- loose sample windows
- stale or missing samples treated as healthy
- warning reasons mixed into response logic

### 4. Response Action Safety

Good:

- pauses or freezes only the affected module
- validates incident payload
- validates router, market, protocol, target, environment, and caller identity
- rejects stale or future incidents
- prevents replayed payloads
- uses cooldowns only as a secondary noise control
- proves mitigation worked

Weak:

- blindly pauses everything
- trusts any payload
- lacks replay protection
- lacks permission checks
- can be triggered by stale data or warning-only failures

### 5. Test And Deployment Readiness

Good tests include:

- normal state does not trigger
- attack state triggers
- malformed data does not revert
- old samples handled correctly
- wrong router/target/environment rejected
- response executes correctly
- duplicate incident rejected
- cooldown works, if present
- stale/future payloads rejected
- attacker completion is blocked after response

Deployment readiness requires:

- no unsupported constructor args
- correct chain id
- correct Drosera caller/address
- correct response contract
- exact response function signature
- correct `block_sample_size`
- real target contract address
- target ABI compatibility
- operator config that makes sense

## Protocol Risk Discovery

Ask what can be lost, frozen, inflated, manipulated, or misrouted:

- vault funds
- token supply
- user deposits
- bridge messages
- oracle prices
- governance control
- proxy implementation
- admin roles
- lending collateral
- cross-chain liquidity

Identify trusted assumptions:

- only approved signers move funds
- total supply cannot exceed cap
- oracle prices are fresh and bounded
- implementation changes only through governance
- bridge messages execute only after verification
- deprecated contracts remain inactive
- borrow/supply limits hold

Convert each assumption into an invariant. Monitor the on-chain symptom, not invisible causes like private key compromise before use.

## Common Failure Modes

Reject these during review:

- silent healthy fallback in `collect()`
- blind `abi.decode()` on malformed samples
- longer-than-expected windows silently accepted
- warning conditions reaching pause logic
- response without Drosera caller authorization
- response without invariant/environment/target validation
- success events when mitigation failed
- alert sink blocking containment
- README overclaiming atomic exploit prevention
- monolithic collection across unrelated subsystems

## Scoring Shortcuts

Weak:

- threshold-only
- silent fallback
- no realistic mock
- no real response
- no malformed-sample handling

Acceptable:

- real invariant
- bounded collection
- explicit statuses
- response validation
- basic exploit-path mock
- healthy and exploit tests

Strong:

- non-reverting manual decode
- clean alert/response separation
- idempotent response
- mitigation verification
- realistic attacker completion-path tests
- honest deployment docs

Production-grade direction:

- real deployed addresses
- verified Drosera caller
- audited adapter
- historical replay or fork tests
- thresholds tuned from real behavior
- operator quorum justified
- alerting wired to production systems
- incident recovery runbook documented
