# Polkadot snap documentation

**TODO Short description**

## Architecture

Metamask Polkadot snap is enabled through [metamask-polkadot-adapter](https://www.npmjs.com/package/@nodefactory/metamask-polkadot-adapter). The procedure is represented on the diagram below and described in more detail inside [integration steps](#integration).

[[/images/metamask-polkadot-snap.png|Arhitecture overview]]

**TODO account generation paragraph**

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

3) **Fetch Metamask extension**. First get all extensions by awaiting promise `web3EnablePromise` from `@polkadot/extension-dapp` package and than find `metamask-polkadot-snap` extension. Example below:

```ts
const extensions = await web3EnablePromise;
const metamaskPolkadotExtension = extensions.find(item => item.name === "metamask-polkadot-snap")
```

4) **Invoke Metamask Snap API**.

After fetching metamask snap provider, you can use it as `InjectedMetamaskExtension` ([see Arhitecture overview for details](#architecture)), API can be obtained by invoking `getMetamaskSnapApi` function. See [API documentation](https://github.com/NodeFactoryIo/metamask-snap-polkadot/wiki/API-Documentation) for more details.

It is important to note that **first step in using `MetamaskSnapApi` is setting up configuration** trought [`setConfiguration`](#metamask-snap-api) function. If configuration is not set, API will fallback to predefined configuration for **westend** network.
