# Seed a Liquidity Pool Atomically (`atomic_pool_seed`)

Seed a liquidity pool atomically in a single transaction that moves both assets and mints the position in the same call, keeping the pair unusable until the seed lands and verifying the position on chain before opening trading.

## Installation

Copy this folder into your agent's skills directory, e.g. `~/.claude/skills/atomic_pool_seed/` or your Muse custom-skills folder, so that `SKILL.md` sits at `<skills-directory>/atomic_pool_seed/SKILL.md`. No other setup is required.

## Usage

The skill activates when a task matches what it covers: Seed a liquidity pool atomically in a single transaction that moves both assets and mints the position in the same call, keeping the pair unusable until the seed lands and verifying the position on chain before opening trading.

## License

MIT — free to use and adapt.
