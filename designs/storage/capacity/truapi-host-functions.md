# TrUAPI Host Functions

|                 |                   |
| --------------- | ----------------- |
| **Start Date**  | 2026-09-08        |
| **Description** | Host functions needed for Products to interact with Capacity |
| **Authors**     | Francisco Aguirre |
| **Relates to**  | [Personhood Free Tier](./personhood-free-tier.md), [Storage Manager Product](./storage-manager-product.md), [TrUAPI RFCs](https://github.com/paritytech/truapi/tree/main/docs/rfcs) |

## Summary

Products will want to use Capacity to store images, videos, and other large data.
Products only reach User Agents and the outside world through the TrUAPI, so they need new host functions to use Capacity.
This document proposes those functions.

To a Product, Capacity looks like a filesystem.
It stores a file at a path, reads a file by path, lists its paths, and removes a path.
The User Agent keeps the file tree in the Product's bucket, so the Product never deals with providers, agreements, data roots, or leaves, and finds the same files from every device.

Capacity has two funding paths, and they need different TrUAPI methods:

- Sponsored (free tier): follows RFC-0010 exactly, with Capacity taking the place of Levity.
- Paid: the Product states the plan it wants with `set_plan`: how many bytes, and until when.
  It can first ask what that plan costs with `quote_plan`, which returns the price from the provider the User Agent would use.
  The User Agent works out which agreement operations reach that plan, asks the user to approve the price, and moves the funds to Asset Hub.

Once its contents are agreed, this design will be moved to a TrUAPI RFC, since that is where host functions are specified.
The design stays here and will link to the RFC once it is published.

## Key decisions

Decided:

- Capacity gets its own `remoteStorage` namespace instead of sitting behind `submit_preimage`. See [Alternative 1](#1-route-submit_preimage-to-capacity).
- Products see a file tree, not a blob store, kept by the User Agent in the `storage-formats` layout. See [Alternative 2](#2-a-blob-store).
- The root directory is always the bucket's last leaf, so a second device finds the files with no contract or pointer. See [The file tree](#the-file-tree) and [Alternative 3](#3-products-keep-a-pointer-in-a-contract).
- `store` is one call that takes a source handle and streams. See [Alternative 4](#4-a-multi-stage-upload-api).
- Products state a target plan, and the User Agent works out the agreement operations. See [Alternative 5](#5-purchasebytes-duration).
- The user picks providers, not the Product. See [Alternative 6](#6-products-choose-their-providers) and [Storage Manager Product](./storage-manager-product.md).
- Dedicated host functions rather than the generic `chain.*` functions. See [Alternative 7](#7-use-the-chain-functions).
- Paid storage goes through `set_plan` and the RFC-0006 consent UI, not through the RFC-0010 allowance. See [Alternative 8](#8-extend-the-rfc-0010-allowance-to-cover-paid-buckets).
- One bucket per Product. See [Alternative 9](#9-several-products-share-one-bucket).
- Writes from several devices are ordered by check-and-retry, not merged. See [Several devices](#several-devices).

Open (see [Unresolved Questions](#unresolved-questions)):

- Whether the free tier and paid paths stay separate, or become one routine that opens or extends a bucket whatever funds it.
- How the `store` source handle and `read` chunks cross the iframe bridge, and how many messages that takes.
- Whether providers offer a conditional commit, which would replace check-and-retry.
- Whether the User Agent batches concurrent stores into one file tree update.
- Whether `read` checks the root against the chain, through a verified-read client shared with [Serving `.dot` sites](./serving-dot-sites.md).
- Where the allowance account's PGAS comes from, and how to remove the People Chain to Asset Hub hop.
- Whether the file tree's concurrency and space reclamation move to a `storage-formats` design, leaving only the API in the RFC.

## Motivation

Levity was built for ephemeral storage, and renewals were added later because Products needed them.
Even with renewals, Levity's quotas are small.
Many Products cannot be built without a storage solution that scales, and Capacity is that solution.
The [Personhood Free Tier](./personhood-free-tier.md) design gives Capacity a free tier so it can replace Levity.
Without TrUAPI changes, Products still cannot reach it.

Products like a photo library or a drive keep a mutable set of files, not a pile of blobs.
They need to find their library from a second device, replace a file, and remove one.
If the API only stored blobs, every such Product would build its own index and its own way to find it, usually a contract with its own chain access and gas.

### Goals

- Writing a file is as simple as `submit_preimage` is for Levity.
- Products do not need to know about providers, agreements, data roots, or leaves.
- A Product finds its files from any of the user's devices.
- Uploads of any size stream, with progress and cancellation.
- Products can use Capacity's free tier.
- Products can see their plan and pay for more storage.
- Each Product has one bucket.

### Non-goals

- Letting Products choose their providers. See [Alternatives Considered](#alternatives-considered).
  The user chooses them, in the [Storage Manager Product](./storage-manager-product.md).
- Replication. Free tier buckets have no replicas in v1, and purchasing replicas is a [future direction](#future-directions-and-related-material).
- Recurring payments.
- Sharing files with other users or other Products.
  A Product reads only its own bucket, so v1 cannot share an album with someone else.
- Merging concurrent writes. Writes from several devices are ordered, not merged. See [Several devices](#several-devices).

## Stakeholders

- TrUAPI team
- Storage team (Levity, Capacity)
- Mobile team (Polkadot App)
- Applied Engineering (Polkadot Web, Polkadot Desktop)

## Explanation

### Terminology

- **Product**: an application running inside a User Agent and talking to it through the TrUAPI.
- **User Agent**: Polkadot App, Polkadot Web, or Polkadot Desktop. The TrUAPI RFCs call it the host.
- **Allowance account**: the per-Product account that RFC-0010 hands out with an allowance. It owns the Product's bucket and signs its agreements. Products never see its key.
- **Path**: a `/`-separated file name inside the Product's bucket, such as `/albums/2026/beach.jpg`.
- **File tree**: the directories and files the User Agent keeps in the bucket, in the [`storage-formats`](https://github.com/paritytech/web3-storage/tree/dev/clients/storage-formats) layout.
- **Plan**: the bytes a Product may store and the date it is funded until, whether sponsored or purchased.

Bucket, storage agreement, checkpoint, MMR leaf, `start_seq`, `MaxChunkSize`, `expires_at`, `establish_storage_agreement`, `top_up_agreement`, `extend_agreement`, and `end_agreement` are defined in the canonical Capacity design, linked under [References](#prior-art-and-references).
They appear in this design only to say what the User Agent does. Products never see them.

### API changes at a glance

The functions form one new trait, `RemoteStorage`, exposed to Products as `truapi.remoteStorage`.
The name keeps it apart from the existing `LocalStorage` trait (`truapi.localStorage`).
Wire ids follow [RFC-0027](https://github.com/paritytech/truapi/blob/main/docs/rfcs/0027-wire-message-type-byte.md): one id per trait, one id per method within it.

```rust
#[wire_trait(id = 27)]
pub trait RemoteStorage {
    /// Store a file at a path, replacing any file already there.
    /// Streams progress, then ends with `Stored`.
    #[wire(id = 0)]
    async fn store(&self, cx: &CallContext, request: RemoteStorageStoreRequest)
        -> Subscription<RemoteStorageStoreItem, CallError<RemoteStorageStoreError>>;

    /// Stream the bytes of a file, or of a range of it.
    #[wire(id = 1)]
    async fn read(&self, cx: &CallContext, request: RemoteStorageReadRequest)
        -> Subscription<RemoteStorageReadItem, CallError<RemoteStorageReadError>>;

    /// Describe one file without reading it.
    #[wire(id = 2)]
    async fn describe(&self, cx: &CallContext, request: RemoteStorageDescribeRequest)
        -> Result<RemoteStorageFile, CallError<RemoteStorageDescribeError>>;

    /// List the Product's files, one page at a time.
    #[wire(id = 3)]
    async fn list(&self, cx: &CallContext, request: RemoteStorageListRequest)
        -> Result<RemoteStorageListResponse, CallError<RemoteStorageListError>>;

    /// Remove a file.
    #[wire(id = 4)]
    async fn remove(&self, cx: &CallContext, request: RemoteStorageRemoveRequest)
        -> Result<(), CallError<RemoteStorageRemoveError>>;

    /// The Product's current plan.
    #[wire(id = 5)]
    async fn get_plan(&self, cx: &CallContext)
        -> Result<RemoteStoragePlan, CallError<RemoteStorageGetPlanError>>;

    /// The price of a plan, without prompting the user or paying.
    #[wire(id = 6)]
    async fn quote_plan(&self, cx: &CallContext, request: RemoteStorageQuotePlanRequest)
        -> Result<RemoteStorageQuote, CallError<RemoteStorageQuotePlanError>>;

    /// Ask for a plan, paid by the user. Returns the resulting plan and the price paid.
    #[wire(id = 7)]
    async fn set_plan(&self, cx: &CallContext, request: RemoteStorageSetPlanRequest)
        -> Result<RemoteStorageSetPlanResponse, CallError<RemoteStorageSetPlanError>>;
}
```

```rust
RemoteStorageStoreRequest = {
    path: String,
    source: SourceHandle,
    length: u64,
    content_type: Option<String>,             // MIME type. None stores `application/octet-stream`.
    condition: Option<RemoteStorageCondition>, // Store only if the file is in this state.
};
RemoteStorageStoreItem = { Progress { bytes_sent: u64 }, Stored { content_root: ContentRoot } };
RemoteStorageStoreError = {
    QuotaExhausted, InvalidPath, PermissionDenied, Conflict, PreconditionFailed,
    FileTooLarge, DirectoryFull, ParentIsFile, PathIsDirectory, // See "The file tree" for the limits.
    Unknown { reason },
};
// `SourceHandle` is how the Product hands over the bytes without sending them in one message.
// See "Writing" below and Unresolved Questions.

ContentRoot = [u8; 32]; // The data root of a file's content. It changes whenever the content does.
RemoteStorageCondition = {
    Absent,                              // No file at the path.
    Matches { content_root: ContentRoot }, // The file at the path has this content root.
};

RemoteStorageReadRequest = { path: String, offset: u64, length: Option<u64> };
RemoteStorageReadItem = { offset: u64, bytes: Vec<u8> }; // One chunk of at most `MaxChunkSize` (256 KiB). The last one may be short.
RemoteStorageReadError = { NotFound, Expired, VerificationFailed, Unknown { reason } };
// `length: None` reads to the end. The stream ends after the last chunk of the range.

RemoteStorageDescribeRequest = { path: String };
RemoteStorageFile = {
    path: String,
    size: u64,
    modified: u64,            // Seconds since the Unix epoch.
    content_type: String,
    content_root: ContentRoot,
};
RemoteStorageDescribeError = { NotFound, Expired, Unknown { reason } };

RemoteStorageListRequest = {
    prefix: Option<String>,      // Only paths that start with this, such as `/albums/2026/`.
    start_after: Option<String>, // Only paths after this one. Pass the previous page's `next_start_after`.
    max_entries: Option<u32>,    // 1 to 1000, default 1000.
};
RemoteStorageListResponse = {
    files: Vec<{ path: String, size: u64, modified: u64 }>, // Sorted by path.
    next_start_after: Option<String>,                       // Some if more files match.
};
RemoteStorageListError = { Expired, Unknown { reason } };

RemoteStorageRemoveRequest = { path: String, condition: Option<RemoteStorageCondition> };
RemoteStorageRemoveError = { NotFound, PermissionDenied, Conflict, PreconditionFailed, Unknown { reason } };

RemoteStoragePlan = {
    bytes: u64,                  // The most the Product may store.
    used_bytes: u64,             // What the bucket holds now, including space not yet reclaimed.
    funded_until: Option<Timestamp>, // None if the Product has no bucket.
    sponsored: bool,             // Whether the free tier funds part of the plan.
    next: Option<{ bytes: u64, funded_until: Timestamp }>, // A smaller plan that starts when the current agreement ends.
};
RemoteStorageGetPlanError = { Unknown { reason } };

RemoteStorageQuotePlanRequest = { bytes: u64, funded_until: Timestamp };
RemoteStorageQuote = {
    price: Balance,          // What `set_plan` with the same target would charge now.
    valid_until: Timestamp,  // After this, `set_plan` may need a new quote and the price may change.
    deferred: bool,          // The target is a smaller plan, recorded as `next` and paid when the current agreement ends.
};
RemoteStorageQuotePlanError = { NoProvider, BelowUsage, Unknown { reason } };
// `NoProvider`: the Product has no bucket and no provider on the user's list accepts the terms.
// `BelowUsage`: the requested `bytes` is less than what the bucket holds, even after reclaiming space.

RemoteStorageSetPlanRequest = { bytes: u64, funded_until: Timestamp, max_price: Balance };
RemoteStorageSetPlanResponse = { plan: RemoteStoragePlan, price: Balance };
// Every `RemoteStorageQuotePlanError` variant, plus the steps after the price.
RemoteStorageSetPlanError = { PriceExceeded { quoted: Balance }, Declined, InsufficientFunds, NoProvider, BelowUsage, Unknown { reason } };
```

All types are versioned with `versioned_type!`, as every TrUAPI type is.
`Balance` is RFC-0006's `Balance`, in its fixed payment asset.
The representation of `Timestamp` is open. See [Unresolved Questions](#unresolved-questions).

`read` streams like `preimage.lookup_subscribe` and returns errors the same way, as `Subscription<Item, CallError<Error>>`.

In TypeScript:

```ts
await truapi.remoteStorage.store("/albums/2026/beach.jpg", file);   // file: Blob, File, or ReadableStream; its type is the content type
const { files, nextStartAfter } = await truapi.remoteStorage.list({ prefix: "/albums/2026/" });
const { size, contentType } = await truapi.remoteStorage.describe("/albums/2026/beach.jpg");
for await (const chunk of truapi.remoteStorage.read("/albums/2026/beach.jpg")) { /* ... */ }
await truapi.remoteStorage.remove("/albums/2026/beach.jpg");
```

RFC-0010's allocatable resources gain a variant for Capacity:

```rust
enum AllocatableResource {
    // ...existing variants. SCALE order is the wire contract, append only.
    CapacityAllowance,
}

// RFC-0010 keeps a parallel `ApAllocatableResource` for the Accounts Protocol boundary.
// It gains the same variant, and `ApAllocatedResource::CapacityAllowance` carries the
// allowance account's key, mirroring `BulletinAllowance { slot_account_key }`.
```

The variant is named after Capacity, while the existing one is named after Bulletin, the chain Levity runs on.

### The file tree

The User Agent keeps each Product's files in the [`storage-formats`](https://github.com/paritytech/web3-storage/tree/dev/clients/storage-formats) layout, which Capacity's clients already use for drives.
Directories are `DirectoryNode` blobs, and a file is its content plus a `FileManifest` blob.
The root directory is always the bucket's last leaf.

That last rule is how a second device finds the library.
The User Agent on any device derives the same allowance account, finds the bucket, reads its last leaf, and has the root.
No contract or other pointer is needed.

A bucket with no leaves is an empty file tree, so opening a bucket commits nothing.
The first `store` creates the root.

- `store` uploads the content, the new `FileManifest`, and every directory rewritten from the file up to the root, and commits them with the root last.
  Parent directories that do not exist are created.
  The manifest records the content type.
- `remove` commits the rewritten directories up to the root.
  Directories the removal leaves empty are removed too, as `storage-formats` does for S3 objects (`EmptyParents::Remove`), so the tree never holds an empty directory.
- `list` walks the directories under `prefix` and returns their files in path order, a page at a time.
- `describe` looks up the file's entry and manifest.
- `read` looks up the file's manifest and streams its content, verifying each chunk against the chunk hashes in the manifest.

Products see only files, but the tree has directories, and the format bounds them:

- A directory holds at most 1024 entries. A Product that keeps more files than that in one place must spread them over subdirectories, for example by date. `store` fails with `DirectoryFull` otherwise.
- A path segment is 1 to 256 bytes of UTF-8, with no `/`, and is not `.` or `..`. `store` fails with `InvalidPath` otherwise.
- A file has at most 65536 chunks of 256 KiB, 16 GiB in all. `store` fails with `FileTooLarge` before uploading anything.
- A path cannot be both a file and a directory. Once `/a` is a file, `/a/b` cannot be stored (`ParentIsFile`), and the reverse (`PathIsDirectory`).

A write costs the file plus the directories on its path, so its cost grows with the path's depth and the size of those directories, not with the size of the library.
Directories off the changed path keep their blobs.

#### Several devices

The file tree format assumes a single writer.
If two devices read the same root and both commit, the last commit wins and the other device's change is lost.

The User Agent prevents that.
Before it commits, it checks that the root it built on is still the bucket's last leaf.
If not, it reloads the root, applies its change again, and retries.
Writes from two devices are therefore ordered by the provider, one after the other, and neither is lost.
If the User Agent cannot get its commit in after several retries, `store` or `remove` fails with `Conflict`.

The check and the commit are two separate requests to the provider, so a small window remains.
A commit that the provider accepts only if the bucket still has the leaf count the User Agent expects would close it. See [Unresolved Questions](#unresolved-questions).

Retrying keeps changes to different paths.
Two devices that write the same path still produce one file, and the later write replaces the earlier one.
For files that every device edits, such as an index, the Product passes a `condition`.
`Matches { content_root }` stores or removes only if the file still has the content root the Product last read from `describe` or `Stored`, and `Absent` stores only if no file is there.
The User Agent checks the condition against the root it commits on, again on every retry, and fails with `PreconditionFailed` if it no longer holds.
The Product then reads the file again, merges, and retries.

### Writing

`store` and `remove` need a `RemoteStorageWrite` permission, as `preimage.submit` needs `PreimageSubmit`.
The user can grant it once (`AllowOnce`) or for good (`AllowAlways`).
Neither call prompts for payment.
They succeed while the plan has room, and `store` fails with `QuotaExhausted` otherwise.
Only `set_plan` asks the user to pay.

The Product hands `store` a source handle, not the bytes.
The User Agent pulls chunks of at most 256 KiB from the handle and uploads each one to the provider as it arrives, so neither side ever holds the whole file in memory.
It reports progress as `Progress { bytes_sent }`.
If the Product unsubscribes before `Stored`, the upload stops and nothing is committed: the file tree still points at the old file, or at none.

`store` and `remove` end only after the provider has signed a commitment covering the new root, and the User Agent has saved that commitment.
Until the next checkpoint, that signed commitment is what binds the provider to the data.

The User Agent checkpoints after a configurable number of its own writes, or after a configurable time, whichever comes first.
Any device holding a commitment newer than the one on chain may checkpoint.
The chain only accepts a checkpoint that moves the bucket forward, so when two devices race, the older checkpoint is rejected and nothing is lost.

### Reclaiming space

A bucket only grows.
Replacing or removing a file leaves the old blobs in the bucket, and they still count against the plan.
Capacity can only drop leaves from the front of a bucket, by moving `start_seq` forward.

The User Agent reclaims that space in the background, so Products do not have to:

1. Pick a cut point in the bucket.
2. Commit again, at the end of the bucket, every blob before the cut point that the current file tree still uses, then a new root.
3. Move `start_seq` past the cut point.
4. Checkpoint.

Reclaiming needs enough room in the plan to copy the live blobs, and it costs upload bandwidth.
It cannot move `start_seq` past a frozen snapshot.
`get_plan` reports `used_bytes`, so a Product can see when space has been reclaimed.

### The sponsored flow

With [Capacity's personhood free tier](./personhood-free-tier.md), Capacity fits the RFC-0010 allowance flow just like Levity does.
The User Agent requests `CapacityAllowance` as it requests `BulletinAllowance` today.
Since no payment is involved, the flow needs no payment step.
Writes still need the `RemoteStorageWrite` permission.

Once the allowance opens the bucket, `get_plan` reports the sponsored bytes and `sponsored: true`.

Each new People Chain period, the User Agent claims a new voucher and negotiates terms against the same bucket, as the free tier design specifies.
This continues for as long as the person keeps proving personhood, or until they cancel renewal.

### The paid flow

A Product that needs a specific amount of storage, for example for a drive or a photo album, states the plan it wants: the total bytes, the date it should stay funded until, and the most the user may be charged.
`set_plan` takes a target, not an amount to add.
A Product that wants 1 GB more asks for its current `bytes` plus 1 GB.

The target matters because of how the pallet charges:

- `top_up_agreement` charges for the added bytes over the time the agreement has left.
- `extend_agreement` settles the time already used, then charges for all of the agreement's bytes from now until the new end.

The User Agent compares the target with the current plan and picks the operations:

| Current state | Target | Operations |
| --- | --- | --- |
| No bucket | any | Pick a provider as in [Storage Manager Product](./storage-manager-product.md#the-provider-list), then `establish_storage_agreement`. If none accepts, `NoProvider`. |
| Live bucket | later `funded_until` only | `extend_agreement` to `funded_until`. |
| Live bucket | more `bytes` only | `top_up_agreement` for the difference. |
| Live bucket | both | `extend_agreement`, then `top_up_agreement`, in one batch. |
| Live bucket | fewer `bytes` | Recorded as `next`. See below. |
| Live bucket | earlier `funded_until` | Recorded as `next`: the User Agent does not renew past it. |
| Lapsed bucket | any | `end_agreement`, a fresh quote from the bucket's provider, then a new agreement on the same bucket. |

Extending first and topping up second charges exactly `bytes × (funded_until − now)`.
In the other order, the added bytes would be paid twice for the time the agreement had left.
Both calls go in one `batch_all` signed by the allowance account, so either both land or neither does.

An agreement cannot shrink.
When the target has fewer bytes, the User Agent records it as `next` and opens a smaller agreement on the same bucket when the current one ends.
That needs `used_bytes` to fit in the smaller plan, after reclaiming space if needed. Otherwise `set_plan` fails with `BelowUsage`.
Opening the smaller agreement needs the user to approve a payment, so it happens when the user acts on the renewal reminder.

A lapsed agreement cannot be extended or topped up, since both calls fail once `expires_at` has passed.
The User Agent settles it with `end_agreement` and opens a new agreement on the same bucket.
The provider was not bound to keep the data after `expires_at`, so files may be missing. `read` and `list` then fail with `Expired`.

Whatever the operations, the flow has the same four steps:

1. **Price**: for a live bucket, computed from the agreement and the provider's current price on chain, with no request to the provider.
   For a new or lapsed bucket, the provider the User Agent would use, the bucket's own or one picked from the user's list, signs `AgreementTerms` with its price.
   The terms of an unexpired `quote_plan` for the same target are reused.
   If the price is above `max_price`, return `PriceExceeded { quoted }` without prompting.
2. **Consent**: show the user one prompt with the bytes, `funded_until`, and price.
   This is the RFC-0006 payment confirmation, extended with bytes and date.
   It is User Agent UI, not a wire type.
   `Declined` means the user rejected it.
3. **Payment**: pay `price` from the user's balance to the allowance account through the RFC-0006 payment layer.
   The User Agent runs this payment itself, reusing the RFC-0006 consent UI, rather than the Product calling RFC-0006.
   The payment goes through coinage so the payment cannot be linked to the user's other accounts.
   The funds land on People Chain and the agreement lives on Asset Hub.
   RFC-0006 cannot deposit on another chain, so the User Agent moves the funds across itself.
   The allowance account also needs PGAS on Asset Hub to sign the agreement extrinsics and later checkpoints. The swap in the diagram covers this.
4. **Agreement**: submit the operations from the table, signed by the allowance account.
   Record `funded_until` for the renewal reminder, and return the resulting plan and the price.

#### Quoting a plan

`quote_plan` takes the same target as `set_plan` and runs only the Price step: no prompt, no payment, and no transaction.
A Product uses it to show what a plan costs, or to compare targets, before asking the user to pay.

- For a new or lapsed bucket, the User Agent keeps the provider's signed terms until their `valid_until`, so a `set_plan` for the same target in that time uses the same provider and price without asking again.
- For a live bucket, no terms are signed, so the User Agent sets `valid_until` a short, fixed time ahead.
  The price only falls as time passes, since extending charges from now, unless the provider changes its price on chain.
- For a smaller target, `deferred` is true. The price is that of the smaller agreement at the provider's current price, and the user pays it when the current agreement ends.

The quote names no provider. Products still see only the price, as everywhere else in this design.
A Product passes the quoted `price` as `max_price` to `set_plan`, so the user is never charged more than the Product showed.
If the price has risen since, `set_plan` fails with `PriceExceeded { quoted }` without prompting, and the Product can show the new price.

Quoting a new bucket sends a negotiation request, naming the allowance account, to a provider. The User Agent may rate-limit `quote_plan` so a Product cannot flood providers.

```mermaid
sequenceDiagram
  participant P as Product
  participant UA as User Agent
  participant U as User
  participant Pr as Provider
  participant AH as Asset Hub

  opt Product shows the price first
    P->>UA: remoteStorage.quote_plan(bytes, funded_until)
    UA->>UA: Price step, keeping any signed terms until valid_until
    UA-->>P: { price, valid_until, deferred }
  end
  P->>UA: remoteStorage.set_plan(bytes, funded_until, max_price)
  alt unexpired quote_plan terms for this target
    UA->>UA: reuse them
  else no bucket, or lapsed bucket
    UA->>Pr: quote(bytes, funded_until), from the bucket's provider or one picked from the user's list
    Pr-->>UA: AgreementTerms signed by provider (price)
  else live bucket
    UA->>AH: read agreement and provider price
    UA->>UA: price = extend to funded_until, then top up to bytes
  end
  alt price > max_price
    UA-->>P: PriceExceeded { quoted }
  else
    UA->>U: approve plan? { bytes, funded_until, price }
    alt user rejects
      U-->>UA: reject
      UA-->>P: Declined
    else
      U-->>UA: approve
      UA->>UA: RFC-0006 request(amount = price, destination = allowance account), await Completed
      Note over UA,AH: funds are on People Chain
      UA->>AH: teleport or reserve transfer to allowance account, swap some into PGAS for fees (signed by allowance key)
      UA->>AH: batch_all[extend_agreement, top_up_agreement], or establish_storage_agreement
      AH-->>UA: expires_at
      UA->>UA: record funded_until, reschedule the earliest renewal reminder
      UA-->>P: { plan, price }
    end
  end
```

Capacity agreements can last much longer than Levity's periods, but they still expire.
Once `expires_at` is reached, the provider is no longer bound to store the data.
`funded_until` is derived from `expires_at`, and the User Agent reminds the user before it, as [Storage Manager Product](./storage-manager-product.md#renewal-reminders) specifies.
Products do not schedule renewal reminders themselves.

## Drawbacks

- Storage purchases need a cross-chain transfer from People Chain to Asset Hub. This adds latency, fees, and a second place the flow can fail.
- Every write also commits the directories on the file's path, so it stores more than the file.
- Removed and replaced files keep using the plan until the User Agent reclaims the space, and reclaiming costs upload bandwidth.
- Writes from several devices are ordered and retried, so a busy library can see `Conflict`.
- Every write needs an off-chain upload and, periodically, an on-chain checkpoint paid in PGAS by the allowance account.
- `read` streams chunks of up to 256 KiB across the iframe bridge, one message each.
- One bucket per Product means a Product stays with its first provider, even when a cheaper one appears, until bucket migration exists.

## Testing, Security, and Privacy

### Testing

- `store` followed by `read` returns the same bytes. Ranged reads return the right bytes.
- `list` reflects every `store`, replacement, and `remove`. `prefix` and paging return every matching file exactly once.
- `describe` returns the size, time, content type, and content root `store` recorded.
- `remove` of the last file in a directory removes the directory, and `list` shows no trace of it.
- A `condition` that no longer holds fails with `PreconditionFailed` and changes nothing. Two devices writing the same path with `Matches` never both succeed.
- `store` fails with `DirectoryFull`, `FileTooLarge`, `ParentIsFile`, and `PathIsDirectory` at the format's limits, before uploading content.
- A second device with the same account sees the same files.
- `store` reports progress. Unsubscribing before `Stored` leaves the file tree unchanged.
- `store` and `remove` without the `RemoteStorageWrite` permission fail with `PermissionDenied`.
- Two devices storing at the same time both land, or one returns `Conflict`. Neither change is lost silently.
- `store` resolves only after the provider's commitment has been saved.
- The User Agent checkpoints after a configurable number of writes, not after each one. A stale checkpoint from a second device is rejected.
- A chunk whose proof does not verify fails the read with `VerificationFailed`.
- `store` beyond the sponsored plan fails with `QuotaExhausted`. After `set_plan` it succeeds.
- After claims stop, purchased bytes remain available.
- `quote_plan` neither prompts nor pays, and changes nothing on chain. Its price equals what `set_plan` charges for the same target before `valid_until`.
- `set_plan` after an unexpired `quote_plan` for a new bucket uses the quoted provider and makes no second quote request.
- `set_plan` prompts the user. Rejecting the prompt returns `Declined`, and no payment is made.
- A price above `max_price` returns `PriceExceeded { quoted }` without prompting.
- On a live bucket, `set_plan` makes no quote request, and runs extend only, top up only, or both as the table says.
- The price of extend then top up is `bytes × (funded_until − now)`, with no double charge for added bytes.
- `set_plan` with fewer bytes is recorded as `next` and changes nothing on chain, and `quote_plan` for it returns `deferred: true`. Below `used_bytes`, both fail with `BelowUsage`.
- `set_plan` on a lapsed bucket opens a new agreement on the same bucket.
- Reclaiming space lowers `used_bytes` and leaves every file readable.
- A User Agent without these functions answers `CallError::unavailable()`.

### Proof of concept

The local setup is a standalone parachain (para 4000), not Asset Hub, and it has no coinage or RFC-0006 payment layer.
So the proof of concept can test:

- `store`, `read`, `list`, and `remove`, against a bucket opened for the allowance account, with funding standing in for the free tier;
- `get_plan`, `quote_plan`, and `set_plan` as extend and top up only.

It cannot test the payment or the transfer between chains.

`storage-formats` needs three changes first:

- `Tree::put_file` takes the whole file as `&[u8]` and builds the manifest from it. `store` needs a version that uploads chunks as they arrive and builds the manifest from their hashes.
- `Tree::get_file` reads the whole content. `read` needs a ranged, streaming read that verifies each chunk against the manifest's chunk hashes.
- The crate assumes a single writer and has no retry. A commit by another device shows up as `InvalidMmrProof`. The check-and-retry in [Several devices](#several-devices), and the `condition` check, belong in the crate so every client gets them.

The photos app is the test of whether the API is enough.
It drops its contract and its own file tree, and stores its library by path.

Order:

1. Implement `store`, `read`, `list`, and `remove` in the CLI host against the local chain, on top of `storage-formats`.
2. Port photos onto them.
3. Add `get_plan`, `quote_plan`, and `set_plan`.

### Security

Products never see the key of the allowance account that owns their bucket and pays for it.
Products do not choose their providers, which prevents provider lock-in and stops a Product from steering user funds to a colluding provider.
The user chooses them through the [Storage Manager Product](./storage-manager-product.md).
The user sees the price and approves every plan change that costs money, and `max_price` bounds what the User Agent pays regardless of what a provider quotes, so a Product cannot drain the user's balance.
Writes need a permission the user grants, as Levity's preimage writes do.
Every chunk read is verified, so a provider cannot serve wrong bytes.
The User Agent does not check the provider's signature when it looks up the root, so a provider can serve an older root. Checkpoints bound how old.

### Privacy

The file tree is readable by the provider.
Directory blobs hold the names, sizes, and times of their entries.
Anyone who learns a blob's content address and the bucket id can read that blob, and a directory's address gives access to everything below it.
Products should encrypt file contents client-side.
Whether the User Agent should also encrypt names is open. See [Unresolved Questions](#unresolved-questions).
`FileManifest` already has an `encryption_params` field, empty today, where the User Agent could record how a file is encrypted.
One allowance account per Product preserves cross-Product unlinkability, as in [Personhood Free Tier](./personhood-free-tier.md#privacy).
Payments go through coinage, so the provider cannot link a payment to the user's other accounts.

## Performance, Ergonomics, and Compatibility

### Performance

`store` is an off-chain upload to the provider plus a periodic on-chain checkpoint, so the chain stays out of the write path.
`set_plan` takes seconds to minutes and should be rare.
The other costs are listed under [Drawbacks](#drawbacks).

### Ergonomics

Products store a file with one call, as they do with `submit_preimage` today, see the TypeScript example under [API changes at a glance](#api-changes-at-a-glance).
The User Agent does the work: streaming, the file tree, commits, and checkpoints.

Plans are explicit and stated as a target.
The User Agent reminds the user to renew, so the Product has nothing else to do:

```ts
const { plan } = await truapi.remoteStorage.getPlan();
const target = { bytes: plan.bytes + GiB, fundedUntil: nextYear };
const { price } = await truapi.remoteStorage.quotePlan(target);   // show the price in the Product's own UI
await truapi.remoteStorage.setPlan({ ...target, maxPrice: price });
```

### Compatibility

The `RemoteStorage` trait is new.
`AllocatableResource` and `ApAllocatableResource` gain an appended variant, which is a compatible change under RFC-0010's append-only rule.
Whether `BulletinAllowance` is then deprecated is open. See [Unresolved Questions](#unresolved-questions).
User Agents that do not implement these functions answer `CallError::unavailable()`, as for any unsupported method.
The bucket uses the `storage-formats` layout, so Capacity's own drive clients can open a Product's bucket, given its key.

## Alternatives Considered

### 1. Route `submit_preimage` to Capacity

Reuse Levity's preimage functions and let the User Agent decide whether the bytes go to Levity or Capacity.
Levity's ephemeral storage and Capacity's persistent storage are two distinct mechanisms, and both are valuable on their own.
A separate `remoteStorage` namespace keeps them apart and gives plans, which have no Levity counterpart, a natural home.

### 2. A blob store

`store(bytes)` returns a data root, `read(data_root)` reads it back, and a `list` call returns the data roots in the order they were stored.
This is closer to how Capacity works, and a Product could keep its own index as a blob and find the latest one with `list`.
But every Product with a library would rebuild the same index, the same way to find it, and the same handling of writes from several devices.
The User Agent can do that once, in a format Capacity's clients already use.

### 3. Products keep a pointer in a contract

The Product stores its index as a blob and saves the index's data root in a contract.
The Product then needs its own chain access and gas, and it has to reach a chain other than the ones the User Agent already serves.
The file tree's root already sits at a known place, the bucket's last leaf, so no pointer is needed.

### 4. A multi-stage upload API

`store_begin`, `store_chunk`, and `store_finish` would stream uploads with only plain requests.
Every Product would then manage the stages, the chunk size, and cleanup after a failure.
Handing the User Agent a source handle keeps `store` one call.

### 5. `purchase(bytes, duration)`

Buy an amount of bytes for a duration, added to whatever the Product has.
That does not match how the pallet charges: extending charges for all of the bucket's bytes, not only the new ones, so the price of "1 GB for a year" depends on what the bucket already holds.
A target says what the Product ends up with, and the User Agent works out the operations.

### 6. Products choose their providers

Let a Product name the provider it wants, for a particular region or service level.
This forces Products to know about providers, quotes, and agreements, which this design sets out to hide.
It also lets a Product lock the user into a provider or steer user funds to a provider it colludes with.
Rejected. The user picks providers instead, in the [Storage Manager Product](./storage-manager-product.md).

### 7. Use the `chain.*` functions

Products could build everything on the generic chain functions.
They could not use the allowance account, so the free tier would be out of reach.
Every Product would reimplement quoting, payment, agreements, the file tree, and checkpoints, when the User Agent can do it once for all of them.

### 8. Extend the RFC-0010 allowance to cover paid buckets

`CapacityAllowance` could carry `bytes`, `funded_until`, and `max_price`.
That conflates a mechanism for handing out free allowances with payment and consent.
Keeping payment in `set_plan` leaves the allowance flow untouched and lets it reuse the RFC-0006 consent UI.

### 9. Several Products share one bucket

All of a user's Products could share one bucket, each in its own directory of a single file tree.
The user would pay for one agreement instead of one per Product, and the free tier's bytes would be pooled instead of split.
That saves the user money, but it is much more complex, both to implement and for the user.

- A bucket has one owner, so one account would sign for every Product. The provider could then link the user's Products, which per-Product allowance accounts prevent.
- The User Agent would have to keep each Product out of the others' directories, and split one plan between them: who pays for a top up, whose files must go when the plan shrinks, and what `get_plan` reports to each Product.
- Every Product's writes would race for the same root, so `Conflict` would be more common.
- Reclaiming space, a lapse, or a provider failure would hit every Product at once.
- The user could no longer see or pay for storage per Product. Prompts and renewal reminders would cover storage several Products use, and removing a Product would mean pruning its directory instead of ending its agreement.

Rejected. One bucket per Product keeps the cost, consent, and failure of each Product's storage separate.

## Prior Art and References

- [Personhood Free Tier](./personhood-free-tier.md), the sponsored side of this design.
- Capacity: [architecture and economics](https://github.com/paritytech/web3-storage/blob/dev/docs/design/scalable-web3-storage.md).
- Capacity: [implementation details](https://github.com/paritytech/web3-storage/blob/dev/docs/design/scalable-web3-storage-implementation.md).
- Capacity: [`storage-formats`](https://github.com/paritytech/web3-storage/tree/dev/clients/storage-formats), the file tree layout, its root discovery, and its limits.
- [TrUAPI RFC-0010: Allowance](https://github.com/paritytech/truapi/blob/main/docs/rfcs/0010-allowance.md).
- [TrUAPI RFC-0006: Payments](https://github.com/paritytech/truapi/blob/main/docs/rfcs/0006-payments.md).
- [TrUAPI RFC-0017: Coinage payment](https://github.com/paritytech/truapi/blob/main/docs/rfcs/0017-coinage-payment.md).
- [TrUAPI RFC-0027: Wire message type](https://github.com/paritytech/truapi/blob/main/docs/rfcs/0027-wire-message-type-byte.md), which governs the wire ids.

## Unresolved Questions

- How does the `store` source handle cross the iframe bridge? As a transferable stream, or as chunks the Product serves when the User Agent asks for them?
- Does every `read` chunk, and every `store` chunk, cross the iframe bridge as its own message? Is there a way to avoid that many messages?
- Can providers offer a conditional commit, accepted only if the bucket still has the leaf count the writer expects? That would close the window between the User Agent's check and its commit, and save the check's round trip on every `store` and `remove`. If providers can, it should be the baseline rather than a later addition.
- How is `Timestamp`, used for `funded_until`, represented? Capacity's `expires_at` is a relay chain block number. Products may prefer a timestamp. File times are already seconds since the Unix epoch, as `storage-formats` stores them.
- Should `store` also take user metadata? `FileManifest` holds up to 64 key-value pairs, which S3 clients use for `x-amz-meta-*`.
- After `extend_agreement`, what happens to the escrow left over from the old period? If it is not returned at settlement, the user pays twice for the overlap.
- When a smaller plan starts, does the bucket's provider keep the data across the gap between the old agreement and the new one? Or should the pallet let `extend_agreement` lower `max_bytes`, so a smaller plan needs no gap?
- When does the User Agent reclaim space, and how much plan headroom may it use to do so?
- Should the User Agent encrypt file and directory names, since directory blobs are readable by the provider?
- Does the first `store` allocate `CapacityAllowance` implicitly, as RFC-0010 does for signing, or must the Product request it?
- What does `store` return for a user with neither personhood nor a plan? `QuotaExhausted` does not describe never having had any.
- What happens if the RFC-0006 payment completes but the agreement fails? The funds would sit on the allowance account.
- How does the allowance account get the PGAS it needs for agreement extrinsics and checkpoints? The swap inside `set_plan` covers paid buckets only. A bucket funded only by the free tier still cannot checkpoint, and [Personhood Free Tier](./personhood-free-tier.md#unresolved-questions) considers provider-submitted checkpoints for sponsored buckets only. One mechanism for every bucket would avoid a per-funder special case.
- The paid flow assumes RFC-0006 balances live on People Chain. Is that right, and how do we remove the People Chain to Asset Hub hop? A coinage instance on Asset Hub? Short of that, can the swap go into the agreement `batch_all`, or can one XCM program from People Chain deposit the funds and run the batch on arrival, so `set_plan` waits for one cross-chain hop instead of four transactions in a row?
- Should we add recurring payments, where the user approves once and the Product renews while there is enough balance?
- Should `BulletinAllowance` be deprecated once `CapacityAllowance` exists?
- Should the free tier and paid paths become one? Today the free tier opens buckets through RFC-0010 and the paid path through `set_plan`, so there are two ways to open a bucket, the free tier one has no defined provider choice, and the `set_plan` table says nothing about a bucket whose end is also being pushed out by vouchers. One User Agent routine could open or extend a Product's bucket, with the provider list as its only provider policy and vouchers as a funder it applies automatically. `funded_until` would then come from `expires_at` whatever paid for it, and RFC-0010 would only hand out the allowance account.
- Should the User Agent batch stores? Each `store` rewrites and commits every directory on its path, so uploading many files into one directory rewrites that directory and the root once per file, and those blobs count against the plan until reclaimed. Combining stores queued for the same bucket into one tree update, or offering a batch `store`, would write each directory once per batch.
- Should the User Agent cache directory and manifest blobs by content address? They never change, so only the current root would need a provider request, and `list` paging would not walk the tree from the root for every page.
- Should `read` check the root against the chain? Today the User Agent takes the bucket's last leaf from the provider without checking it against the checkpointed commitment, so a provider can serve an older root. [Serving `.dot` sites](./serving-dot-sites.md) specifies provider discovery, an inclusion proof against the on-chain commitment, and fallback between providers. One verified-read client could serve both.
- Should the file tree's concurrency, conditional commits, and space reclamation move to a `storage-formats` design under the Capacity docs? Capacity's own drive clients need the same behaviour, and a TrUAPI RFC would otherwise freeze storage-format details. The RFC would keep only the API, error semantics, and limits.

## Future Directions and Related Material

- Purchasing replicas.
- Migrating a Product's bucket to another provider. See [Storage Manager Product](./storage-manager-product.md#future-directions-and-related-material).
- Sharing files with other users, for example an album, which needs readers on the bucket and encrypted contents they can open.
- `rename`, which `storage-formats` already supports with one commit and no copy of the content, and empty directories.
- Migrating Products from Levity once `BulletinAllowance` is deprecated.
