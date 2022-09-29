![](https://github.com/chainsafe/metamask-snap-polkadot/workflows/ci/badge.svg)
![](https://img.shields.io/github/issues-raw/chainsafe/metamask-snap-polkadot)
![](https://img.shields.io/github/license/chainsafe/metamask-snap-polkadot)

This project extends Metamask capabilities to include support for Polkadot,
Kusama, and other Substrate- and FRAME-based blockchains in the Polkadot
ecosystem.

> This wiki covers snap architecture, as well as integration steps and detailed
> API documentation for dApp developers.

## What Are Snaps?

> Snaps is a system that allows anyone to safely extend the capabilities of
> MetaMask. A snap is a program that [Metamask runs] in an isolated environment
> that can customize the wallet experience.
>
> For example, a snap can add new APIs to MetaMask, add support for different
> blockchain protocols, or modify existing functionality using internal APIs.
> Snaps is a new way to create web3 end user experiences, by modifying MetaMask
> in ways that were impossible before.

Learn more about snaps from the
[official Metamask documentation](https://docs.metamask.io/guide/snaps.html).

**As of 2022-10-01, snaps are only supported in
[Metamask's developer build, Flask](https://metamask.io/flask/).**

##### Contents  

* [Architecture](#architecture)  
* [Integration](#integration)
* [API documentation](https://github.com/NodeFactoryIo/metamask-snap-polkadot/wiki/API-Documentation)

## Architecture

Metamask Polkadot snap is enabled through the [metamask-polkadot-adapter](https://www.npmjs.com/package/@chainsafe/metamask-polkadot-adapter). The procedure is represented in the diagram below and described in more detail inside [integration steps](#integration).

[[/images/metamask-polkadot-snap.png|Arhitecture overview]]

Once the snap is installed, a new Polkadot account is generated. Account details as _address_, _public key_, and _balance_ can be obtained through [Metamask Snap API](https://github.com/ChainSafe/metamask-snap-polkadot/wiki/API-Documentation). The snap can also be used to sign transactions and submit them to the network.

## Integration

### Prerequisites

- Add the [metamask-polkadot-adapter](https://www.npmjs.com/package/@chainsafe/metamask-polkadot-adapter) package to your project.

`npm i @chainsafe/metamask-polkadot-adapter`

- [_Optional_] Add [types for the adapter](https://www.npmjs.com/package/@chainsafe/metamask-polkadot-types) to your project in case you will interact with snap specific API.

`npm i @chainsafe/metamask-polkadot-types`

---

To integrate _Polkadot Metamask Snap_ inside your dApp you must:

1) **Inject snap as web3 provider** by calling `injectMetamaskPolkadotSnapProvider()` from the `@chainsafe/metamask-polkadot-adapter` package. This will list snap inside `window.injectedWeb3["metamask-polkadot-snap"]`

2) **Enable snap** by calling `await web3Enable('my cool dapp')` from package `@polkadot/extension-dapp`

3) **Fetch Metamask extension** by its name`metamask-polkadot-snap`. Invoke and await `web3FromSource` function from `@polkadot/extension-dapp` package and provide it with extension name. Example below:

```ts
const metamaskPolkadotExtension = await web3FromSource("metamask-polkadot-snap");
```

4) **Invoke Metamask Snap API**.

After fetching Metamask snap provider, you can use it as `InjectedMetamaskExtension` ([see Architecture overview for details](#architecture)), API can be obtained by invoking `getMetamaskSnapApi` function. See [API documentation](https://github.com/ChainSafe/metamask-snap-polkadot/wiki/API-Documentation) for more details.

It is important to note that **the first step in using `MetamaskSnapApi` is setting up configuration** through the [`setConfiguration`](https://github.com/ChainSafe/metamask-snap-polkadot/wiki/API-Documentation) function. If the configuration is not set, the API will fallback to the predefined configuration for the **Westend** network.
