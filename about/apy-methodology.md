# APY Methodology

How the yield figures on [dawnlabs.tech](https://www.dawnlabs.tech/) are calculated. All figures are estimates or past results, not guarantees of future returns.

## Historical APY

| | |
|---|---|
| **Source** | [Trillium](https://trillium.so) validator rewards, `delegator_compound_total_apy` |
| **Window** | Latest 41 epochs shown on the page |
| **Stake basis** | Rewards are divided by the stake of the previous epoch, because that stake earned them. Each epoch is then annualized with compounding |
| **Excluded epochs** | Epochs where a validator's stake changed by a factor of 2 or more from the previous epoch |
| **Block reward sharing** | Not included. Only on-chain delegator rewards count |

Trillium's own figures divide by the current epoch's stake, so they read lower for validators with growing stake, including Dawn Labs. Results on that basis will differ from those on our page.

## Cluster average

For each epoch, the stake-weighted average APY across validators, leaving out those at 1% or below. The page shows the simple average of those epochs.

## APY rank

- Validators with valid data in all 41 epochs, ranked by their simple average APY.
- The 500k+ SOL rank covers validators in that group with at least 500,000 SOL in the latest epoch.

## Base and boosted APY

- **Base APY:** inflation and MEV rewards at 0% commission, measured over the latest 9 epochs.
- **Boosted APY:** base APY plus block rewards shared back at the highest standard tier. The rate depends on the amount staked.

## Looping APY

`staking APR + (staking APR - SOL borrow APY) x 9`

This is JapanSOL on Jupiter Lend at 10x leverage, using live rates from Jupiter. The borrow APR is compounded daily. When the borrow rate exceeds the staking APR, the result falls below the staking APR.

## Validator metrics

Commission, uptime, skip rate, stake and Wiz Score come from [Stakewiz](https://stakewiz.com/validator/8zuMRTXThoPTTPLLvaiKiJshLLCqGMt9BdRjjCL19xBc).

- **Commission and Wiz Score:** compared with the cluster median.
- **Uptime and skip rate:** compared with the stake-weighted cluster average.
- **Wiz Score rank:** among validators with at least 500,000 SOL.

## Highest yield on MPC wallet platforms

Dawn Labs charges 0% inflation commission and 0% MEV commission. Other validators available on Utila and Fireblocks, such as Figment and Kiln, charge higher commission rates.
