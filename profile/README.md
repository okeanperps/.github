# Okean Perps

Permissionless perpetual markets for tokens, priced from on-chain pool prices, with isolated margin
in a dollar stablecoin.

[www.okeanperps.com](https://www.okeanperps.com) · [X](https://x.com/okeanperps)

## Networks

| Network | Chain ID | Gas token | Margin token |
| --- | --- | --- | --- |
| Robinhood Chain | 4663 | ETH | USDG |
| Elysium | 99901 | HYPE | USDC |

Each network is a separate deployment with its own contracts and accounts; nothing moves between
them. Addresses and ABIs are in
[okean-perps-deployments](https://github.com/okeanperps/okean-perps-deployments).

## Repositories

| Repository | What it is |
| --- | --- |
| [okean-perps](https://github.com/okeanperps/okean-perps) | The contracts, web app, keeper and indexer |
| [okean-perps-sdk](https://github.com/okeanperps/okean-perps-sdk) | TypeScript SDK for reading markets and trading |
| [okean-perps-deployments](https://github.com/okeanperps/okean-perps-deployments) | Contract addresses and ABIs for each network, as an npm package |
| [okean-perps-brand](https://github.com/okeanperps/okean-perps-brand) | Logo, wordmark, colours and usage rules |
