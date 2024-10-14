# Technical Design

![Ledger](https://github.com/user-attachments/assets/80a9084e-9b73-4c65-9b67-e89dc18fdad7)

## Design

Ledger creates a Worker Controller that implements an Internal Worker Process (IWP) that will host the Transport Implementation.

## IPC
- HEARTBEAT
- SET_PACKAGE
- HANDLE
- ENSURE
- INTERNAL_ERROR

## Worker Controller

The Worker Controller will create a worker from https://jsr.io/ or a relative path in `developerMode`. The Worker Controller dispatches HEARTBEAT, SET_PACKAGE, and HANDLE.

### IPC SET_PACKAGE

IPC SET_PACKAGE is sent once upon initialization of the Internal Worker. It will be sent back to the Worker Controller as a IPC SET_PACKAGE.

```ts
this.worker.postMessage({
  op: TransportOp.SET_PACKAGE, // OpCode
  package: 'jsr:@scope/package', // JSR Package or Absolute File Path (via URL). 
  options: { // Ledger Transport Options
    developerMode: false,
  },
});
```

### IPC HEARTBEAT

IPC HEARTBEAT is sent each 500ms. IPC HEARTBEAT must be received 500ms to the Worker Controller. The Internal Worker will response immediately as resources are available, and again after 50ms. If a IPC HEARTBEAT is missed, the Internal Worker will be reset.

```ts
this.worker?.postMessage({
  op: TransportOp.HEARTBEAT,
});
```

### HANDLE

IPC HANDLE is sent when a Ledger Log Event is dispatched. This will send a Payload Request via IPC. The Message and Args

```ts
this.worker?.emit({
  op: TransportOp.HANDLE,
  ensure: StringUUID, // `ensure` is not provided unless `ensureMode` is enabled. (See Below)
  level: Level,
  date: Date,
  message: string,
  args: unknown[],
});
```

### ENSURE

> [!NOTE]
> This is not yet implemented. This will be made available in the future as a disabled-by-default implementation.

IPC ENSURE is an expected response if `ensureMode` is enabled after a IPC HANDLE. The IPC ENSURE must be returned within 10000ms. IPC HANDLE will be posted up to `ensureMode.maxRetries` until discarded. IPC ENSURE will queue up to a max of `ensureMode.maxQueueSize` and discard excess missed messages to limit footprint.


