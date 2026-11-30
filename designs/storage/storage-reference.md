# Storage reference: one format for Levity CIDs and Capacity content

|                 |                                                                                                   |
| --------------- | ------------------------------------------------------------------------------------------------- |
| **Start Date**  | 2026-11-30                                                                                        |
| **Description** | One reference format that lets DotNS records and host APIs point at content on Levity or Capacity. |
| **Authors**     | Branislav Kontur                                                                                  |
| **Relates to**  | [technical-design #5](https://github.com/paritytech/technical-design/pull/5), [#7](https://github.com/paritytech/technical-design/pull/7), [#11](https://github.com/paritytech/technical-design/issues/11), [#14](https://github.com/paritytech/technical-design/pull/14); [web3-storage #597](https://github.com/paritytech/web3-storage/issues/597), [#638](https://github.com/paritytech/web3-storage/issues/638); [polkadot-bulletin-chain #861](https://github.com/paritytech/polkadot-bulletin-chain/pull/861) |

> [!NOTE]
> **Draft for discussion.** Nothing here is agreed yet. It needs triage and has to be aligned with
> the other storage designs in progress:
> [#5](https://github.com/paritytech/technical-design/pull/5) (sites on Capacity),
> [#7](https://github.com/paritytech/technical-design/pull/7) (TrUAPI host functions),
> [#14](https://github.com/paritytech/technical-design/pull/14) (Levity and Capacity long term),
> [#11](https://github.com/paritytech/technical-design/issues/11) (content referencing) and
> [web3-storage #638](https://github.com/paritytech/web3-storage/issues/638).
> Open points are listed under [Unresolved Questions](#unresolved-questions).
>
> _(Prepared with the help of AI generation; facts and links still need a human check.)_

Levity is Bulletin Chain storage. Capacity is Web3 Storage. `capacity-ns` and `capacity-tree-v1`
are placeholder names for two new codes.

## Summary

Today the Product platform references content by IPFS CID only. This design defines a **storage
reference**: namespace, content identity, location. It covers Levity CIDs unchanged, adds Capacity
(`bucket_id` + `data_root`), and can take more backends later.

A DotNS name can hold several references to the same content, one per backend.

Out of scope: DotNS contract changes (none needed), IPFS or bitswap on Capacity, product writes to
Capacity ([technical-design #7](https://github.com/paritytech/technical-design/pull/7)), the preimage API.

## Motivation

- DotNS `contenthash` holds `0xe301 ‖ CID`. Seven hosts and tools decode it separately and reject
  anything else ([list](#existing-contenthash-decoders)).
- Capacity identifies content by `data_root`: a blake2b-256 Merkle root over 256 KiB chunks.
  Providers look up by hash alone. `bucket_id` gates access and tells which providers hold the data.
- The same bytes get different 32-byte ids on the two systems: Levity hashes `data`, Capacity
  hashes `0x00 ‖ data`.
- This design continues [technical-design #5](https://github.com/paritytech/technical-design/pull/5),
  which introduced a Capacity record for DotNS. It extends that record to every place a reference
  appears and takes in the points from its review: the current Capacity tree, a transition that
  works with one `contenthash` slot, and a read path without the MMR proof step.
- [technical-design #11](https://github.com/paritytech/technical-design/issues/11) asks for a generic reference and has no owner.

Requirements:

1. Existing records and CID strings stay valid.
2. One format for DotNS records, manifests, host APIs and caches.
3. Content is verified by the host, never trusted from a provider or gateway.
4. A Capacity reference says which chain and bucket hold the content.
5. A name can point at the same content on several backends.
6. Capacity can change chunk size, tree shape, file layer or chain without breaking the format.
7. An unknown reference kind is a clean "unsupported", never a crash.

## Stakeholders

Storage team, Hosts / Trinity, DotNS, Applied engineering (deploy tooling, product SDK),
Metanode / Cache. Not yet discussed with any of them.

## Explanation

### Model

| Part | Meaning | Trusted |
|---|---|---|
| Namespace | Which storage system | — |
| Identity | What the content is. Always a CID | Yes: every byte is checked against it |
| Locator | Where to find it | No: a wrong locator makes content unavailable, never wrong |

For Capacity the identity is a CID whose multihash is the Capacity tree hash over `data_root`.
Filecoin piece CIDs do the same (`fil-commitment-unsealed` 0xf101, `sha2-256-trunc254-padded`
0x1012).

### Binary encoding

```
storage-ref := varint(namespace) body
```

| Namespace | Code | Body |
|---|---|---|
| `ipfs-ns` (Levity) | `0xe3`, existing | `CID` |
| `capacity-ns` | private-use `0x300000` until registered | below |
| later: Capacity mutable, JAM DA | new codes | new bodies |

Capacity body:

```
CIDv1( codec, multihash( capacity-tree-v1, 32, data_root ) )    identity
varint(size)            content length in bytes                 identity, variant A only
chain   32 bytes        genesis hash of the chain with the bucket   locator
varint(bucket_id)                                               locator
( varint(tag) varint(len) bytes )*    optional fields; unknown tags are ignored
```

- `capacity-tree-v1`: new multihash code (private-use `0x300001`). It means Capacity
  `leaf_version = 1`: blake2b-256, leaf `H(0x00‖chunk)`, node `H(0x01‖l‖r)`, 256 KiB chunks,
  RFC 9162 tree shape. A new chunk size or tree shape gets a new code.
- `codec`: what the bytes are. `raw` 0x55 for a blob, `car` 0x0202 for a site packed as a CAR.
- `chain`: bucket ids are a per-chain counter and Capacity has no chain identity
  ([web3-storage #597](https://github.com/paritytech/web3-storage/issues/597)). Genesis hash or some chain id is open, see D4.
- Left out: providers (read from chain), MMR leaf index or proof, "latest in bucket".

```
Levity, 38 bytes:
  e3 01 | 01 70 12 20 <sha2-256 digest 32B>

Capacity, a 493-byte CAR in bucket 7, 79 bytes:
  80 80 c0 01                                    capacity-ns
  01 | 82 04 | 81 80 c0 01 20 <data_root 32B>    CIDv1, car, capacity-tree-v1
  ed 03                                          size 493
  <genesis hash 32B>                             chain
  07                                             bucket_id
```

### Open question: `size` in the reference

Shared with [web3-storage #638](https://github.com/paritytech/web3-storage/issues/638).

| | A: with `size` | B: without `size` |
|---|---|---|
| Whole download | Verified by rebuilding `data_root` | Same |
| Verified range read | Works today with `GET /read` | Needs a leaf lookup endpoint or a tree walk first |
| Size known before contacting a provider | Yes | No |
| Reference can contradict itself | Yes: `size` may not match `data_root`. Hard failure | No |
| Length | 1 to 9 bytes more | — |
| Bare roots (`ContentRoot` in [technical-design #7](https://github.com/paritytech/technical-design/pull/7)) | Still need the tree walk | Same mechanism |

A site downloaded whole works with either. Proposed: A, with the tree walk as the fallback for bare
roots.

### Text encoding

- The multibase string of the binary form (`b…` base32 or `f…` hex).
- A bare CID string means `ipfs-ns`. No ambiguity: a bare CIDv1 starts with byte `0x01`, a
  `storage-ref` never does, CIDv0 starts with `Qm`.

### Where references are stored

| Slot | Today | With this design |
|---|---|---|
| DotNS `contenthash` | `0xe301 ‖ CID` | One `storage-ref`. Stays `ipfs-ns` during the transition |
| DotNS text record `content.alt` (new) | — | Comma-separated reference strings for the same content on other backends |
| Manifest `icon.cid` | Levity CID string | Unchanged; new optional `icon.alt` |
| TrUAPI `ImageSource` / `ImageReference` | `Bulletin(String)` | New variant with a `storage-ref` |
| TrUAPI preimage key | 32-byte blake2b digest | Unchanged |
| Host caches | CID string or `contenthash` hex | Keyed by the identity CID |

`contenthash` and `content.alt` are written in one `Utility.batch_all`.

### Host resolution

Per DotNS node (root name and each `app.` / `worker.` / `widget.` subname):

1. Read `contenthash` and `content.alt`; decode every reference.
2. Drop those with a namespace, codec or multihash the host does not support.
3. Try the rest in host-policy order. Do not mix files from two references in one load.
4. If none is left: "unsupported content kind".

Fetching from Capacity:

1. Match `chain` against the chains in the stack descriptor.
2. Read `Buckets[bucket_id].primary_providers` and each `Providers[account].multiaddr`; keep the
   HTTPS ones. The descriptor's `storage-provider` URLs work as a first step.
3. Whole download: read all chunks with `GET /read` (at most 4 MiB per response), rebuild the tree,
   compare with `data_root`. Use `GET /blob/{data_root}` instead once it exists ([#638](https://github.com/paritytech/web3-storage/issues/638)).
4. Range read: check each chunk's inclusion proof, with the chunk count from `size` (A) or from a
   tree walk (B).
5. Bad proof or error: next provider. Verified content whose length differs from `size`: the record
   is wrong, stop.

### Verifying data

A host uses the chain to find the reference and, for Capacity, the providers. It checks the bytes
locally by hashing. Neither chain is asked whether the bytes are right.

| | Levity (CID) | Capacity (`data_root`) |
|---|---|---|
| **Host: resolve the name** (on chain) | Read `contenthash` / `content.alt` from DotNS | Same |
| **Host: find a provider** (on chain) | | Read the bucket's providers and their endpoints on `chain` |
| **Host: fetch** (off chain) | IPFS gateway, or bitswap from Levity nodes | HTTP from the provider |
| **Host: verify** (off chain) | Hash each block, compare with the CID digest | Rebuild the tree, or check chunk proofs, against `data_root` |
| **Chain: data** | In the `store` extrinsic | Not on chain |
| **Chain: identifier** | Per item: content hash, computed by the runtime | Per bucket: `mmr_root`, signed by providers, only after `checkpoint` |
| **Chain: proof of storage** | Every block: one random chunk from the block one retention period back | Only on a challenge: chunk proof and MMR proof, else the provider is slashed |

- Hosts must verify. Several hosts skip this for CIDs today and trust the gateway; a Capacity
  provider must not get the same trust.
- A reference proves integrity only. It does not prove that the data is still stored (Levity
  retention) or that a provider is liable for it (Capacity checkpoint plus MMR proof). Hosts do not
  check either on the read path.
- The provider lookup is one more chain read than for a CID, possibly on another chain. A provider
  hint in the reference can skip it.

### Decisions in this design

- **Sites are one CAR blob** (`codec = car`). Every host already unpacks CARs. The Capacity file
  layer is new (2026-11-06), single-writer, bucket-bound, and trusts the provider for its root.
- **DotNS references are immutable.** The bucket writer and the name owner are different accounts;
  a "latest in bucket" reference would let the bucket writer change a site without touching DotNS.

### When a storage agreement ends

A Capacity reference can go dead: the record stays, the data does not.

- The end date is on chain (`expires_at` of the bucket's agreements). Hosts and tools can read it.
- A provider rejects requests once its agreement has expired
  ([web3-storage #592](https://github.com/paritytech/web3-storage/pull/592)).
- There is no grace period: `extend_agreement` fails with `AgreementExpired` after the date
  ([code](https://github.com/paritytech/web3-storage/blob/babd2b3abaa14e9cc8f4996c6ca1ea38caf4a53f/crates/pallets/storage-provider/src/lib.rs#L1932)).
  Renewal has to happen before it.
- Hosts: on failure, use the next reference in `content.alt`. A name with a Levity and a Capacity
  reference survives the loss of either.
- Deploy tool: show the end date at publish time and warn before it.
- Levity has the same problem on a shorter cycle: data expires after about 14 days unless renewed.

Not decided: who renews for a publisher who is away, and what a host shows for a name whose only
reference is dead.

### Use by the TrUAPI storage APIs

The TrUAPI storage design
([technical-design #7](https://github.com/paritytech/technical-design/pull/7),
[#14](https://github.com/paritytech/technical-design/pull/14); overview draft
["TrUAPI storage APIs"](https://claude.ai/artifact/7kocFoyXMe2WQHkqo7o7gv)) is out of scope here, but it needs
a reference type in two places, and this is the intended one:

- **Preimage key.** Today an untyped 32-byte hash, blake2b-256 on Levity. A `storage-ref` keeps the
  key valid when the backend changes (JAM DA, Capacity).
- **Sharing a file outside its Product.** `remoteStorage` addresses files by path inside one
  Product. A durable public link to such a file is a `storage-ref`.

### Rollout

1. Spec and test vectors.
2. One decoder in the Rust core, one TypeScript package; hosts switch with no behaviour change.
3. Hosts read `content.alt` and fetch from Capacity, dot.li first.
4. Deploy tool writes `ipfs-ns` to `contenthash` and `capacity-ns` to `content.alt`.
5. Once hosts have shipped, `contenthash` may hold a Capacity reference.

### Repos that change

| Repo | Change | Size |
|---|---|---|
| [technical-design](https://github.com/paritytech/technical-design) | This design; [#5](https://github.com/paritytech/technical-design/pull/5) becomes "sites on Capacity" on top of it; closes [#11](https://github.com/paritytech/technical-design/issues/11) | M |
| [trinity-user-agents](https://github.com/paritytech/trinity-user-agents), RFCs | [`docs/rfcs/product-manifest.md`](https://github.com/paritytech/trinity-user-agents/blob/be155df1d7364706fe8ec0ba55678cbf10296906/docs/rfcs/product-manifest.md#L94) lines 94, 270 ("IPFS codec only"); format RFC with vectors | M |
| [host-spec](https://github.com/paritytech/host-spec) | [§N.2, §N.4](https://github.com/paritytech/host-spec/blob/adb3989208ae1c2107dbf0159611353e6989422c/spec/N-shared-infrastructure.md), [§F.1, §F.6, §F.7](https://github.com/paritytech/host-spec/blob/adb3989208ae1c2107dbf0159611353e6989422c/spec/F-manifests.md) | S |
| [multiformats/multicodec](https://github.com/multiformats/multicodec) | Register two codes | S |
| [web3-storage](https://github.com/paritytech/web3-storage) | `data_root` spec with vectors; genesis hash in `/info` ([#597](https://github.com/paritytech/web3-storage/issues/597)); HTTPS multiaddr ([#619](https://github.com/paritytech/web3-storage/issues/619)); published packages ([#516](https://github.com/paritytech/web3-storage/issues/516)) | M |
| [trinity-user-agents](https://github.com/paritytech/trinity-user-agents), Rust core | `StorageRef` codec; provider fetch and verify; [`stack.rs`](https://github.com/paritytech/trinity-user-agents/blob/be155df1d7364706fe8ec0ba55678cbf10296906/rust/crates/truapi/src/stack.rs#L66-L87) reads `services[]` and the Capacity chain; new image variants; uniffi and wasm exports | L |
| [trinity-user-agents](https://github.com/paritytech/trinity-user-agents), iOS and Android | Use the core decoder; read `content.alt`; cache keys | M each |
| [dotli-community](https://github.com/paritytech/dotli-community) | `packages/resolver`, `content`, `storage`, `protocol`, `config` | L |
| [polkadot-desktop](https://github.com/paritytech/polkadot-desktop) | `ipfs/service.ts`, `manifest/gateway.ts`, environment schema | M |
| [brevity-dozer](https://github.com/paritytech/brevity-dozer) | `brevity-product-loader` | M |
| [useragent-kit](https://github.com/paritytech/useragent-kit) | `crates/host-encoding`, `host-chain-core` | M |
| [polkadot-app-deploy](https://github.com/paritytech/polkadot-app-deploy) | Encoder; [`dotns.ts`](https://github.com/paritytech/polkadot-app-deploy/blob/808f6f7340c3642a962e41e53449a4d5dd430d89/src/dotns.ts#L4712-L4725) (throws unless IPFS); [`manifest/byte-budget.ts`](https://github.com/paritytech/polkadot-app-deploy/blob/808f6f7340c3642a962e41e53449a4d5dd430d89/src/manifest/byte-budget.ts); Capacity upload | L |
| [dotns-sdk](https://github.com/paritytech/dotns-sdk) | CLI `bulletin/cid.ts`, `commands/contentHash.ts`; UI resolver store | M |
| [product-sdk](https://github.com/paritytech/product-sdk) | `packages/renderer/src/validate.ts`; `packages/cloud-storage` if products get references | M |
| [dotns](https://github.com/paritytech/dotns) contracts | None | — |

## Existing contenthash decoders

| # | Where | Language | Library | Link |
|---|---|---|---|---|
| 1 | dot.li | TypeScript | `@ensdomains/content-hash` | [decodeIpfsContenthashResult.ts](https://github.com/paritytech/dotli-community/blob/141d5051c2028fc7ed45840b294fce392c902f1a/packages/resolver/src/decodeIpfsContenthashResult.ts#L17-L30) |
| 2 | polkadot-desktop | TypeScript | `@ensdomains/content-hash` | [service.ts](https://github.com/paritytech/polkadot-desktop/blob/db30cb6480759038b7da12d91db03ff29829c9d8/src/domains/network/ipfs/service.ts#L147-L157) |
| 3 | polkadot-web | TypeScript | `@ensdomains/content-hash` | [ipfs.ts](https://github.com/paritytech/polkadot-web/blob/main/src/lib/dotns/ipfs.ts#L27-L38) |
| 4 | iOS host | Swift | hand-written | [DotNsContractApi.swift](https://github.com/paritytech/trinity-user-agents/blob/be155df1d7364706fe8ec0ba55678cbf10296906/hosts/ios/Packages/Products/Sources/Products/DotNs/DotNsContractApi.swift#L23-L40) |
| 5 | Android host | Kotlin | hand-written | [RealDotNsContractApi.kt](https://github.com/paritytech/trinity-user-agents/blob/be155df1d7364706fe8ec0ba55678cbf10296906/hosts/android/feature/dotns/impl/src/main/kotlin/io/paritytech/polkadotapp/feature_dotns_impl/data/contract/RealDotNsContractApi.kt#L110-L122) |
| 6 | brevity-dozer | Rust | hand-written | [contenthash.rs](https://github.com/paritytech/brevity-dozer/blob/0fb3fa214c8abeb7a33a7db0db60c257ea069c8e/core/crates/brevity-product-loader/src/contenthash.rs#L10-L22) |
| 7 | useragent-kit | Rust | hand-written | [dotns.rs](https://github.com/paritytech/useragent-kit/blob/3ebff37c28a8c551ddd0b6c08686517070d00cc5/crates/host-encoding/src/dotns.rs#L328) |

Encoders: [`dotns` CLI](https://github.com/paritytech/dotns-sdk/blob/3958467d59fd9fc8c59dbe4639968126b1987380/packages/cli/src/bulletin/cid.ts#L42-L44),
[polkadot-app-deploy](https://github.com/paritytech/polkadot-app-deploy/blob/808f6f7340c3642a962e41e53449a4d5dd430d89/src/deploy.ts#L485-L493),
[bulletin-deploy](https://github.com/paritytech/bulletin-deploy/blob/main/src/deploy.ts#L350-L358).

**TODO:** check whether these can be aligned and extracted into one: a decoder in the
trinity-user-agents Rust core (already linked into iOS, Android, dot.li and desktop) plus one
TypeScript package for the Node tools.

## Drawbacks

- Two new multicodec codes to agree on and register.
- A Capacity reference is about 80 bytes; a Levity one is 38.
- A site on both backends is uploaded twice and costs one more DotNS read per resolve.
- Capacity code already calls a bare `data_root` a "CID".
- A Capacity CID pasted into an IPFS gateway fails.

## Testing, Security, and Privacy

- Shared test vectors: both namespaces, text form, bare-CID shorthand, unknown namespace, unknown
  tag; tree roots for 1 chunk, 2 chunks and a short last chunk; a chunk proof with a wrong count.
- Local end-to-end: `ppn` ([previewnet-engine](https://github.com/paritytech/previewnet-engine)) with dot.li in `rpc-gateway` mode.
- Integrity depends only on the identity. Chain, bucket and provider are untrusted.
- A provider serves any hash it holds to anyone who names a bucket it serves. Fine for public
  sites, not for private data.
- A record outlives a lapsed storage agreement; the name then points at nothing.

## Performance, Ergonomics, and Compatibility

- **Performance:** one more DotNS read per resolve. A CAR blob is downloaded fully before first
  paint, as on Levity today.
- **Ergonomics:** publishers get one more deploy target. Product developers see no change.
- **Compatibility:** nothing breaks. Old hosts ignore `content.alt` and `icon.alt`. They fail only
  for a name whose `contenthash` is not `ipfs-ns`, which is rollout step 5.

## Alternatives considered

| Alternative | Why not |
|---|---|
| SCALE struct under a new `contenthash` kind ([technical-design #5](https://github.com/paritytech/technical-design/pull/5)) | DotNS-only; own version and format fields; unusable in CID-typed slots |
| CID with an identity multihash over `SCALE(bucket_id, data_root)` | Not a hash; puts location into identity |
| Capacity reference under `0xe301` | Old hosts and gateways try IPFS and fail with a misleading error |
| Both references in one `contenthash` value | Breaks every old host |
| `bucket://<bucket_id>/<data_root>` URI | No chain, size or version; a second parser |
| Capacity hashes like IPFS | Fixes codec and chunking; changes much of Capacity |

## Prior Art and References

- [EIP-1577](https://eips.ethereum.org/EIPS/eip-1577)
- [multicodec table](https://github.com/multiformats/multicodec/blob/master/table.csv), private-use range `0x300000–0x3FFFFF`
- Filecoin piece CIDs; FRC-0069 puts the size into the multihash
- Capacity design: [`web3-storage/docs/design/scalable-web3-storage.md`](https://github.com/paritytech/web3-storage/blob/babd2b3abaa14e9cc8f4996c6ca1ea38caf4a53f/docs/design/scalable-web3-storage.md)
- Checked against web3-storage [`babd2b3a`](https://github.com/paritytech/web3-storage/commit/babd2b3abaa14e9cc8f4996c6ca1ea38caf4a53f), polkadot-bulletin-chain [`5f51d6fd`](https://github.com/paritytech/polkadot-bulletin-chain/commit/5f51d6fd0a3e297b479bf16508ac9d72edf7a629), trinity-user-agents [`be155df1d`](https://github.com/paritytech/trinity-user-agents/commit/be155df1d7364706fe8ec0ba55678cbf10296906), host-spec [`adb3989`](https://github.com/paritytech/host-spec/commit/adb3989208ae1c2107dbf0159611353e6989422c)

## Unresolved Questions

### Decisions needed

| # | Decision | Proposed | Who |
|---|---|---|---|
| D1 | Identity as a CID with a tree-hash multihash, or a plain struct | CID | Storage, Hosts |
| D2 | **`size` in the reference: variant A or B** ([web3-storage #638](https://github.com/paritytech/web3-storage/issues/638)) | A | Storage, Hosts |
| D3 | The two new codes and their names | Private-use now, register later | Storage |
| D4 | **How `chain` is identified: genesis hash or some chain id** (para id, CAIP-2 style id, stack descriptor role). A genesis hash changes on every testnet reset; a chain id needs a registry | 32-byte genesis hash | Storage, Hosts |
| D5 | Text record key and list syntax | `content.alt`, comma-separated | DotNS, Hosts |
| D6 | Site packaging: CAR blob or Capacity file tree | CAR blob | Storage, Applied engineering |
| D7 | Immutable only, or also links by sequence number | Immutable only | Storage |
| D8 | Dual publishing in the transition ([#5](https://github.com/paritytech/technical-design/pull/5) yes, [#14](https://github.com/paritytech/technical-design/pull/14) no) | Yes, through `content.alt` | Storage, Applied engineering |
| D9 | Which backend a host tries first | Host policy | Hosts |
| D10 | Icons: `icon.alt` or a wider `icon.cid` | `icon.alt` | Hosts |
| D11 | Where the spec lives | trinity-user-agents RFC, linked from here | all |
| D12 | Where the single decoder lives | Rust core plus one TypeScript package | Hosts |
| D13 | MMR proof on the read path | Drop it | Storage |
| D14 | Preimage API and product identifiers on Capacity ([#14](https://github.com/paritytech/technical-design/pull/14) options A/B/C, [#7](https://github.com/paritytech/technical-design/pull/7)) | Out of scope | Storage, Hosts |
| D15 | Which of polkadot-web, bulletin-deploy, the `-v2` mobile repos, `polkadot-desktop-community*`, triangle-js-sdks still ship | — | repo owners |

### Questions for the Storage team

1. Which chain holds the Capacity pallet per network, and when does [polkadot-bulletin-chain #861](https://github.com/paritytech/polkadot-bulletin-chain/pull/861)
   land? ([#5](https://github.com/paritytech/technical-design/pull/5) and [#7](https://github.com/paritytech/technical-design/pull/7) say Asset Hub, [#14](https://github.com/paritytech/technical-design/pull/14) says Bulletin, previewnet runs a separate parachain.)
2. When the pallet moves, are bucket ids kept, or is every site re-published?
3. Is `leaf_version` the only thing that changes the tree?
4. Will there be a written `data_root` spec with test vectors?
5. Will a provider report its chain's genesis hash ([#597](https://github.com/paritytech/web3-storage/issues/597))?
6. Must site-hosting providers register an HTTPS DNS multiaddr with CORS ([#619](https://github.com/paritytech/web3-storage/issues/619))?
7. Who renews an agreement for a published site, and should there be a grace period after
   `expires_at` ([When a storage agreement ends](#when-a-storage-agreement-ends))?
8. When and under which names are the TypeScript and Rust packages published ([#516](https://github.com/paritytech/web3-storage/issues/516))?
9. Does `size` in the reference close the range-read question in [#638](https://github.com/paritytech/web3-storage/issues/638), and does
   `GET /blob/{data_root}` become the fetch path for a CAR site?

### Unknowns to verify

| # | Unknown | How |
|---|---|---|
| U1 | Can a third party upload to the live previewnet provider | Try it; else `ppn` locally |
| U2 | Do Swift and Kotlin CID libraries parse an unknown multihash code | Small test per platform |
| U3 | Do the iOS and Android CAR unpackers and the desktop gateway path verify block hashes | Read the code |
| U4 | Does `@ensdomains/content-hash` fail cleanly on a private-use namespace | Unit test |
| U5 | Can dot.li in light-client mode read Capacity chain state | Read `@parity/truapi-provider` |
| U6 | Largest blob a provider accepts | Capacity code and config |
| U7 | Format of `metadata_uri` in the playground and CDM registries | Read the contracts |
| U8 | A base32 CID with private-use codes is 64 characters, one over the DNS label limit | Do not use it as an origin label before the codes are registered |

Assumed without evidence: hosts can reach providers over HTTPS from a browser origin; the Storage
team accepts wrapping `data_root` in a CID.

## Future Directions and Related Material

- A Capacity file-tree codec: per-file fetch, no re-upload of unchanged files.
- A mutable Capacity namespace.
- JAM DA as a namespace.
- Cache / Metanode `get_preimage()` keyed by the identity CID.
- Preimage lookup and product writes on Capacity ([technical-design #7](https://github.com/paritytech/technical-design/pull/7), [#14](https://github.com/paritytech/technical-design/pull/14)).
