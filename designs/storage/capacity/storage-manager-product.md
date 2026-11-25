# Storage Manager Product

|                 |                   |
| --------------- | ----------------- |
| **Start Date**  | 2026-11-25        |
| **Description** | A blessed Product where the user picks the Capacity providers their Products' buckets use, and monitors those buckets |
| **Authors**     | Francisco Aguirre |
| **Relates to**  | [TrUAPI Host Functions](./truapi-host-functions.md), [Personhood Free Tier](./personhood-free-tier.md), [TrUAPI RFC-0002: Permission model](https://github.com/paritytech/truapi/blob/main/docs/rfcs/0002-permission-model.md) |

## Summary

[TrUAPI Host Functions](./truapi-host-functions.md) lets Products buy Capacity storage without knowing about providers.
This design decides who picks those providers: the user.

The user keeps an ordered list of providers in a storage manager, a blessed Product.
When a Product calls `remoteStorage.set_plan` and has no bucket yet, the User Agent opens one with the first provider on the list that accepts the terms.
Each Product has exactly one bucket, so every later plan change tops up or extends it.
The storage manager also shows every Product's bucket: its provider, usage, plan bytes, and `funded_until`.

The storage manager only reads, as [What the storage manager does](#what-the-storage-manager-does) spells out.
Buying, renewing, and storing stay with the User Agent, as [TrUAPI Host Functions](./truapi-host-functions.md) specifies.

The storage manager reaches the provider list and the bucket overview through new host functions gated by a new `StorageManagement` permission.
The free tier is out of scope and keeps working as the [Personhood Free Tier](./personhood-free-tier.md) design specifies.

## Key decisions

Decided:

- Products own their buckets through their allowance accounts. The storage manager is a control panel and holds no keys. See [Alternative 1](#1-the-storage-manager-owns-the-buckets).
- Access is a `StorageManagement` permission, not a check on the storage manager's label. See [Alternative 2](#2-restrict-the-calls-to-the-storage-managers-label).
- One ordered provider list per user covers every Product. See [Alternative 3](#3-providers-per-product).
- Only the Product that owns a bucket buys or renews storage. See [Alternative 4](#4-the-storage-manager-buys-and-renews-storage).
- The User Agent schedules renewal reminders. See [Alternative 5](#5-products-or-the-storage-manager-schedule-reminders).
- A bucket keeps its provider for life. The list only affects buckets opened later.

Open (see [Unresolved Questions](#unresolved-questions)):

- Whether buckets opened by the free tier also use the provider list and appear in the overview. Today they are left out, so the user cannot choose or see where most buckets live.
- Who maintains the default provider list.
- Whether other blessed Products should silently hold `StorageManagement`.

## Motivation

Who picks a Product's provider decides who the user's data and money go to.
A Product that picks could lock the user into a provider, or steer user funds to a provider it colludes with, so [TrUAPI Host Functions](./truapi-host-functions.md) already takes the choice away from Products.
It hands the choice to the User Agent's own selection policy instead, which the user cannot see or change.

The user should make that choice.
They need one place to make it for all their Products, and one place to see what each Product stores and until when it is paid for.

Functionality that used to live in the Polkadot App keeps moving into Products: personhood into `peopl` ([RFC-0024](https://github.com/paritytech/truapi/blob/main/docs/rfcs/0024-personhood-as-product.md)), collectibles into `stash`.
Storage management follows the same path, so its UI can ship without a User Agent release and look the same in every User Agent.

### Goals

- The user, not Products and not the User Agent, picks which providers new buckets use.
- One choice covers every Product.
- The user can see every Product's bucket: provider, usage, plan bytes, and `funded_until`.
- One bucket per Product.
- The user is reminded before a purchased bucket expires.

### Non-goals

- Buying or renewing storage from the storage manager. Only the Product that owns a bucket calls `set_plan`.
- Choosing providers per Product.
- Moving an existing bucket to another provider. See [Future Directions](#future-directions-and-related-material).
- Syncing the provider list across the user's User Agents.
- Anything about the free tier: claiming, renewing, or showing sponsored buckets.

## Stakeholders

- Storage team (Capacity)
- TrUAPI team
- Mobile team (Polkadot App)
- Applied Engineering (Polkadot Web, Polkadot Desktop)
- Whoever builds the storage manager

## Explanation

### Terminology

- **Product**, **User Agent**, **allowance account**, and **plan** are defined in [TrUAPI Host Functions](./truapi-host-functions.md#terminology).
- **Storage manager**: the blessed Product this design describes. Its dotNS label is not decided yet.
- **Blessed Product**: a Product whose bare label is on RFC-0002's interim trusted-label list, `REMOTE_PERMISSION_TRUSTED_LABELS`. It holds every remote permission without a prompt.
- **Provider list**: the user's ordered list of Capacity providers, kept by the User Agent.

### What the storage manager does

It does two things.

1. **Providers.** It shows the provider list, with what Asset Hub says about each provider, such as its stake and its announced price.
   The user can add, remove, and reorder providers.
   Changes apply to buckets opened from then on. Existing buckets keep their provider.
2. **Overview.** It lists every Product that has a purchased bucket, with the bucket's provider, the bytes used, the plan's bytes, and `funded_until`.
   Buckets that only the free tier has funded are left out.

It cannot store or read data for another Product, see a bucket's contents, see an allowance account's key, buy storage for a Product, or change an existing bucket's provider.

### Host functions

The calls form their own trait, separate from the `RemoteStorage` trait Products use, since they need a different permission.
Wire ids follow [RFC-0027](https://github.com/paritytech/truapi/blob/main/docs/rfcs/0027-wire-message-type-byte.md). `RemoteStorage` takes trait id 27, so this trait takes 28.

```rust
#[wire_trait(id = 28)]
pub trait StorageManagement {
    /// The user's provider list, in order of preference.
    #[wire(id = 0)]
    async fn providers(&self, cx: &CallContext)
        -> Result<StorageProviders, CallError<StorageManagementError>>;

    /// Replace the user's provider list.
    #[wire(id = 1)]
    async fn set_providers(&self, cx: &CallContext, request: StorageProviders)
        -> Result<(), CallError<StorageManagementError>>;

    /// The state of every Product's purchased bucket, followed by an update whenever one changes.
    #[wire(id = 2)]
    async fn buckets_subscribe(&self, cx: &CallContext)
        -> Subscription<StorageBucketsItem, CallError<StorageManagementError>>;
}
```

```rust
StorageProviders = Vec<ProviderId>; // Asset Hub provider accounts, most preferred first.
StorageManagementError = { PermissionDenied, Unknown { reason } };

StorageBucketsItem = Vec<StorageBucket>; // The full set each time. It is small.
// `used_bytes`, `bytes`, and `funded_until` are as in `RemoteStoragePlan`.
StorageBucket = {
  product: ProductId,
  provider: ProviderId,
  used_bytes: u64,
  bytes: u64,
  funded_until: Timestamp,
};
```

All three calls need the `StorageManagement` permission.
Without it, `providers` and `set_providers` fail with `PermissionDenied` and `buckets_subscribe` ends with the same error.
`set_providers` rejects an account that is not a registered provider with `Unknown { reason }`.
`Timestamp` is the same type `set_plan` returns, still open in [TrUAPI Host Functions](./truapi-host-functions.md#unresolved-questions).

### The `StorageManagement` permission

`StorageManagement` is a new remote permission, appended to `RemotePermission` under RFC-0002.
Any Product may request it. The prompt has to tell the user that the Product will see which Products store data and choose where new data goes.

The storage manager holds it without a prompt by being blessed: its label is added to `REMOTE_PERMISSION_TRUSTED_LABELS`.
RFC-0002 calls that list an interim mechanism that will move into the product manifest, and the storage manager moves with it.

### The provider list

The User Agent stores the provider list on the device and ships a default list, so `set_plan` never waits for the user to make a choice.
Once the user edits it, their list replaces the default.

In the paid flow's Price step, a Product without a bucket gets one with the first provider on the list that accepts its plan.
If no provider on the list accepts, `set_plan` fails with `NoProvider`. See the [error variant](./truapi-host-functions.md#api-changes-at-a-glance).
A Product with a bucket always tops up or extends it, even when its provider has since left the list.

The free tier may open a Product's bucket before it ever calls `set_plan`.
That bucket's provider comes from the free tier flow, and a later `set_plan` tops it up.

### Renewal reminders

The User Agent reminds the user, not the Product and not the storage manager.

1. Each successful `set_plan` records the Product's new `funded_until`.
2. The User Agent keeps one scheduled notification, for the earliest `funded_until` across all Products, minus a lead time.
3. When the earliest date changes, because of a plan change or a bucket that lapsed, the User Agent cancels the notification and schedules one for the new earliest date.
   When the notification fires, it schedules the next one.
4. The notification names the Product whose storage expires and opens it, since only that Product can call `set_plan`.
   If the Product has recorded a smaller `next` plan, the notification asks the user to approve that plan instead.

These are User Agent notifications, so they need the User Agent's own OS notification permission, not the Product's RFC-0002 `Notifications` permission.

### Summary of the flow

```mermaid
sequenceDiagram
  participant U as User
  participant SM as Storage manager
  participant UA as User Agent
  participant P as Product
  participant Pr as Provider

  U->>SM: reorder providers
  SM->>UA: set_providers([B, A])
  P->>UA: remoteStorage.set_plan(bytes, funded_until, max_price)
  Note over UA: P has no bucket
  UA->>Pr: quote from B, the first provider that accepts
  Note over UA: consent, payment, agreement as in TrUAPI Host Functions
  UA-->>P: { plan, price }
  UA->>UA: record funded_until, reschedule the earliest reminder
  UA-->>SM: buckets_subscribe item with P's bucket
```

## Drawbacks

- The storage manager sees which Products the user stores data with, and how much. No other Product learns this, but it is cross-Product information in one place.
- Blessed Products hold every remote permission, so every other blessed Product also gets `StorageManagement` silently. See [Unresolved Questions](#unresolved-questions).
- One bucket per Product means a Product stays with its first provider until migration exists, even if the user removes that provider from the list.
- A provider list kept per device means two User Agents can open the same Product's bucket with different providers.
- The User Agent takes on scheduling and rescheduling reminders, which it has to keep across restarts.

## Testing, Security, and Privacy

### Testing

- A Product without `StorageManagement` gets `PermissionDenied` from all three calls.
- The storage manager gets the permission without a prompt. Any other Product is prompted.
- `set_providers` followed by `providers` returns the same list.
- `set_providers` with an account that is not a registered provider fails.
- A first `set_plan` opens the bucket with the first provider on the list that accepts. If the first refuses, it uses the second.
- If no provider on the list accepts, `set_plan` fails with `NoProvider` and no payment is made.
- A `set_plan` for a Product with a bucket tops it up or extends it, even when its provider is no longer on the list.
- `buckets_subscribe` emits the full set first, then a new item after each `set_plan`.
- Buckets only the free tier has funded do not appear in `buckets_subscribe`.
- After `set_plan` for two Products, exactly one reminder is scheduled, for the earlier `funded_until`. After it fires, the other one is scheduled.
- A `set_plan` that extends the earliest bucket moves the reminder to the next earliest date.

### Security

The storage manager can do none of the things listed in [What the storage manager does](#what-the-storage-manager-does) as out of its reach.
The worst a malicious holder of `StorageManagement` can do is put a colluding provider first on the list.
That provider then gets new buckets, but still has to quote within `max_price` and pass the user's payment consent, and every read is verified.
For that reason the permission prompt names the provider choice explicitly.

### Privacy

`buckets_subscribe` reveals the set of Products the user stores data with and how much each stores.
Only holders of `StorageManagement` see it.
Bucket contents and allowance accounts are not exposed, so cross-Product unlinkability on chain is unchanged.

## Performance, Ergonomics, and Compatibility

### Performance

The new calls read and write User Agent state and touch no chain, except `set_providers`, which checks provider registration, and the storage manager's own reads of provider details.

### Ergonomics

Products have no renewal reminder to schedule. The User Agent reminds the user before `funded_until`.

Users get a single place to choose providers and see storage across Products.

### Compatibility

The `StorageManagement` trait and its three functions are new.
`StorageManagement` is appended to `RemotePermission`, which is compatible under RFC-0002.
User Agents that do not implement the functions answer `CallError::unavailable()`.

## Alternatives Considered

### 1. The storage manager owns the buckets

The storage manager could hold the allowance accounts, as `peopl` holds personhood keys under RFC-0024, and other Products' `remoteStorage.*` calls would be routed to its worker.
Bucket logic could then ship without a User Agent release.
It needs call routing and key delegation that do not exist yet, and gives one Product the keys to every Product's storage.
Rejected. The User Agent keeps running the flows and the storage manager stays a control panel.

### 2. Restrict the calls to the storage manager's label

The calls could answer `Unsupported` to every Product but one, as `game.*` and `contacts.usernames` do for `dim2` with `is_game_product`.
That check was introduced in [trinity-user-agents#990](https://github.com/paritytech/trinity-user-agents/pull/990) as a pragmatic, temporary step, and reviewers asked for general-purpose APIs instead.
A permission lets the user decide who manages their storage, and follows the trusted list when it moves into the manifest.
A label check stays the fallback if no Product other than the storage manager should ever get the permission.

### 3. Providers per Product

The user could pick a provider for each Product, with the user-wide list as a fallback.
That costs a setting per Product for a choice most users make once or never.

### 4. The storage manager buys and renews storage

The storage manager could call `set_plan` on behalf of any Product.
That moves spending decisions away from the Product that knows how much it needs, and widens what `StorageManagement` can do with the user's money.

### 5. Products or the storage manager schedule reminders

Each Product could schedule an RFC-0019 notification and reschedule it on every plan change.
Every Product would repeat the same bookkeeping, and a Product that forgets leaves the user's data to lapse silently.
The storage manager could schedule them instead, but it only learns about purchases through its subscription, so it would have to run whenever any Product purchases.
The User Agent sees every purchase as it happens.

## Prior Art and References

- [TrUAPI Host Functions](./truapi-host-functions.md), which this design extends.
- [Personhood Free Tier](./personhood-free-tier.md), kept separate.
- [TrUAPI RFC-0002: Permission model](https://github.com/paritytech/truapi/blob/main/docs/rfcs/0002-permission-model.md), including the interim trusted-label list.
- [TrUAPI RFC-0024: Personhood as a product](https://github.com/paritytech/truapi/blob/main/docs/rfcs/0024-personhood-as-product.md), the model for moving User Agent functionality into a Product.
- [trinity-user-agents#990](https://github.com/paritytech/trinity-user-agents/pull/990), where `is_game_product` was introduced and its review discussion.
- Capacity: [architecture and economics](https://github.com/paritytech/web3-storage/blob/dev/docs/design/scalable-web3-storage.md) and [implementation details](https://github.com/paritytech/web3-storage/blob/dev/docs/design/scalable-web3-storage-implementation.md).

## Unresolved Questions

- What is the storage manager's dotNS label?
- Should blessed Products other than the storage manager hold `StorageManagement`, or should the trusted list skip it?
- Which providers are on the default list, and who maintains it?
- How long before `funded_until` should the reminder fire?
- Should buckets opened by the free tier also use the provider list and appear in the overview? Today the free tier picks the provider and `buckets_subscribe` leaves those buckets out, which contradicts the goal that the user picks providers for new buckets, and makes a bucket appear only once it is first topped up. Including them would mean `StorageBucket` carries the plan's `sponsored` flag, or embeds a whole `RemoteStoragePlan` so the two types cannot drift. This depends on how the free tier and paid paths open buckets, see [TrUAPI Host Functions](./truapi-host-functions.md#unresolved-questions).
- Should the overview show Products whose bucket has lapsed, and for how long?

## Future Directions and Related Material

- Migrating a bucket to another provider, offered at renewal, when the old agreement is ending anyway.
- Syncing the provider list across the user's User Agents through the account holder.
- Moving `StorageManagement` for the storage manager from the trusted list into the product manifest, along with the rest of the list.
