# Polkadot snap documentation

**TODO** Short description

## Arhitecture

[[/images/metamask-polkadot-snap.png|Arhitecture overview]]

**TODO** Arhitecture overview

## API


```ts
  addPolkadotAsset(): Promise<void>
```

Adds polkadot asset (token) to metamask based on current selected network and generated account.

---

```ts
  getPublicKey(): Promise<string>
```

Returns generated public key.

---

```ts
  getBalance(): Promise<string>
```

---

```ts
  exportSeed(): Promise<string>
```

---

```ts
  getLatestBlock(): Promise<BlockInfo>
```

---

```ts
  setConfiguration(configuration: SnapConfig):Promise<void>;
```

---

```ts
  getAllTransactions(address?: string): Promise<unknown>
```

---

```ts
  send(signature: string, txPayload: TxPayload): Promise<string>
```

---

```ts
  generateTransactionPayload(amount: string | number, to: string): Promise<TxPayload>
```

---

```ts  
  getEventApi(): Promise<PolkadotApi>
```

[See event API](#event-API)

---

### Event API

```ts
subscribeToBalance(callback: PolkadotEventCallback): void
```

```ts
unsubscribeFromBalance(callback: PolkadotEventCallback): void
```

```ts
unsubscribeAllFromBalance(): void
```

```ts
subscribeToTxStatus(hash: HexHash, onIncluded: TxEventCallback, onFinalized?: TxEventCallback): void
```

## Integration

**TODO** Example integration
