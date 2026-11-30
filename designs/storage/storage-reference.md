# Storage reference: one format for Levity CIDs and Capacity content

|                 |                                                                                                   |
| --------------- | ------------------------------------------------------------------------------------------------- |
| **Start Date**  | 2026-11-30                                                                                        |
| **Description** | One reference format that lets DotNS records and host APIs point at content on Levity or Capacity. |
| **Authors**     | Branislav Kontur                                                                                  |
| **Relates to**  | technical-design #5, #7, #11, #13, #14, #15; web3-storage #132, #597; polkadot-bulletin-chain #861 |

Names: Levity is Bulletin Chain storage. Capacity is Web3 Storage. `capacity-ns` and
`capacity-tree-v1` are placeholder names for two new codes.

Sources checked on 2026-11-30: web3-storage `origin/dev` `babd2b3a`, polkadot-bulletin-chain
`origin/main` `5f51d6fd`, technical-design open PRs and issues, host-spec `adb3989`,
trinity-user-agents `be155df1d`, the live multicodec table.

## Summary

The Product platform references stored content by IPFS CID only. This design defines a **storage
reference**: a small binary value that names the storage system, identifies the content in a
self-verifying way, and says where to find it. It covers Levity CIDs (unchanged) and Capacity
content (`bucket_id` + `data_root`), and leaves room for further backends.

A DotNS name can carry several references to the same content, one per backend, so sites can live
on both systems during the transition and old hosts keep working.

