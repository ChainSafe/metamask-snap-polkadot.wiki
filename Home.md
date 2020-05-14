# Polkadot snap documentation

**TODO** Short description

## Arhitecture

parts of solution: snap and adapter

[[/images/metamask-polkadot-snap.png|Arhitecture overview]]

**TODO** Arhitecture overview

account generation

## API

<!--- setConfiguration -->
<details>
  <summary>
    <b>setConfiguration</b>
  </summary>
  <p></p>

  ```ts
  setConfiguration(configuration: SnapConfig):Promise<void>
  ```

  Configures snap for specific network. It is possible to send custom configuration or select one from set of predefined configurations by defining specific `networkName`.

  Currently there are two predefined configurations for _kusama_ and _westend_ networks. If selecting predefined configuration only `networkName` field is required.

  ```ts
  interface SnapConfig {
    networkName: string; // predefined: "kusama" and "westend"
    wsRpcUrl?: string;
    addressPrefix?: number;
    unit?: UnitConfiguration;
  }
  ```

  It is also possible to choose predefined configuration and only change some specific property. In example `SnapConfig` below we selected predefined configuration for _kusama_ network and only changed URL for RPC endpoint (`wsRpcUrl`), all other properties will be same as in predefined configuration for _kusama_ network.

  ```ts
  {
    networkName: "kusama",
    wsRpcUrl: "custom.rpc.url"
  }
  ```

</details>

---

<!--- addPolkadotAsset -->
<details>
  <summary>
    <b>addPolkadotAsset</b>
  </summary>
  <p></p>

  ```ts
  addPolkadotAsset(): Promise<void>
  ```

  Adds polkadot asset (token) to metamask based on current selected network and generated account.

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

  Returns basic info on latest included block, block hash and block number, as `BlockInfo`.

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

  Returns public key for generated account.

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

  Returns balance for generated account.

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

  Returns seed used for generating account.

  _This method will invoke Metamask prompt to confirm action_

</details>

---

### Transaction

Sending transaction is a three step process (generate payload, generate signature, send transaction). `InjectedSigner` is used to generate signature for payload [as shown in Arhitecture overview TODO](). For example of sending transaction [see ...TODO]()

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
  
  Unit is always defined with current [configuration](#api) (e.g. if _kusama_ predefined configuration is selected than `amount` defines quantity of KSM tokens that are beeing sent).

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

</details>

---

### Event API

To use event API, first it must be fetched by calling and awaiting `async` function `getEventApi`.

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

Subscribe to balance changes for generated account. Provided `callback` will be called on balance change with `string` argument representing new balance.

---

```ts
unsubscribeFromBalance(callback: PolkadotEventCallback): void
```

Unsuscribe specific `callback`, provided as argument, from beeing invoked on balance change.

---

```ts
unsubscribeAllFromBalance(): void
```

Unsuscribe all registered callbacks listening on balance change.

---

```ts
subscribeToTxStatus(hash: HexHash, onIncluded: TxEventCallback, onFinalized?: TxEventCallback): void
```

Subscribe callbacks to transaction statuses `inBlock` ( _onIncluded_ ) and `onFinalized` ( _onFinalized_ ). Transaction hash is provided as hex string. Second callback for _onFinalized_ status can be omited.

## Integration

To integrate _Polkadot Metamask Snap_ inside your DAPP you must:

1) **Inject adapter** by calling `injectMetamaskPolkadotSnapProvider()` from `@nodefactory/metamask-polkadot-adapter` package.

2) **Install snap** by calling `await web3Enable('my cool dapp')` from package `@polkadot/extension-dapp`

3) **Fetch metamask extension**. First get all extensions by awaiting promise `web3EnablePromise` from `@polkadot/extension-dapp` package and than find `metamask-polkadot-snap` extension. Example below:

```ts
const extensions = await web3EnablePromise;
const metamaskPolkadotExtension = extensions.find(item => item.name === "metamask-polkadot-snap")
```

4) **Invoke metamask snap API**.


### Metamask snap API usage example: send Transaction
