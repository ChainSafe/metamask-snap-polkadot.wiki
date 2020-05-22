Welcome to Polkadot snap wiki!

Polkadot [snap (plugin)](https://github.com/MetaMask/metamask-snaps-beta/wiki) enables [Polkadot network](https://polkadot.network/) inside Metamask and by doing this providing Polkadot DAPPs easy integration with Metamask.

> Wiki covers snap architecture and integration steps, as well as detailed API documentation.

##### Contents  

* [Architecture](#architecture)  
* [Integration](#integration)
* [API documentation](https://github.com/NodeFactoryIo/metamask-snap-polkadot/wiki/API-Documentation)

## Architecture

Metamask Polkadot snap is enabled through [metamask-polkadot-adapter](https://www.npmjs.com/package/@nodefactory/metamask-polkadot-adapter). The procedure is represented in the diagram below and described in more detail inside [integration steps](#integration).

[[/images/metamask-polkadot-snap.png|Arhitecture overview]]

Once snap is installed, a new Polkadot account is generated. Account details as _address_, _public key_, and _balance_ can be obtained through [Metamask Snap API](https://github.com/NodeFactoryIo/metamask-snap-polkadot/wiki/API-Documentation).

## Integration

### Prerequisites

- Add [metamask-polkadot-adapter](https://www.npmjs.com/package/@nodefactory/metamask-polkadot-adapter) package to your project.

`npm i @nodefactory/metamask-polkadot-adapter`

- [_Optional_] Add [types for the adapter](https://www.npmjs.com/package/@nodefactory/metamask-polkadot-types) to your project in case you will interact with snap specific API.

`npm i @nodefactory/metamask-polkadot-types`

---

To integrate _Polkadot Metamask Snap_ inside your DAPP you must:

1) **Inject snap as web3 provider** by calling `injectMetamaskPolkadotSnapProvider()` from `@nodefactory/metamask-polkadot-adapter` package. This will list snap inside `window.injectedWeb3["metamask-polkadot-snap"]`

2) **Enable snap** by calling `await web3Enable('my cool dapp')` from package `@polkadot/extension-dapp`

3) **Fetch Metamask extension** by its name`metamask-polkadot-snap`. Invoke and await `web3FromSource` function from `@polkadot/extension-dapp` package and provide it with extension name. Example below:

```ts
const metamaskPolkadotExtension = await web3FromSource("metamask-polkadot-snap");
```

4) **Invoke Metamask Snap API**.

After fetching metamask snap provider, you can use it as `InjectedMetamaskExtension` ([see Architecture overview for details](#architecture)), API can be obtained by invoking `getMetamaskSnapApi` function. See [API documentation](https://github.com/NodeFactoryIo/metamask-snap-polkadot/wiki/API-Documentation) for more details.

It is important to note that **first step in using `MetamaskSnapApi` is setting up configuration** trough [`setConfiguration`](https://github.com/NodeFactoryIo/metamask-snap-polkadot/wiki/API-Documentation) function. If the configuration is not set, API will fallback to predefined configuration for **westend** network.
