# Seed a Liquidity Pool Atomically

## Prepare the seed as one transaction

- Build the seed as a single transaction that moves both assets into the pair and mints the liquidity position in the same call.

- Settle the token amount, the native asset amount, the opening price, and the wallet that will hold the liquidity position before you build that transaction.

- Simulate the exact seed transaction with the exact amounts and caller before sending it, and stop when the simulation fails or the minted position differs from the plan.

- Never split the seed into separate transfers with a mint step left for later, because each gap between steps is a window another wallet can use first.

## Keep the pair unusable until the seed lands

- Confirm the pair has no mintable liquidity position sitting open before the seed transaction, and treat any funded but unminted pair as already exposed.

- Keep trading closed while you prepare the seed, and open trading only after the seed transaction is confirmed on chain.

- Send no token or native asset to the pair address outside the atomic seed transaction, because a direct transfer leaves value in the pair without minting a position for it.

## Verify the seed before opening trading

- Read the liquidity position balance back on chain after the seed confirms and compare it with the planned amount before you open trading.

- Confirm the position sits in the wallet the plan named, and read the pair reserves back to confirm both assets arrived in the planned amounts.

- Record the seed transaction, the pair address, the position amount, and the holding wallet in the deploy record before you announce the pool as live.

## Recover when a seed is taken

- Stop funding the exposed pair at once when another wallet mints the position first, and do not send more assets into that pair to chase the loss.

- Mark the exposed contracts as dead in the deploy record, redeploy fresh contracts, and seed the new pair atomically instead of reusing the taken one.

- Report the loss plainly with the transaction that took the position, and name the gap that let it happen so the next seed closes it.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with your custom connector / MCP setup flow, or build a custom connector.

## Alternatives for better results

- Use the token and NFT deploy preflight skill for the deployment steps around the seed, and use the ERC-20 token lifecycle skill for the pool economics and the opening price.

- Use the thin pool sale valuation skill before selling from a new pool, because a fresh pool pays far less than its paper price for a full sale.

- Use the on chain call preflight skill to verify the seed call itself, including recomputed identifiers, a second source state check, and chain time deadlines.