The design does not change the DotNS contracts, does not add IPFS or bitswap to Capacity, does not
define how products write to Capacity (technical-design #7), and does not change the preimage API.

## Motivation

### Background

- A DotNS `contenthash` holds `0xe301 ‖ CID` (EIP-1577, `ipfs-ns`). Seven hosts and tools decode it
  independently and reject anything else ([Existing decoders](#existing-contenthash-decoders)).
- Capacity identifies content by `data_root`, a blake2b-256 Merkle root over 256 KiB chunks.
  Providers look content up by hash alone. `bucket_id` is an access gate and the way to find the
  providers that hold the data.
- The same bytes never get the same 32-byte id on both systems: Levity hashes `data`, Capacity
  hashes `0x00 ‖ data` even for one chunk.
- technical-design #5 proposed a DotNS-only record. Its tree description is outdated (no zero
  padding since 2026-10-15), its transition cannot work with one `contenthash` slot, and its proof
  step cannot be executed against the provider API. None of its 18 review threads is resolved.
- technical-design #11 asks for a generic content reference. Nobody owns it.

### Requirements

1. Existing records and CID strings stay valid, with no migration.
2. One format for every place a reference appears: DotNS records, manifests, host APIs, caches.
3. Self-verifying: a host never trusts a provider or a gateway for content.
4. Carries what a host needs to locate Capacity content, including which chain holds the bucket.
5. A name can point at the same content on more than one backend.
6. Survives changes in Capacity: chunk size, tree shape, file-system layer, the chain the pallet
   lives on.
7. Room for more backends (JAM DA) and for mutable references later.
8. An unknown reference kind gives a clean "unsupported" result, never a crash.

## Stakeholders

- Storage team (Capacity, Levity)
- Hosts / Trinity (Rust core, iOS, Android, dot.li, desktop)
- DotNS
- Applied engineering (deploy tooling, product SDK)
- Metanode / Cache (one content key across backends)

Not yet discussed with anyone. Reviewer positions on #5 are listed under
[Unresolved Questions](#unresolved-questions).

## Explanation

### Model

A reference has three parts:

| Part | Meaning | Trusted? |
|---|---|---|
| Namespace | Which storage system | — |
| Identity | What the content is. Always a CID | Yes: every byte is checked against it |
| Locator | Where to find it | No: a wrong locator can only make content unavailable |

For Capacity the identity is a CID whose multihash is the Capacity tree hash. `data_root` is a real
hash of the content, so this is an honest CID. Filecoin piece CIDs use the same pattern
(`fil-commitment-unsealed` 0xf101 with `sha2-256-trunc254-padded` 0x1012).

### Binary encoding

```
storage-ref := varint(namespace) body
```

| Namespace | Code | Body |
|---|---|---|
| `ipfs-ns` (Levity) | `0xe3`, existing | `CID` (v0 or v1) |
| `capacity-ns` | private-use `0x300000` until registered | below |
| reserved: Capacity mutable, JAM DA | new codes | new bodies |

Capacity body:

```
CIDv1( codec, multihash( capacity-tree-v1, 32, data_root ) )     identity
varint(size)              byte length of the content             identity
chain    32 bytes         genesis hash of the chain holding the bucket   locator
varint(bucket_id)                                                locator
( varint(tag) varint(len) bytes )*    optional fields, ascending tag; unknown tags are ignored
```

- `capacity-tree-v1` is a new multihash code (private-use `0x300001` until registered). It means
  exactly Capacity `leaf_version = 1`: blake2b-256, leaf `H(0x00‖chunk)`, node `H(0x01‖l‖r)`,
  256 KiB chunks, RFC 9162 tree shape. A new chunk size or tree shape gets a new code.
- `codec` says what the bytes are: `raw` 0x55 for a blob, `car` 0x0202 for a site packed as a CAR.
- `size` is mandatory. A verified range read needs the true chunk count, and the size is known
  before any provider is contacted.
- `chain` is mandatory. Bucket ids are a per-chain counter and Capacity carries no chain identity
  (web3-storage #597).
- Not in the reference: providers (read from chain), MMR leaf index or proof, "latest in bucket".

Examples:

```
Levity (the test site w3sdemobkontur, 38 bytes):
  e3 01 | 01 70 12 20 b389…7f09

Capacity (same site as a 493-byte CAR in bucket 7, 79 bytes):
  80 80 c0 01                      capacity-ns
  01 | 82 04 | 81 80 c0 01 20 <data_root 32B>     CIDv1, car, capacity-tree-v1
  ed 03                            size 493
  <genesis hash 32B>               chain
  07                               bucket_id
```

### Text encoding

One rule for every string slot:

- the multibase string of the binary form (base32 lower `b…`, or hex `f…`);
- a bare CID string is shorthand for `ipfs-ns`. It cannot be confused: a bare CIDv1 decodes to
  first byte `0x01`, a `storage-ref` never does, and CIDv0 starts with `Qm`.

Every CID string in use today is therefore already a valid reference string.

### Where references are stored

| Slot | Today | With this design |
|---|---|---|
| DotNS `contenthash` | `0xe301 ‖ CID` | One `storage-ref`, the primary. Stays `ipfs-ns` during the transition |
| DotNS text record `content.alt` (new) | — | Comma-separated reference strings: the same content on other backends, in publisher order |
| Manifest `icon.cid` | Levity CID string | Unchanged. New optional `icon.alt`; old hosts ignore it |
| TrUAPI `ImageSource` / `ImageReference` | `Bulletin(String)` | New variant carrying a `storage-ref` |
| TrUAPI preimage key | 32-byte blake2b digest | Unchanged |
| Host caches | CID string or hex of the stripped `contenthash` | Keyed by the identity CID |

`contenthash` and `content.alt` are written in one `Utility.batch_all`, so both always describe the
same site version.

### Host resolution

Per DotNS node (root name and each `app.` / `worker.` / `widget.` subname):

1. Read `contenthash` and `content.alt`. Decode every reference.
2. Drop references whose namespace, codec or multihash the host does not support.
3. Order the rest by host policy and try them in turn.
4. Never mix files from two references within one load.
5. If nothing is left, report "unsupported content kind".

Fetching a Capacity reference:

1. Match `chain` against the chains the host knows from the stack descriptor.
2. Read `Buckets[bucket_id].primary_providers`, then each `Providers[account].multiaddr`, and keep
   the HTTPS ones. The `storage-provider` URLs in the stack descriptor can serve as a first step.
3. Read with `GET /read?bucket_id&data_root&offset&length`. Each chunk comes with an inclusion
   proof; verify it against `data_root` using the chunk count derived from `size`.
4. A bad proof or an error means try the next provider. Verified chunks that do not add up to
   `size`, or a root that no provider can satisfy, mean the record is wrong: stop, do not retry.
5. Hand the verified bytes to the existing CAR unpacker.

### Site packaging

A site is stored on Capacity as the same CAR the deploy tool builds today, as one blob
(`codec = car`). Every host already unpacks CARs. The Capacity file-system layer is not used: it is
three weeks old, single-writer, bucket-bound, and trusts the provider for its root.

### Mutability

DotNS references are immutable. Updating a site is a DotNS write. The bucket writer and the name
owner are different accounts, so a "latest in bucket" reference would let the bucket writer change
a site without touching DotNS.

### Rollout

1. Spec and test vectors: format, tree hash, text form.
2. One decoder in the Rust core and one TypeScript package; hosts switch with no behaviour change.
3. Hosts read `content.alt` and fetch from Capacity. dot.li first.
4. Deploy tool writes both: `ipfs-ns` in `contenthash`, `capacity-ns` in `content.alt`.
5. After hosts have shipped, a site may put the Capacity reference in `contenthash`.

### Repos that change

| Repo | Change | Size |
|---|---|---|
| technical-design | This design; #5 reduced to "sites on Capacity" on top of it; closes #11 | M |
| trinity-user-agents (RFCs) | `docs/rfcs/product-manifest.md:94,270` ("IPFS codec only"), `Icon`; format RFC with vectors | M |
| host-spec | §N.2, §N.4 (`N-shared-infrastructure.md:41-43,66-72`), §F.1, §F.6, §F.7 (`F-manifests.md:9-20,139-161`) | S |
| multiformats/multicodec | Register the two codes | S |
| web3-storage | Written `data_root` spec with vectors; chain identity in `/info` (#597); HTTPS multiaddr (#619); published packages (#516, #48). No pallet change | M |
| trinity-user-agents (Rust core) | `StorageRef` codec beside `BulletinCid`; provider fetch and verify; `stack.rs:66-87` reads `services[]` and the Capacity chain; new image variants; uniffi and wasm exports | L |
| trinity-user-agents (iOS, Android) | Use the core decoder; read `content.alt`; cache keys; fetch through the core | M each |
| dotli-community | `packages/resolver`, `packages/content`, `packages/storage`, `packages/protocol/src/schema.ts:106-123`, `packages/config` | L |
| polkadot-desktop | `ipfs/service.ts:147`, `manifest/gateway.ts:39-46`, environment schema; bump `@parity/truapi` | M |
| brevity-dozer | `brevity-product-loader`: decoder, new block source, store keys | M |
| useragent-kit | `crates/host-encoding/src/dotns.rs:328`, `host-chain-core` | M |
| polkadot-app-deploy | `deploy.ts:485`; `dotns.ts:4712-4725` (throws unless IPFS); `manifest/byte-budget.ts`; Capacity upload | L |
| dotns-sdk | `packages/cli/src/bulletin/cid.ts:42-56`, `commands/contentHash.ts`, UI resolver store | M |
| product-sdk | `packages/renderer/src/validate.ts:570-584`; `packages/cloud-storage` if products get a reference-typed API | M |
| dotns (contracts) | None | — |

## Existing contenthash decoders

Seven independent decoders, no shared code.

| # | Where | Language | Library | Link |
|---|---|---|---|---|
| 1 | dot.li | TypeScript | `@ensdomains/content-hash` | [decodeIpfsContenthashResult.ts#L17](https://github.com/paritytech/dotli-community/blob/141d5051c2028fc7ed45840b294fce392c902f1a/packages/resolver/src/decodeIpfsContenthashResult.ts#L17-L30) |
| 2 | polkadot-desktop | TypeScript | `@ensdomains/content-hash` | [service.ts#L147](https://github.com/paritytech/polkadot-desktop/blob/db30cb6480759038b7da12d91db03ff29829c9d8/src/domains/network/ipfs/service.ts#L147-L157) |
| 3 | polkadot-web | TypeScript | `@ensdomains/content-hash` | [ipfs.ts#L27](https://github.com/paritytech/polkadot-web/blob/main/src/lib/dotns/ipfs.ts#L27-L38) |
| 4 | iOS host | Swift | hand-written | [DotNsContractApi.swift#L23](https://github.com/paritytech/trinity-user-agents/blob/be155df1d7364706fe8ec0ba55678cbf10296906/hosts/ios/Packages/Products/Sources/Products/DotNs/DotNsContractApi.swift#L23-L40) |
| 5 | Android host | Kotlin | hand-written | [RealDotNsContractApi.kt#L110](https://github.com/paritytech/trinity-user-agents/blob/be155df1d7364706fe8ec0ba55678cbf10296906/hosts/android/feature/dotns/impl/src/main/kotlin/io/paritytech/polkadotapp/feature_dotns_impl/data/contract/RealDotNsContractApi.kt#L110-L122) |
| 6 | brevity-dozer | Rust | hand-written | [contenthash.rs#L10](https://github.com/paritytech/brevity-dozer/blob/0fb3fa214c8abeb7a33a7db0db60c257ea069c8e/core/crates/brevity-product-loader/src/contenthash.rs#L10-L22) |
| 7 | useragent-kit | Rust | hand-written | [dotns.rs#L328](https://github.com/paritytech/useragent-kit/blob/3ebff37c28a8c551ddd0b6c08686517070d00cc5/crates/host-encoding/src/dotns.rs#L328) |

Encoders, for completeness:

| Where | Link |
|---|---|
| `dotns` CLI | [cid.ts#L42](https://github.com/paritytech/dotns-sdk/blob/3958467d59fd9fc8c59dbe4639968126b1987380/packages/cli/src/bulletin/cid.ts#L42-L44) |
| polkadot-app-deploy | [deploy.ts#L485](https://github.com/paritytech/polkadot-app-deploy/blob/808f6f7340c3642a962e41e53449a4d5dd430d89/src/deploy.ts#L485-L493) |
| bulletin-deploy | [deploy.ts#L350](https://github.com/paritytech/bulletin-deploy/blob/main/src/deploy.ts#L350-L358) |

**TODO:** check whether these can be aligned and extracted into one: a single decoder in the
trinity-user-agents Rust core (already linked into iOS, Android, dot.li and desktop), plus one
TypeScript package for the Node tools.

The polkadot-web and bulletin-deploy links point at `main`; the others are pinned to a commit.

## Drawbacks

- Two new multicodec codes to agree on and register.
- A Capacity reference is about 80 bytes, against 38 for a Levity one.
- A site on both backends is uploaded twice and costs one extra DotNS storage read per resolve.
- "CID" already means a bare 32-byte `data_root` inside the Capacity code base. Wrapping it in a
  real CID needs clear wording to avoid confusion.
- A Capacity CID pasted into an IPFS gateway fails.

## Testing, Security, and Privacy

- Test vectors shared by every implementation: encode/decode of both namespaces, the text form,
  bare-CID shorthand, unknown namespace, unknown optional tag, tree-hash roots for 1 chunk,
  2 chunks, a short last chunk, and a chunk-proof check with a wrong chunk count.
- Local end-to-end: `ppn` (previewnet-engine) boots Asset Hub, Bulletin, Web3 Storage and a
  provider; dot.li runs against it in `rpc-gateway` mode.
- Integrity rests only on the identity. The chain, bucket and provider are untrusted locators.
- A provider serves any hash it holds to anyone naming a bucket it serves. This is fine for public
  sites and must not be relied on for private data.
- A record outlives a lapsed storage agreement: the name then points at nothing.

## Performance, Ergonomics, and Compatibility

### Performance

One more DotNS storage read per resolve. A CAR blob is downloaded fully before first paint, as on
Levity today. Provider reads are capped at 4 MiB per response and need paging.

### Ergonomics

Publishers see one more deploy target. Product developers see no change unless they use the new
image variant.

### Compatibility

Nothing that works today breaks. Old hosts ignore `content.alt` and `icon.alt`. Old hosts break
only for a name whose `contenthash` holds a non-IPFS reference, which is rollout step 5.

## Alternatives considered

| Alternative | Why not |
|---|---|
| Plain SCALE struct under a new `contenthash` kind (technical-design #5) | DotNS-only, needs its own version and format fields, cannot be used in CID-typed slots, no hash agility |
| Custom CID with an identity multihash over `SCALE(bucket_id, data_root)` | A CID in syntax only; location baked into identity |
| Capacity reference under `0xe301` | That prefix means "fetch from IPFS"; old hosts and gateways try and fail with a misleading error |
| One `contenthash` value holding both references | Breaks every old host |
| `bucket://<bucket_id>/<data_root>` URI | No chain, size or version; needs a second parser next to the binary form |
| Make Capacity hash like IPFS | Rejected in #5 for good reasons: it fixes codec and chunking and changes a large part of Capacity |

## Prior Art and References

- [EIP-1577](https://eips.ethereum.org/EIPS/eip-1577), [multicodec table](https://github.com/multiformats/multicodec/blob/master/table.csv) (private-use range `0x300000–0x3FFFFF`)
- Filecoin piece CIDs; FRC-0069 (`fr32-sha256-trunc254-padbintree` 0x1011) embeds size in the multihash
- Capacity design: `web3-storage/docs/design/scalable-web3-storage.md` (`:177-191` links, `:976-986` tree)

## Unresolved Questions

### Decisions needed

| # | Decision | Proposed | Who |
|---|---|---|---|
| D1 | Identity as a CID with a tree-hash multihash, or a plain struct | CID. franciscoaguirre prefers a struct; P1sar questions any change to referencing | Storage, Hosts |
| D2 | The two new codes and their names | Private-use now, register later | Storage |
| D3 | `chain` as a 32-byte genesis hash, a shorter prefix, or taken from the stack descriptor | 32 bytes | Storage, Hosts |
| D4 | `size` mandatory | Yes (mudigal also wants it kept) | Storage |
| D5 | Text record key and list syntax (`content.alt`, comma-separated) | As written | DotNS, Hosts |
| D6 | Site packaging: CAR blob or Capacity file tree | CAR blob | Storage, Applied engineering |
| D7 | Immutable references only, or also chain-resolved links by sequence number (eskimor) | Immutable only in v1 | Storage |
| D8 | Dual publishing during the transition (#5 says yes, #14 says no) | Yes, through `content.alt` | Storage, Applied engineering |
| D9 | Which backend a host tries first, and whether the publisher's order binds the host | Host policy | Hosts |
| D10 | Icons: add `icon.alt`, or widen `icon.cid` | `icon.alt` | Hosts |
| D11 | Where the spec lives and who owns it | trinity-user-agents RFC, linked from technical-design | all |
| D12 | Where the single decoder lives | Rust core plus one TypeScript package | Hosts |
| D13 | Drop the MMR proof from the read path | Yes | Storage |
| D14 | Preimage API and product-facing identifiers on Capacity (#14 options A/B/C, #7) | Out of scope here | Storage, Hosts |
| D15 | Which repos still ship: polkadot-web, bulletin-deploy, `-v2` mobile repos, `polkadot-desktop-community*`, triangle-js-sdks | — | repo owners |

### Questions for the Storage team

1. Which chain holds the Capacity pallet per network, and when does polkadot-bulletin-chain #861
   land? #5 and #7 say Asset Hub, #14 says Bulletin, previewnet runs a separate parachain.
2. When the pallet moves, are bucket ids preserved, or must every site be re-published?
3. Will `leaf_version` stay the only thing that changes the tree, so one multihash code per version
   is enough?
4. Will a written `data_root` spec with test vectors be published (mudigal asked for one)?
5. Will the provider expose its chain's genesis hash (#597)?
6. Must site-hosting providers register an HTTPS DNS multiaddr, and is CORS guaranteed (#619)?
7. Who watches agreement expiry for a published site, and what does the publisher do when a
   provider will not renew?
8. When and under which names are the TypeScript and Rust packages published (#516, #48)?

### Unknowns to verify

| # | Unknown | How to check |
|---|---|---|
| U1 | Can a third party upload to the live previewnet provider, and which version does it run | Try it; else use `ppn` locally |
| U2 | Do Swift and Kotlin CID libraries parse a CID with an unknown multihash code | Small test per platform |
| U3 | Do the iOS and Android CAR unpackers and the desktop gateway path verify block hashes (grep found nothing) | Read the code |
| U4 | Does `@ensdomains/content-hash` fail cleanly on a private-use namespace (matters at rollout step 5) | Unit test |
| U5 | Can dot.li in light-client mode read Capacity chain state (chain specs are compiled into `@parity/truapi-provider`) | Read the provider package |
| U6 | Is the 1024-byte text-record cap in the deploy tooling enough for several alternatives | About 130 characters per Capacity reference: yes for a handful |
| U7 | Largest blob a provider accepts, and whether large sites need a different packaging | Capacity code and config |
| U8 | Format of `metadata_uri` in the playground and CDM registries | Read the contracts |
| U9 | Base32 CID strings with private-use codes are 64 characters, one over the DNS label limit | Do not use the identity CID as an origin label until codes are registered |

### Assumed without evidence

- Hosts can reach providers over HTTPS from a browser origin.
- The Storage team accepts wrapping `data_root` in a CID.

## Future Directions and Related Material

- A Capacity file-tree codec, so files are fetched one by one and unchanged files are not
  re-uploaded.
- A mutable Capacity namespace (bucket plus sequence number or path).
- JAM DA as a further namespace.
- Cache / Metanode `get_preimage()` keyed by the identity CID across backends.
- Preimage lookup and product writes on Capacity (technical-design #7, #14).
