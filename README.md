# Wakanda Elections – web app

A web app for voting in a fictional election on the Ethereum blockchain. Visitors connect a crypto wallet, choose a candidate and cast one vote, which is stored in a smart contract.

Built in 2022. The contracts are in a separate repository: [wakandaElections_api](https://github.com/AlexCoja/wakandaElections_api).

## Features

- Connect with MetaMask or WalletConnect, and stay connected after a page reload
- A clear message when the wallet is on an unsupported network
- List of candidates loaded from an API
- One vote per wallet, enforced by the smart contract
- WKND token balance check before voting, with a page for requesting tokens
- Current top three candidates, read from the contract
- Notifications for successful and failed transactions

## Built with

- **Next.js 12**, **React 18** and **TypeScript**
- **styled-components** for styling
- **web3-react**, **ethers.js** and **web3.js** for wallets and contracts

## Project status

This is a demo project from 2022 and is no longer maintained. It was made for the Ropsten and Rinkeby test networks, which have both been shut down, and the API with the candidates is offline. The app still starts and the pages open, but the candidate list stays empty and voting needs a new deployment.

## Run it locally

You need **Node.js 16** and Yarn. The app does not start on the newest Node.js versions.

1. Install the packages:

   ```bash
   yarn install
   ```

2. Create a file called `.env.local` with your own values:

   ```bash
   NEXT_PUBLIC_RPC_URL_3=   # RPC address of the network with the contracts
   NEXT_PUBLIC_RPC_URL_4=   # RPC address of a second network
   NEXT_PUBLIC_BASE_URL=    # API that returns the candidates at /list
   ```

3. Start the app and open [http://localhost:3000](http://localhost:3000):

   ```bash
   yarn dev
   ```

To vote again, deploy the contracts to a network that is still active. Then update the contract addresses in `blockchain/` and `src/common/constants/contract.ts`, and the supported networks in `src/common/hooks/use-wallet-connect/`.

The API should answer in this format:

```json
{ "candidates": [{ "name": "Name", "age": 40, "cult": "Group" }] }
```

## Project structure

```
blockchain/        Contract sources, ABIs and web3 instances
pages/             Wallet connection, elections and token request pages
src/common/        Hooks, services, constants and helpers
src/components/    Shared interface components
```

## Known limitations

- `yarn build` stops on a type error in `use-contract.hook.ts`, so the app only runs in development mode.
- There are no automated tests.

## Author

**Aleksandar Ličanin** – [aleksandarlicanin.com](https://www.aleksandarlicanin.com) · [LinkedIn](https://www.linkedin.com/in/aleksandar-li%C4%8Danin-3aaa21164/)
