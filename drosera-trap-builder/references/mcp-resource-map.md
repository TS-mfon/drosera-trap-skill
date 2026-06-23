# Drosera MCP Resource Map

Bundled source: `references/drosera-mcp-server`, extracted from `https://github.com/drosera-network/drosera-mcp-server` at commit `bfc5ddd2b6b096522088645af0dc0b6c433315b8`.

Use the bundled copy as community-portable MCP context. Do not rely on machine-specific absolute paths.

The MCP server is a Rust stdio server under `mcp-server-example/mcp-trap-generator`. It exposes resources, not tools. `tools/list` returns an empty list; `tools/call` returns "No tools available - use resources instead".

Primary bundled paths:

- `references/drosera-mcp-server/README.md`
- `references/drosera-mcp-server/LICENSE`
- `references/drosera-mcp-server/mcp-server-example/mcp-trap-generator/src/server/simple_main.rs`
- `references/drosera-mcp-server/mcp-server-example/mcp-trap-generator/src/data/index.json`
- `references/drosera-mcp-server/mcp-server-example/mcp-trap-generator/src/data/prompts/`
- `references/drosera-mcp-server/mcp-server-example/mcp-trap-generator/src/data/drosera-context/`
- `references/drosera-mcp-server/mcp-server-example/mcp-trap-generator/src/data/trap-examples/`
- `references/drosera-mcp-server/mcp-server-example/mcp-trap-generator/src/data/protocols/`

## Resource Types

Use these URI forms when working with a live Drosera MCP server or mirroring its local data:

- `index://context`: Cross-reference index for protocols, examples, docs, supported trap types, and common patterns.
- `drosera://{doc_name}`: Markdown docs loaded from `src/data/drosera-context/website/docs/pages`.
- `protocol://{protocol}/misc_data/{network}`: Protocol data including contracts, tokens, pools, functions, and ABIs for a network.
- `protocol://{protocol}/abi/{interface_name}`: ABI JSON for a specific protocol interface.
- `trap-example://{example_name}`: Complete trap example JSON with README, Solidity sources, and tests.

## Loaded Docs

Relevant docs available in the local MCP data:

- General: `introduction`, `use-cases`, `deployments`, `litepaper`.
- Trappers: `getting-started`, `creating-a-trap`, `drosera-cli`, `dryrunning-a-trap`, `hydrating-a-trap`, `updating-a-trap`, `private-traps`, `recover-drosera-toml`, `boosting-a-trap`, `getting-liveness-data`, `kicking-an-operator`, `setting-bloomboost-percentage`.
- Operators: `executing-traps`, `installation`, `register`, `run-operator`, `run-on-vps`, `run-with-docker`, `railway`, `metrics`, `operator-rewards`, `testnet-guide`.

## Trap Examples

Use examples as references, not as automatic quality proof. Review them against this skill's quality standard before copying patterns.

Defi automation examples:

- `aave-liquidation-trap`
- `fee-change-trap`
- `implementation-swap-trap`
- `liquidity-pool-health-trap`
- `low-gas-wallet-refill-trap`
- `multi-token-balance-trap`
- `scheduler-trap`
- `stale-oracle-trap`
- `sudden-balance-drop-trap`
- `token-supply-watch-trap`
- `twap`

Historical exploit examples:

- `euler`
- `inverse-finance`
- `nomad`
- `olympus-dao`
- `prisma`

Only upstream-tracked MCP files are bundled. If another local MCP checkout contains extra untracked examples, treat them as local context only; do not assume they are upstream official unless verified.

## Protocol Data

The inspected MCP dataset includes Uniswap mainnet data and ABIs:

- `INonfungiblePositionManager`
- `ISwapRouter`
- `IUniswapV3Factory`
- `IUniswapV3Pool`

If the requested trap targets another protocol, inspect the local repo or live MCP resources first. If protocol data is absent, derive the target ABI and addresses from the user's repo or verified external sources before designing `collect()`.

## MCP Prompt Caveats

The MCP prompt files contain useful baseline concepts:

- Traps implement `collect()` and `shouldRespond(bytes[] calldata data)`.
- `collect()` is view-only and gathers data.
- `shouldRespond()` is pure and analyzes collected samples.
- Traps are stateless from block to block.
- Response data must match the configured `response_function`.
- Constructors cannot rely on runtime parameters.

However, the MCP prompts include TODO notes and simple templates that are weaker than Bjorn's review bar. Prefer this skill's quality standard when there is a conflict, especially on manual decode, degraded status handling, alert/response separation, exact sample windows, realistic mocks, and response containment verification.

## How To Use MCP Context

1. Start with `index://context` or local `src/data/index.json` to find relevant docs, examples, and protocol resources.
2. Load the smallest useful resource: one doc, one example, or one ABI.
3. Compare example code against the review rubric before adopting it.
4. For production concepts, verify real target ABI compatibility and response permissions instead of relying on example mocks.
5. Keep MCP-derived context in reference notes or implementation comments only when it changes a concrete design decision.
