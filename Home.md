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

After fetching metamask snap provider, you can use it as `InjectedMetamaskExtension` ([see Arhitecture overview for details](#architecture)), API can be obtained by invoking `getMetamaskSnapApi` function. See [API documentation](#metamask-snap-API) for more details.

It is important to note that **first step in using `MetamaskSnapApi` is setting up configuration** trought [`setConfiguration`](#metamask-snap-api) function. If configuration is not set, API will fallback to predefined configuration for **westend** network.

## Metamask Snap API

<!--- setConfiguration -->
<details>
  <summary>
    <b>setConfiguration</b>
  </summary>
  <p></p>

  ```ts
  setConfiguration(configuration: SnapConfig):Promise<void>
  ```

  Configures snap for the specific network. It is possible to send custom configuration or select one from a set of predefined configurations by defining specific `networkName`.

  Currently, there are two predefined configurations for _kusama_ and _westend_ networks. If selecting a predefined configuration only `networkName` field is required.

  ```ts
  interface SnapConfig {
    networkName: string; // predefined: "kusama" and "westend"
    wsRpcUrl?: string;
    addressPrefix?: number;
    unit?: UnitConfiguration;
  }
  ```

  It is also possible to choose a predefined configuration and only change some specific properties. In the example `SnapConfig` below we selected predefined configuration for _kusama_ network and only changed URL for RPC endpoint (`wsRpcUrl`), all other properties will be same as in predefined configuration for _kusama_ network.

  ```ts
  {
    networkName: "kusama",
    wsRpcUrl: "custom.rpc.url"
  }
  ```

</details>

---

<!--- getLatestBlock -->
<details>
  <summary>
    <b>getLatestBlock</b>
  </summary>
  <p></p>

  ```ts
    getLatestBlock(): Promise<BlockInfo>
  ```

  Returns basic info on the latest included block. Info contains block hash and block number, as `BlockInfo`.

  ```ts
  interface BlockInfo {
    hash: string;
    number: string;
  }
  ```

</details>

### Account

<!--- getPublicKey -->
<details>
  <summary>
    <b>getPublicKey</b>
  </summary>
  <p></p>

  ```ts
  getPublicKey(): Promise<string>
  ```

  Returns the public key for the generated account.

</details>

---

<!--- getBalance -->
<details>
  <summary>
    <b>getBalance</b>
  </summary>
  <p></p>

  ```ts
  getBalance(): Promise<string>
  ```

  Returns balance for the generated account.

</details>

---

<!--- exportSeed -->
<details>
  <summary>
    <b>exportSeed</b>
  </summary>
  <p></p>

  ```ts
  exportSeed(): Promise<string>
  ```

  Returns seed used for generating an account.

  _This method will invoke Metamask prompt to confirm action_

</details>

---

### Transaction

Sending transaction is a three-step process (generate payload, generate signature and send transaction). `InjectedSigner` is used to generate a signature for payload [as shown in Architecture overview](#architecture). For a showcase of sending a transaction, see [example code](#send-transaction)

<!--- generateTransactionPayload -->
<details>
  <summary>
    <b>generateTransactionPayload</b>
  </summary>
  <p></p>

  ```ts
  generateTransactionPayload(amount: string | number, to: string): Promise<TxPayload>
  ```

  Generates transaction payload for sending `amount` of units to address `to`.
  
  Unit is always defined with current [configuration](#metamask-snap-API) (e.g. if _kusama_ predefined configuration is selected then `amount` defines the quantity of KSM tokens that are being sent).

</details>

---

<!--- send -->
<details>
  <summary>
    <b>send</b>
  </summary>
  <p></p>

  ```ts
  send(signature: string, txPayload: TxPayload): Promise<string>
  ```

  Sends transaction defined with `txPayload` and `signature`. See [example code](#send-transaction) for creating and sending transaction

</details>

---

<!--- getAllTransactions -->
<details>
  <summary>
    <b>getAllTransactions</b>
  </summary>
  <p></p>

  ```ts
  getAllTransactions(address?: string): Promise<unknown>
  ```

  Returns historic data about transactions for provided `address` or for a generated account if `address` is omitted. Data is retrieved from [Polkascan](https://polkascan.io/).

</details>

---

### Event API

To use event API, first, it must be fetched by calling and awaiting `async` function `getEventApi`.

<!--- getEventApi -->
<details>
  <summary>
    <b>getEventApi</b>
  </summary>
  <p></p>

  ```ts  
    getEventApi(): Promise<PolkadotApi>
  ```

</details>
<p></p>

Resolved `PolkadotApi` defines methods for subscribing on specific Polkadot events as described below:

---

```ts
subscribeToBalance(callback: PolkadotEventCallback): void
```

Subscribe to balance changes for the generated account. Provided `callback` will be called on balance change with `string` argument representing new balance.

---

```ts
unsubscribeFromBalance(callback: PolkadotEventCallback): void
```

Unsubscribe specific `callback`, provided as an argument, from listening on balance change for the generated account.

---

```ts
unsubscribeAllFromBalance(): void
```

Unsubscribe all registered callbacks listening on balance change for the generated account.

---

```ts
subscribeToTxStatus(hash: HexHash, onIncluded: TxEventCallback, onFinalized?: TxEventCallback): void
```

Subscribe callbacks to transaction statuses _inBlock_ ( `onIncluded` ) and _onFinalized_ ( `onFinalized` ). Transaction hash is provided as a hex string. 

The second callback for _onFinalized_ status can be omitted.

## Metamask snap API usage examples

### Send transaction

```ts
const amount = "1000000000";
const recipient = "5DW5CXHWbM13Az7aetLQVUEviNq8WeXFQanHNPVMmzyRYKvX";

// get injected extension
const provider = await getInjectedMetamaskExtension();
if(provider) {
  // fetch metamask polkadot snap API
  const api = await provider.getMetamaskSnapApi();

  // send transaction
  const txPayload = await api.generateTransactionPayload(amount, recipient);
  const signedTx = await provider.signer.signPayload(txPayload.payload);
  const txHash = await api.send(signedTx.signature, txPayload);

  // subscribe to transaction events
  const polkadotEventApi = await api.getEventApi();
  // handleTransactionIncluded and handleTransactionFinalized are callbacks defined somewhare outside this code
  polkadotEventApi.subscribeToTxStatus(txHash, handleTransactionIncluded, handleTransactionFinalized);
}
```
