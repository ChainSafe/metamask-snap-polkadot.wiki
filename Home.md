![](https://github.com/chainsafe/metamask-snap-polkadot/workflows/ci/badge.svg)
![](https://img.shields.io/github/issues-raw/chainsafe/metamask-snap-polkadot)
![](https://img.shields.io/github/license/chainsafe/metamask-snap-polkadot)

The Polkadot Wallet snap extends MetaMask capabilities to include support for
Polkadot, Kusama, and other Substrate- and FRAME-based blockchains in the
Polkadot ecosystem.

> This wiki covers the Polkadot Wallet snap [architecture](#architecture),
> [integration steps](#integration) and detailed
> [API documentation](https://github.com/ChainSafe/metamask-snap-polkadot/wiki/API-Documentation)
> for dApp developers. There is also a
> [usage guide](https://github.com/ChainSafe/metamask-snap-polkadot/wiki/Example-dApp-Usage)
> for the [example dApp](https://polkadot.snap.chainsafe.io/).

## What Are Snaps?

> Snaps allow developers to safely extend the capabilities of MetaMask. A snap
> is a program that MetaMask runs in an isolated environment that can customize
> the wallet experience.
>
> For example, a snap can add new APIs to MetaMask, add support for different
> blockchain protocols, or modify existing functionality using internal APIs.
> Snaps are a new way to create web3 end-user experiences by modifying MetaMask
> in ways that were impossible before 🚀

Learn more about snaps from the
[official MetaMask documentation](https://docs.metamask.io/snaps/).

##### Contents

- [Snap Architecture](#architecture)
- [dApp Integration](#integration)
- [API Documentation](https://github.com/ChainSafe/metamask-snap-polkadot/wiki/API-Documentation)
- [Example dApp Usage Guide](https://github.com/ChainSafe/metamask-snap-polkadot/wiki/Example-dApp-Usage)
- [Exporting Snap Account](https://github.com/ChainSafe/metamask-snap-polkadot/wiki/Exporting-Snap-Account)

## Architecture

The MetaMask Polkadot Wallet snap is enabled through the
[metamask-polkadot-adapter](https://www.npmjs.com/package/@chainsafe/metamask-polkadot-adapter).
The procedure is represented in the diagram below and described in more detail
inside [integration steps](#integration).

[[/images/metamask-polkadot-snap.png|Arhitecture overview]]

Once the snap is installed, a new Polkadot account is generated. Account details
such as _address_, _public key_, and _balance_ can be obtained through the
Polkadot Wallet snap
[API](https://github.com/ChainSafe/metamask-snap-polkadot/wiki/API-Documentation).
The snap can also be used to sign transactions and submit them to the network.

## Integration

Follow these steps to add support for the Polkadot Wallet snap to your dApp.

### Steps

1. Add the
   [metamask-polkadot-adapter](https://www.npmjs.com/package/@chainsafe/metamask-polkadot-adapter)
   package to your project.

`npm i @chainsafe/metamask-polkadot-adapter`

2. [_Optional_] Add
   [types for the adapter](https://www.npmjs.com/package/@chainsafe/metamask-polkadot-types)
   to your project in case you will interact with snap specific API.

`npm i @chainsafe/metamask-polkadot-types`

3. **Enable the Polkadot Wallet snap** by calling `enablePolkadotSnap` from the
   `@chainsafe/metamask-polkadot-adapter` package.

Refer to the
[source code](https://github.com/ChainSafe/metamask-snap-polkadot/tree/master/packages/example)
of the example dApp (in particular, the
[`MetaMaskConnector` container](https://github.com/ChainSafe/metamask-snap-polkadot/blob/master/packages/example/src/containers/MetaMaskConnector/MetaMaskConnector.tsx)
and the
[`metamask` service](https://github.com/ChainSafe/metamask-snap-polkadot/blob/master/packages/example/src/services/metamask.ts))
for more details.
