# Technical Design

![Ledger](https://github.com/user-attachments/assets/80a9084e-9b73-4c65-9b67-e89dc18fdad7)

## Design

Ledger creates a Worker Controller that implements an Internal Worker Process
(IWP) that will host the Transport Implementation.

## IPC

- HEARTBEAT
- SET_PACKAGE
- HANDLE
- ENSURE
- INTERNAL_ERROR

## Worker Controller

The Worker Controller will create a IWP configured for a https://jsr.io/ package
or a relative path in `developerMode`. The Worker Controller dispatches
HEARTBEAT, SET_PACKAGE, and HANDLE to the IWP.

### IPC SET_PACKAGE

IPC SET_PACKAGE is sent once to the IWP when created. IWP will send IPC
SET_PACKAGE to the Worker Controller to acknowledge.

```ts
this.worker.postMessage({
  op: TransportOp.SET_PACKAGE, // OpCode
  package: "jsr:@scope/package", // JSR Package or Absolute File Path (via URL).
  options: { // Ledger Transport Options
    developerMode: false,
  },
});
```

### IPC HEARTBEAT

IPC HEARTBEAT is sent each 500ms. IPC HEARTBEAT must be received within 500ms to
the Worker Controller. IWP will respond in immediate. If a IPC HEARTBEAT is not
received, the IWP will be reset.

```ts
this.worker?.postMessage({
  op: TransportOp.HEARTBEAT,
});
```

### HANDLE

IPC HANDLE is sent when a TransportHandleMessage is dispatched by the Ledger API
to the Worker Controller. `args` must be handled appropriately by the Transport
Implementation and are forward-only, subject to IPC Clone Support. Symbols are
not supported.

```ts
this.worker?.emit({
  op: TransportOp.HANDLE,
  ensure: StringUUID, // `ensure` is not provided unless `ensureMode.enabled` is true. (See Below)
  level: Level,
  date: Date,
  message: string,
  args: unknown[],
});
```

### ENSURE

> [!NOTE]
> This is not yet implemented. This will be made available post 1.0.0 release as
> a disabled-by-default implementation.

IPC ENSURE must be responded if `ensureMode.enabled` is `true` from a IPC HANDLE
within 10000ms. IPC HANDLE will be posted to the IWP up to
`ensureMode.maxRetryCount` until discarded. IPC ENSURE will queue up to a max of
`ensureMode.maxQueueSize` and discard excess missed messages to reduce memory
footprint. IWP must acknowledge

This mode will enable critical applications to not miss logging events due to
disconnects or internal exceptions.

## Internal Worker Process (IWP)

The Internal Worker Process (IWP) is created by the Worker Controller to manage
and consume events outside of the main event loop.

### IPC HEARTBEAT

IPC HEARTBEAT will be sent in immedate upon IPC HEARTBEAT from Worker
Controller.

### IPC SET_PACKAGE

IPC SET_PACKAGE will be used to configure the state of the IWP and the
Transport. IPC SET_PACKAGE will be sent back to the Worker Controller upon
initialization.

### IPC HANDLE

IPC HANDLE will be forwarded to the Transport. IPC ENSURE must returned to the
Worker Controller within 10000ms. Long-running requests should not enable
`ensureMode` or acknowledge upon reciept instead of process.
