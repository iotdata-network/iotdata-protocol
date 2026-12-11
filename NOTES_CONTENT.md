# NOTES — Content: Advertisement, Request and Transfer

> Working note, 2026-09-17. Specifies the CONTENT mechanism (`IOTDATA_NODE_TLV_CONTENT`), which
> exists as a type but has no defined behaviour. Builds on
> [NOTES_DOWNSTREAM](NOTES_DOWNSTREAM.md), whose flood-and-hold rules carry every frame described
> here. To be folded into §5 and a new appendix.

---

## 1. Premise: symmetrical by design, downward by implementation

Content is **bidirectional and fully symmetrical**. A station can offer content upward; a gateway,
a relay or anything else can offer it downward, and either side can request. Nothing in the
encoding distinguishes the directions — a request is a request and a transfer is a transfer.

**Only the downward case is being implemented.** The upward case is the same machinery pointed the
other way, and is deliberately left unbuilt until something needs it.

There are two separable aspects, and conflating them is the mistake to avoid:

1. **The manifest** — advertising, offering or requesting a *transfer*, with the metadata that lets
   the other end decide whether it wants it: naming, size, encoding, integrity, expiry. Close in
   spirit to HTTP's content negotiation headers.
2. **The transfer** — moving bytes for an agreed **content-id**.

## 2. The content-id is the only thread, and provisioning is out of band

Every advertisable or requestable thing has a **content-id**: an opaque integer that ties the
manifest, the transfer, any caching and any signature stream together. The protocol carries nothing
else about identity.

**How a content-id comes to exist, and how it is withdrawn, is NOT the protocol's business.** A
gateway is handed content over MQTT; a relay might be given a file; either could have it baked into
a flash image. The protocol only ever advertises, requests and transfers. That boundary is what
lets the same module serve three very different nodes (§9).

**Signatures are not built in, but they are not optional either.** A signature is just another
content-id carrying another stream (§7), so the mechanism is reused rather than special -- and
every manifest must name one, leaving the decision of whether to FETCH it with the endpoint that
pays the airtime. An OTA is therefore always two content-ids: the object and its block hashes.

## 3. The manifest

**One manifest per MANIFEST TLV, and the content-id comes from the header.** An OTA exists in
flavours (platform, encoding), each flavour is its own content-id, and the receiving node picks --
so a frame offering several flavours carries several MANIFEST TLVs. The framing already allows a
repeated type: TLVs decode into a flat list, not a per-type slot, and **the protocol puts no limit
on how many a frame carries** -- the frame's own space is the only bound. `IOTDATA_TLV_MAX` (8 in
this library) is a DECODER-side RAM dimensioning choice, not a wire rule; a sender packing many
small TLVs into one frame is leaning on the receiver's dimensioning, so staying well inside it is a
practical courtesy rather than a constraint.

That one decision collapses the encoding. With exactly one manifest per TLV there is no repeating
group to delimit, no entry key and no nesting, so the manifest is **bitpacked positional** like the
transfer rather than a kvr:

```
MANIFEST                                       bytes
  header   : sub-kind:4 | tag:4 | id:24          4    id = the content-id; tag = generation (§5)
  size     : u24                                 3    of the ON-AIR object, before any decoding
  hash     : u64                                 8    CRC-64/XZ of the whole on-air object
  sig-id   : u24                                 3    the block-hash stream (§7); MANDATORY,
                                                      0 only in a signature stream's own manifest
  expiry   : u16                                 2    minutes from receipt; 0 = revoked,
                                                      0xFFFF = indefinite
  encoding : u8                                  1    content-type:4 | compression:4
  name     : NUL-terminated                      n+1  free text; a lone NUL is no name
                                        = 21 + name + 1
```

**Nothing is flagged, counted or conditional.** The one optional field has a natural absent value
instead: a bare NUL is no name.

**`sig-id` is mandatory** (§7 -- always provided, optional to use), which leaves `0` exactly one
legitimate meaning: **this IS a signature stream**, and naming one for it would recurse forever.
That is the base case rather than an exception, and it needs no flag because a `sig-id` of 0 is
*already* malformed by construction -- the allocation rule below makes the top 12 bits `0x000`
unassignable -- so the value was never available to mean anything else.

**The name is NUL-terminated rather than length-prefixed**, which costs exactly the same byte and
buys two things. A decoder can hand the name out as a C string in place, with no copy and no
terminator to append. And there is no length field that can disagree with the TLV's own length --
the same reason the CHUNKS runs walk themselves rather than carrying a count (§5).

22 bytes for a manifest with no name, 54 with a 32-byte one, against ~53 for the kvr shape this
replaces even before the name.

**`size` is u24, and u16 is not an option** even though the chunk index is one. They count
different things: the index counts chunks, so u16 buys `65536 x 32 = 2 MiB`, while `size` counts
BYTES, so u16 would buy 64 KiB -- below the realistic working range and below most of §11's airtime
table. The only route to two bytes is to count chunks and carry the final short chunk's length
separately, which is `u16 + u8` = the same three bytes with an extra field and a padding question
for the gross hash to answer. So the binding ceiling is the index's **2 MiB** (§4), `size` has
headroom it will never use, and the field stays byte-aligned at the content-id's width.

**Encoding is one byte of two nibbles, AND the name carries text.** The nibbles answer "can I
decode this at all", which every node including an 8-bit one must decide without parsing a string;
the name is for the human and for OTA platform/semver matching. This is exactly why HTTP separates
`Content-Type` from `Content-Encoding` from the entity -- and the two nibbles are precisely that
pair.

```
 7   6   5   4 | 3   2   1   0
 content-type  | compression
 ^ high bit of each nibble = proprietary
```

| content-type (what it is) | | compression (how it is wrapped) | |
|---|---|---|---|
| 0 | binary | 0 | none |
| 1 | bsdiff | 1 | heatshrink |
| 2 | tarball | 2 | xz |
| 3 | zipfile | 3 | gzip |
| 4-7 | (spare, standard) | 4-7 | (spare, standard) |
| 8-15 | proprietary | 8-15 | proprietary |

**The per-nibble proprietary bit earns its place**, because an unknown value means two different
things and the receiver should act differently: an unknown STANDARD value means "my firmware is
older than this manifest" and a newer build might handle it, while an unknown PROPRIETARY value
means "this was never meant for me". One bit distinguishes a version problem from a scope problem.

**Three bits is tighter than it looks.** A plausible compression list -- none, heatshrink, xz, gzip,
lz4, zstd -- already fills six of the eight standard slots, and content-types will fill just as
fast. The escape is that this is a kvr field: if the nibbles run out, a wider key can be added
later and old readers skip it, so the risk is bounded rather than structural.

**A compressed content-type must include something the small devices can actually decode.** An
xz/LZMA2 decoder needs its dictionary in RAM -- 64 KiB at the small end -- which is affordable on
an ESP32-C3 with ~200 KB free and impossible on an 8-bit part. Hence heatshrink in the standard
list, whose window is 256 bytes of state. Without it, "compressed" would silently mean "not for
small devices", which would undercut the entire point of advertising flavours and letting the
endpoint choose.

**No capability negotiation is needed anywhere.** The advertiser publishes every flavour it has and
the endpoint picks one it can handle; nothing has to announce which codecs it supports.

### The name, and where the spec stops

The name is **optional** -- content identified by its id needs none, and a calibration blob
legitimately has no use for one. **32 bytes is a recommendation, not a limit**: nothing breaks at
200, you simply fit fewer entries per advertisement frame (an entry is ~30 bytes without it, so 32
keeps four per frame and 64 drops it to three).

**What the name MEANS is not in this spec, and that is the boundary the whole design rests on.** The
protocol provides the tools to package, deliver and structure content -- the content-type and
compression nibbles, the sizes, the hashes, the ranges. What the content is FOR is the
application's, and a vendor's naming is precisely the thing a free-text field exists to let them do
their own way.

As **recommended practice** only, an OTA name of the shape `<app>-<platform>-<semver>` --
`sensor-esp32c3-0.9.9` -- works well, because an endpoint already reports exactly those three things
in `IOTDATA_NODE_TLV_VERSION`, so "is this for me?" is a comparison against values it already knows
about itself.

**A patch carries its own base, inside the patch.** There is no `base` field: a bsdiff or any other
patch format already states what it applies to, so duplicating it on the wire would be a second
source of truth for something the payload must get right regardless. The cost is named rather than
hidden -- an endpoint cannot tell from the manifest alone whether a patch matches its current build,
so either the name says so by convention (`sensor-esp32c3-0.9.8-to-0.9.9` takes the same shape as
the whole-image name) or the endpoint fetches and finds out. For the common case, where an
advertiser offers a patch and a whole image side by side as two flavours, the name is what an
endpoint compares and nothing is lost.

**Platform and version are deliberately NOT structured fields.** Making them real fields would buy
exact matching at the price of the protocol owning a platform registry and a version format, which
is a great deal of spec surface for something a string comparison handles -- and the constraint
would leak into every non-OTA use of content, where neither concept means anything.

### Packed positional, and what that costs

The codebase has both conventions and uses them for opposite reasons: STATUS, CONTROL and RECEIVE
are **kvr** (low volume, likely to grow, optional fields free when absent), while TABLE rows are
**packed positional** (repeated, fixed, high volume). One-manifest-per-TLV puts the manifest on the
packed side with the transfer, because the thing kvr is good at -- a variable set of optional
fields in one container -- stopped being the shape of the problem once the container held exactly
one entry.

**What kvr bought, and how much survives.** A kvr lets a field be added later and skipped by old
readers. Positional packing keeps a weaker form of that for nothing: the TLV carries its own
length, so a field **appended** after the name is simply never read by an old decoder, which stops
when it has consumed what it knows. Two rules make it work -- new fields go at the end, never
inserted among the existing ones, and the escape is one-way, since an old encoder cannot emit what
it does not know about. That is enough for a format whose shape is now fixed by the frame budget
rather than by negotiation.

**The content-id is u24** (§4 fixes the width), and it is the header's, not a field of its own.

### Several flavours are several TLVs, and need no fragmentation

Nine flavours at ~56 bytes with a 32-byte name is ~500 bytes, which does not fit one 233-byte
frame, so a full offer spans frames however it is encoded. It needs **no fragmentation mechanism**:
each frame carries as many COMPLETE manifests as fit -- four with 32-byte names -- and every frame
is independently useful, because each MANIFEST TLV is a whole statement about one content-id and the
receiver accumulates them by id. An advertiser with nine
flavours sends three frames. Inventing fragmentation for this would buy nothing.

### Who allocates a content-id

Not mandated by the protocol -- the id is opaque on the wire -- but **recommended as
`(station << 12) | counter`**, giving every station 4096 ids of its own. Any station that originates
content owns its id space, gateway, relay or endpoint alike, which is what lets the upward direction
work with no second mechanism: a sensor offering a calibration blob mints ids exactly as a gateway
does.

It also comes with a free validity check: station 0 is unassignable and 0xFFF is broadcast, so a
content-id whose top 12 bits are `0x000` or `0xFFF` is malformed by construction.

The alternative considered was a content-addressed id (the truncated hash of the object), which
would let two gateways agree on an id for the same bytes and share a cache. Rejected for now
because 24 bits gives roughly a 1% birthday risk at ~600 concurrently live objects, and the benefit
only appears where two gateways serve one fleet -- where duplicated caching is wasteful rather than
wrong. The failure mode would at least be bounded: a size or hash mismatch in the manifest, so
wasted airtime rather than a wrong flash.

**Expiry is an offset, never an absolute time.** Every node has a monotonic clock and none of them
need a shared time base; an advertisement floods within seconds, so offset-from-receipt is as
accurate as a wall-clock stamp and costs no RTC. Anything wanting to state a real time has
`IOTDATA_NODE_TLV_TIMESTAMP`.

**Minutes, not seconds.** u16 seconds caps at 18 hours, and §11 shows a 512 KiB transfer taking two
days at a 1% duty cycle -- the offer would expire mid-transfer. Minutes give 45 days, which covers
the worst transfer plus a node that only wakes daily, at a resolution far finer than anything an
expiry decides.

**0xFFFF means indefinite**, in keeping with the all-ones convention used for the downstream
sequence and the broadcast station. It is likely to be the COMMON case rather than an edge one: an
OTA should stay available until it is replaced. The consequence is that an indefinite entry never
ages out, so **eviction is its only backstop** -- if an advertiser dies without revoking, the entry
is immortal until a cache runs out of room. That makes the intermediate cache's own capacity bound
load-bearing rather than merely tidy.

**Revocation is expiry = 0.** Re-advertise the content-id with a zero expiry and every holder, cache
and requester drops it. No separate mechanism. A revocation differs from a merely-expired entry in
one way: it must ACTIVELY evict a cached copy, where an expired entry need only stop being
forwarded. It must also **destroy rather than mark** -- a cache that survives a reboot and kept the
revocation only as a live flag comes back serving revoked bytes.

**A manifest entry supersedes what a holder already has for that content-id.** If an entry arrives
for an id a node holds bytes for, and its total size or gross hash differs, the held bytes are
destroyed. That is what makes id reuse safe, since the recommended `(station << 12) | counter` wraps
after 4096; without it a cache serves the old object's chunks under the new id and the requester
fails verification over and over with nothing to tell it why. It also gives "content replaced in
place" for nothing: re-advertise the same id with new bytes and every holder discards and
re-fetches.

**The offset is NOT decremented when forwarded.** A manifest floods, and a flood propagates in
seconds, so adjusting the offset hop by hop would be arithmetic in exchange for nothing.

What keeps that safe is a constraint rather than a calculation: **only the advertiser originates an
advertisement, and everyone else forwards it verbatim.** An advertisement is not requestable -- there
is no "send me your manifest" -- so nothing downstream ever re-states one, and the offset cannot be
restarted by a cache that held the entry for a while. A relay that re-originated an advertisement
from its cache WOULD extend the lifetime indefinitely, so it must not; what a relay answers is range
requests, nothing else.

**Which makes periodic re-origination by the advertiser a requirement, not an optimisation.** An
advertisement's reach in time is the down path's broadcast slot expiry, NOT the manifest's own
expiry: it is a broadcast down frame, so once it ages out of the relays' slot tables nothing
re-delivers it to anybody. An entry with a 45-day or `0xFFFF` expiry is therefore invisible to a node
that joins the network, reboots, or comes back into range after that point -- and having decided an
advertisement is not requestable, that node has no way to ask. So the advertiser re-sends on an
interval comfortably shorter than the broadcast slot expiry. The cost is a few frames a week; the
alternative is a node that can never discover content that is sitting there indefinitely.

**A re-origination must bump the MANIFEST tag**, which is the generation (§5). Being shorter than
the slot expiry puts every refresh inside the dedup lifetime by construction, so a byte-identical
re-advert would be thrown by every relay that still remembers the last one. The generation is what
makes the frame differ.

## 4. The transfer: 32-byte chunks, fixed

An object is divided into **32-byte chunks, system-wide, with no negotiation.** Simplicity first;
the protocol can be revised after testing.

Chunks are addressed by a **u16 index**, which fixes the ceiling:

```
65536 chunks x 32 bytes = 2 MiB maximum object
```

A realistic object for these devices is **up to about 512 KiB** -- a 1 MiB OTA is unlikely on this
class of hardware -- so the ceiling is headroom rather than a constraint. Anything beyond it needs a
protocol revision, not a workaround.

Frame budget, on a 240-byte E22 sub-packet:

```
240 - 5 (header + presence) - 2 (TLV header)   = 233 bytes of value
   - 4 (the 32-bit content header)
   - 3 (one run descriptor)                    = 226
   -> 7 chunks x 32 = 224 bytes of data per frame, 2 spare
```

So a full CHUNKS frame is 238 of 240 (the table in §5), and an eighth chunk is unreachable -- it
would need 256 more bytes, not 2. What the u24 content-id buys is keeping that header at four bytes
rather than five, which is the byte that would otherwise have to come out of the payload -- see §3.

**Why 32 rather than 16**, since both were candidates. A frame's payload must be a whole number of
chunks, and 8, 16 and 32 all pack a frame identically well (224 of 240 bytes; 64 wastes 13% of every
frame, 128 wastes 40%). So between 16 and 32 the frame count is *identical* for every object size,
and so is the re-fetch cost of a bad signature block, which the block size sets rather than the
chunk. What differs is that 32 halves the have-bitmap and doubles the index ceiling. The one thing
16 buys, finer retransmission granularity, is moot: loss is frame-granular, so a lost frame loses
all seven chunks either way.

The **final chunk of an object is short** whenever the size is not a multiple of 32, and so is any
range containing it. The receiver clamps both from the manifest's total size; the wire has no
special case for either.

**SETTLED 2026-12-10, because that sentence reads two ways and a codec must pick one: the SENDER
PADS the short final chunk out to 32 bytes with zeros, and the receiver clamps its writes from the
size the manifest stated.** Matt's reason, and the better one: a chunk is always a regular size and
the manifest states the real one anyway, so padding keeps a CHUNKS frame **anonymously
interoperable** -- a relay can parse and forward one for an object whose manifest it has never seen,
which is the premise of a cache that answers promiscuously (§10). Two supporting reasons: a short
tail would make TRUNCATED and FINAL indistinguishable, and writing a partially-parsed frame into a
store is the one thing a receiver must never do; and it costs at most 31 bytes ONCE PER OBJECT,
against a frame table that already assumed a uniform 7 x 32. The padding is zeros specifically so
that two holders answering the same request build identical bytes.

## 5. The wire formats, and why the tag exists

All three sub-kinds share **one 32-bit header**, so a decoder reads four bytes and switches on a
nibble:

```
header (every sub-kind):   sub-kind:4 | tag:4 | id:24

MANIFEST : header | size:u24 | hash:u64 | sig-id:u24 | expiry:u16 | encoding:u8
                  | name:NUL-terminated                            (§3)
RANGES   : header | maxframes:4 | reserved:4 | [ start:u16, count:u8 ] * N
CHUNKS   : header |                            [ start:u16, count:u8, data ] * M
```

**The `id` is always the content-id**, in all three. **The `tag` means something different in each**,
which is what lets one header serve all of them:

| sub-kind | what the tag is |
|---|---|
| MANIFEST | the **generation** -- see below |
| RANGES | the requester's tag for this attempt |
| CHUNKS | the tag of the request being answered, echoed back |

**Neither carries a range count**, because both are derivable. In RANGES, `N = (len - 5) / 3` since
the descriptor is a fixed three bytes. In CHUNKS the runs are **interleaved**, each one's data being
`count x 32` bytes, so the structure walks itself until the TLV length is exhausted -- a single-pass
parse with nothing to disagree with itself, rather than a count field that could contradict the
payload. That the data runs are then non-contiguous costs nothing: each goes to a different offset
in the object, so a receiver was always going to copy them out one at a time.

**`count` stays u8 in both**, and the reason is asymmetric. A descriptor cannot be smaller than
three bytes whatever `count` is, since `start` needs sixteen bits on its own -- so narrowing it to
four bits only leaves the space idle. Meanwhile in RANGES a count is *not* bounded by one frame
(`maxframes` bounds the response instead), so u8 lets one descriptor ask for a 255-chunk run: a
whole window's worth of contiguous fetching in three bytes.

**`maxframes`**: 0 means 1, so a zeroed or forgotten field is conservative rather than bursty;
1-15 mean themselves. It is a CEILING, not a demand -- a responder sends the least of `maxframes`,
what the ranges call for, and what the requester's advertised window can carry (§10).

**Request order is priority, but a preference rather than a rule.** A responder fills in the order
given and SKIPS what it cannot serve, which is what lets a cache answer with the part it holds
instead of staying silent and forfeiting the point of caching. The requester never has to guess,
because the response echoes the ranges it actually served.

| frame | overhead | data | total of 240 |
|---|---|---|---|
| CHUNKS, one run | 7 | 224 (7 chunks) | 238 |
| CHUNKS, two runs | 10 | 192 (6 chunks) | 209 |
| RANGES, 4 ranges | 17 | -- | 24 |

`overhead` is the CONTENT value's own -- the 32-bit header plus one descriptor per run, plus
RANGES' maxframes byte -- and `total` adds the 7 bytes of frame and TLV header that every row
carries, which is why a 231-byte value is a 238-byte frame. (The second row read 202 until
2026-12-10, having been totalled without that 7; the codec's unit test now asserts all three.)

Note what the second row says: **a fragmented answer carries a whole chunk less than a contiguous
one**, which is a standing incentive for a responder to prefer long runs and for a requester to ask
for contiguous ranges. An eighth chunk is unreachable in any case -- it would need 256 more bytes --
so 238 is the shape of a full data frame.

### The MANIFEST tag is a generation, and it is load-bearing

A manifest has no request to match, so its tag carries the **generation**: incremented by the
advertiser each time it re-originates the same offer.

Without it the periodic re-origination §3 requires **cannot work at all**. A re-advert is
byte-identical to the one before, downstream identity is the hash of the whole frame, and the
re-origination interval must be SHORTER than the broadcast slot expiry -- so every refresh lands
inside the dedup lifetime by construction and is thrown by every relay that still remembers it.
Guaranteed suppression, every time, for the one message whose whole job is to keep arriving.

Bumping the generation makes the frame differ, which is exactly the mechanism
`IOTDATA_NODE_TLV_TIMESTAMP` exists for (NOTES_DOWNSTREAM §7) -- but free here, since the field was
otherwise idle. Four bits wrapping after sixteen generations is ample when generations are days
apart, and it gives a receiver a cheap way to tell a refresh from a changed offer without comparing
size and hash.

### Why the tag exists at all

**Downstream identity is the content hash** (NOTES_DOWNSTREAM §2). Without a tag, a lost response
that is re-requested produces a byte-identical frame, which every relay correctly throws as a
duplicate, and the transfer stalls until the dedup memory forgets it. The tag makes each attempt a
distinct frame. It is also the requester's only means of telling a fresh answer from a cached
replay.

### The tag is four bits, and that is conditional

Four bits wraps after **sixteen** requests. The tag's protection lasts only as long as the dedup
memory, which is bounded by the TTL *and* by the slot count -- and with 16 slots a station's chunk
frames evict each other after about sixteen frames. Those two numbers are the same order, which is
uncomfortably close: in the gap-filling phase at the end of a transfer, where scattered holes are
re-requested, a hole asked for again sixteen requests later can land on a tag whose earlier hash has
not yet been evicted, and that hole is then unfetchable until it is.

So the four-bit tag is taken **together with a short dedup lifetime for CONTENT frames -- of the
order of a minute** (§6). That is independently correct: a chunk frame's flood completes in seconds,
so remembering it for a day wastes dedup slots that are thrashing anyway. With a one-minute window
the tag-width question retires entirely.

> **TO TEST, deliberately.** This is the one decision here resting on an interaction rather than on
> arithmetic. The gap-filling phase must be exercised on real hardware with real loss -- scattered
> holes, repeated re-requests, several relays answering -- and the tag wrap watched for suppressed
> responses. If it bites, the fixes in order of preference are: shorten the content dedup lifetime
> further; widen the tag to eight bits at the cost of the unified header; or give content its own
> dedup table.


## 6. Content is an ordinary down frame

A chunk response floods, dedups and holds exactly like a command, and that is deliberate:

- a response can arrive **after the window that prompted it has closed** — propagation is not
  instant — and holding it is what saves the transfer rather than wasting it
- several relays may have heard the same request and answered it, so those byte-identical responses
  **must** dedup against each other, or every response is amplified N-fold. Dedup alone only
  discards the copies after they have been paid for; what stops them being transmitted at all is
  the down path's **answer jitter** (NOTES_DOWNSTREAM §4), and content is the case that jitter
  exists for -- independently generated answers fire at the same instant, where a flood's copies
  are naturally staggered

The station is in control: it paces its own requests against its battery, its window and what else
it is receiving. That is the system's premise and content does not get an exception.

**One thing content DOES need from the down path: a short dedup lifetime.** A chunk frame's flood
completes in seconds, so the day-long lifetime a command wants is wrong for it in both directions --
it wastes dedup slots that a transfer is thrashing regardless, and it is what makes the four-bit tag
(§5) marginal. CONTENT frames get a lifetime of the order of a minute. That is the cheaper half of
the BULK class and it is required, not deferred.

**Known residual, deferred**: with one shared slot table, a burst of chunk responses can still evict
an undelivered command, and the station cannot see that happening. The fix when it matters is the
other half of the same class bit, used purely as an eviction preference -- bulk evicted before
command. Not built for the first pass.

It has a second symptom worth recognising, because it presents as latency rather than as loss:
slots are delivered oldest-first, one per window, so a command arriving behind a burst of chunk
responses waits behind every one of them. Same bit, same deferral -- but the trigger to build it is
as likely to be a command that took an hour as one that vanished.

## 7. Integrity: a flat block-hash list, not a tree

The signature stream is another content-id whose bytes are **8-byte hashes of fixed 2 KiB blocks**
of the target object, in order: hash *k* lives at offset *8k*.

2 KiB is 64 chunks exactly, so a block boundary is always a chunk boundary and verification needs no
partial-chunk arithmetic.

**The block size is chosen for the cost that is ALWAYS paid, not the one that is almost never
paid**, which is the opposite of the intuition. The link already provides integrity: LoRa CRCs every
frame, so the protocol's problem is lost frames rather than corrupt ones. A 16-bit CRC admits
roughly 1 in 65536 corrupt frames, which at a 10% frame error rate is about a 0.7% chance of one
escape per 512 KiB transfer, and 0.02% for a 20 KiB delta. So the stream wants to be small (paid
every time) and the re-fetch is allowed to be large (paid almost never):

| block | blocks (512 KiB) | stream | overhead, always paid | re-fetch on mismatch |
|---|---|---|---|---|
| 512 B | 1024 | 8 KiB | 1.56% | 2 frames = 2 s |
| 1 KiB | 512 | 4 KiB | 0.78% | 5 frames = 4 s |
| **2 KiB** | **256** | **2 KiB** | **0.39%** | **10 frames = 8 s** |
| 16 KiB | 32 | 256 B | 0.05% | 74 frames = 58 s |

Per-chunk hashing is not a candidate at all: at 32-byte chunks it would be 128 KiB of hashes for a
512 KiB object, a 25% overhead.

At 2 KiB blocks and 32-byte chunks the stream overhead and the have-bitmap overhead come out
identical at 0.39%, so the two costs stay symmetric under further tuning.

**A signature stream is MANDATORY to provide and optional to use.** It is not the advertiser's
discretion to omit -- `sig-id` is a required manifest field (§3) -- because the stream exists
whether or not anyone fetches it, so offering it costs nothing, and it keeps the airtime decision
with the party that pays for it, which is the same principle as a station pacing its own requests.

**The one exception is the base case**: a signature stream's own manifest carries `sig-id = 0`,
since hashing the hashes would recurse without end. Its integrity comes from its manifest's gross
hash instead, which is what makes the recursion terminate cleanly rather than by special pleading. It also lets a node decide per transfer -- a
mains-powered relay can verify everything, a sensor on its last 10% can take the gross hash and
accept the risk of a whole-object re-fetch.


**A flat list, not a Merkle tree.** A tree earns its keep when you cannot fetch arbitrary parts of
the hash set; here the hash set *is* a range-fetchable content stream, so a receiver fetches the 8
bytes it needs for the block it holds, which is cheaper and simpler than a tree path. The list's own
integrity comes from its manifest entry's gross hash, so there is no chicken-and-egg.

**The algorithm is CRC-64/XZ**, for the gross hash and the block hashes alike. Throughput made no
difference to the choice -- 224 bytes per 0.8 s frame is about 280 B/s, so even 100 cycles a byte is
free -- so it rested on three other things. A CRC gives *provable* detection of short bursts, which
is what frame corruption looks like, where a general-purpose hash gives only a probability. A
different polynomial from the link's CRC-16 makes the two detections largely independent, and an
escape from the link layer is exactly what this exists to catch. And it has published test vectors,
so a gateway in C on Linux and a sensor on an 8-bit part can be *proven* to agree -- which matters
when the failure mode is "every block fails verification".

Truncated SHA-256 was rejected for a reason that is not technical and matters more: it would LOOK
like a security control while being 2^32 of collision work, inviting someone to believe the manifest
is authenticated when authenticity deliberately lives inside the payload (§8). A CRC makes the
intent unmistakable.

Eight bytes is chosen for integrity, not authenticity — see below — and should not be "upgraded" to
32 without recognising that it quadruples the stream.

## 8. The security model, stated as a decision

- **Integrity on the air**: the gross hash, and optionally the block-hash stream.
- **Authenticity inside the payload**: an OTA's own firmware signature lives *within* the package
  and is checked by the OTA code before anything is flashed.
- **Therefore the protocol needs no cryptography at all**, which is a large simplification and the
  reason the split is worth stating explicitly rather than leaving implicit.

The accepted cost: anyone can advertise a content-id and serve garbage, and the integrity check
catches it only *after* the node has spent the airtime and battery. Nothing without authenticity can
avoid that; it is named here so it is a decision rather than a discovery.

## 9. One module, one code path, and a backend per node

`iotdata_node_content.h` is initialised with a **backend**: a small set of accessors over the byte
ranges of a content-id. Everything above that seam is the same code on every node. There are **no
compilation options to enable or disable features**, and none are needed -- the nodes differ in
*what gets called*, not in what exists. A sensor never advertises and never serves a range, but the
advertise and serve paths are `static inline`; if nothing calls them they are never emitted. The
asymmetry lives entirely in the call pattern and the backend.

The one legitimate compile-time knob is the CRC-64 table: 2 KiB table-driven against a bitwise loop,
for a part that cannot spare the 2 KiB. That is a size/speed choice, not a feature.

**Gateway, relay and sensor are the same thing here.** They run identical logic and differ only in
how much of the object they start with and how large a pool they have to snoop from: a gateway is
handed the whole thing, a relay accumulates what passes it, a sensor accumulates what it asked for.
A relay's cache is a sensor's partial transfer that never completes and is never consumed -- the
same content-id keying, the same have-bitmap, the same ageing. So "abandon a transfer" and "evict a
cache entry" are one operation, and no cache-specific machinery is needed anywhere. Because a
content-id is just an integer, a file named for it is a complete store -- which also gives you
content loaded by copying a file, or baked into an image, with no extra mechanism.

### The seam

```c
typedef struct {
    bool     (*have)(uint32_t id, uint16_t chunk);
    int      (*read)(uint32_t id, uint32_t off, void *buf, size_t len);
    int      (*write)(uint32_t id, uint32_t off, const void *buf, size_t len);
    bool     (*create)(uint32_t id, uint32_t total);
    void     (*destroy)(uint32_t id);
    bool     (*complete)(uint32_t id);
    uint32_t (*space)(void);
} content_backend_t;
```

Three of those exist for reasons that are not obvious from "get and set any byte range":

- **`complete()` is what finalisation means, and it is per node.** The module can say "this id is
  whole and verified"; what happens next is not its business. A sensor marks an OTA partition valid
  and sets the boot flag, a gateway closes and fsyncs, a relay does nothing at all. Without this
  hook the application has to re-derive completion, which is exactly the OTA-specific logic that
  has to stay out of the module.
- **`have()` behind the seam is what makes the gateway cheap.** The have-bitmap must survive a
  reboot and the awkward question is where it lives. Behind the seam, that stops being one
  question: a gateway holding whole objects answers *always true* and stores no bitmap at all,
  while a relay or sensor keeps one wherever its own storage allows.
- **`read()` is required for verification, not only for serving.** To check a 2 KiB block the module
  must read back what it wrote, so any backend must be able to read whatever it can write. A
  write-only store cannot participate.

### What the backend owns, and what it does not

The backend owns storage, and those are its own policies with its own configurables (§12): where
the bytes live, the layout, write alignment and granularity, whether it persists at all, whether it
is writable at all (a read-only image-baked store can serve forever and never accumulate), its
capacity, the bitmap if it needs one, and what finalisation means.

The module owns the protocol: ranges, tags, the manifest table, demand tracking, block verification,
and the choice of *which* content to give up -- because demand is a signal only the module sees. So
capacity is the backend's question and priority is the module's: the module asks whether something
will fit, the backend says no, and the module picks the victim by least-recent demand and calls
`destroy()`.

### The three backends, and a fourth for tests

| node | store | starts with | finalisation |
|---|---|---|---|
| gateway | filesystem | whole objects, handed to it over MQTT | close and fsync; `have()` is always true, no bitmap |
| relay | partition | nothing; what passes it | none -- it never consumes what it holds |
| sensor | the partition it will flash from | nothing; what it asked for | mark the OTA slot valid, set the boot flag |

Relay and sensor are both ESP32 flash and are still **not** the same backend: one is an evictable
cache that is never read by its own node, the other is a single transfer that ends in a boot
decision.

A fourth **RAM backend, for the host harness**, is worth building first. It puts the whole module --
ranges, tags, the 4-bit tag wrap flagged in §5, gap filling, block verification, several holders
answering one request -- under host tests with scattered loss simulated and no hardware involved,
which is how everything else in this tree is proven.

**Caching in intermediates is optional and valuable.** A relay snoops chunk frames to fill its own
store, answers requests locally when it can, and snoops manifests to expire or drop what has been
withdrawn. A fleet behind one relay pulls the image over the **backhaul** once -- though the relay
still repeats it to each sensor in turn, which §11 shows is the cost that actually dominates.

## 10. The requester drives, and paces itself

- at most **one request outstanding** — the responder is then entirely stateless
- ask for what **fits the window that is open**, using the same airtime arithmetic the down path
  already uses (`iotdata_node_receive_fits_s`)
- keep a **have-bitmap**, which must persist: a transfer spans many wake cycles and probably a
  reboot. At 32-byte chunks a 512 KiB object is 2 KiB of bitmap and a 20 KiB delta is 80 bytes.
  Since the requester asks for contiguous ranges, reception is mostly in order, so a **high-water
  mark plus a short list of holes** holds the same state in tens of bytes and persists trivially --
  worth preferring before the bitmap becomes the thing that forces a filesystem onto a sensor. The
  module never sees any of this directly: it asks the backend's `have()` (§9), so each node
  represents the state however its own storage allows, and the gateway represents nothing
- verify a block as soon as its 64 chunks are present and its hash is known; re-request on mismatch
- the module's tick eventually reports **content available**, and the application asks it what
  arrived and hands the name to whatever consumes it

### The request is an ordinary uplink, and is answered promiscuously

A RANGES request is **not a frame of its own**. It is a TLV piggybacked on a cycle the station was
sending anyway, under the station's own advancing sequence -- one station, one sequence, unchanged
-- so asking costs no extra transmission and no extra wake.

It is answered **promiscuously**: whoever hears it and holds the bytes may answer, gateway, relay or
endpoint alike. That is the whole mechanism by which a cache is useful, and it needs no addressing,
no discovery, and no knowledge anywhere of who holds what.

**A request SHOULD carry a RECEIVE TLV. It must not be required to**, because the request and the
window are decoupled in time and the down path's hold is what decouples them:

```
cycle 21:  sensor sends data + RANGES, and does NOT open a window
           a relay hears it, builds the response, and holds it as an ordinary down
cycle 22:  sensor sends data + RECEIVE, and listens
           the relay's window snoop fires and delivers the held response
```

So a station may ask now and collect whenever suits its power budget, and a station that asks on
every twentieth cycle and listens on the one after is behaving correctly rather than exploiting a
loophole. The responder sizes its answer from the last window it snooped from that station, or from
the system default when it has none -- which makes `maxframes` conservative rather than wrong -- and
the response waits in a slot either way.

**A direct request is itself a witness.** The receive path discards a frame for a station it has
never snooped a window from, on the grounds that it cannot deliver to it (NOTES_DOWNSTREAM §4, step
5). A response built for a request we heard **directly** must be exempt: hearing the uplink is
proof the station is our neighbour, and without the exemption the sequence above would throw the
answer away one cycle before the window opens. A request arriving wrapped in a mesh FORWARD proves
nothing -- its sender is not our neighbour -- and is left to the ordinary rules; the answer still
floods, and whoever is that station's witness delivers it.

### What asking actually looked like when it was built (2026-12-10)

Two things this section states as general turned out to be about a SENSOR specifically, and the
distinction only became visible with a relay as the first requester.

**"A request is not a frame of its own" is a POWER argument, not a protocol rule.** The reason given
above is that piggybacking costs no extra transmission and no extra wake -- both of which are a
duty-cycled node's concerns. A relay is mains-powered and always on: it has no wake to avoid and no
cycle to wait for, and an 8-byte request frame costs it nothing worth saving. So the relay sends its
request STANDALONE, under its own advancing sequence, and that is correct rather than a shortcut.
A SENSOR is the node that must piggyback, and nothing above should be read as binding on a station
that was transmitting anyway.

**That exposed a missing primitive rather than a missing rule.** Every uplink the relay's node layer
could send was a REPORT, built from a subject by `iotdata_node_build()`. A request is not a report
-- nothing is being reported -- so it arrives with its value already in hand and no builder to
dispatch to. Hence `node_send_up()`, the counterpart of the down path's originate, which had no
equivalent because until now nothing needed one.

**`maxframes` IS HONOURED (2026-12-10, the same day the loop was proven).** It was deferred for an
afternoon and then built, because what it saves is not airtime -- the same frames fly either way --
but ROUND TRIPS, and on a duty-cycled node a round trip costs a WAKE CYCLE. At one frame per
request a 512 KiB image is ~2340 round trips; the field was always there to fix that.

Three things the implementation settled that this section did not say:

**THE RESPONDER STAYS STATELESS, by replaying.** §10 forbids a holder any per-requester memory, so
it cannot recall where the previous frame stopped. The caller passes back how many chunks it has
already served and the responder re-walks the ranges and discards that many. Deterministic in
(ranges, what is held), so the replay is exact; the cost is re-reading a few descriptors.

**THE RESUME POINT COUNTS WHAT WAS SERVED, NOT WHAT WAS ASKED FOR.** A range reaching past the end
of the object is clipped by §5, so the served sequence is shorter than the requested one -- and
resuming by the request's own counts lands in the wrong place for any clipped range, which is
exactly the partial holder a cache exists to be.

**A BURST CHANGES WHEN TO RE-ASK, not just how much arrives.** A re-ask bumps the attempt tag and so
invalidates every frame of a burst still in flight. A requester pacing on time-since-ask therefore
interrupts the answer it is waiting for as soon as the answer takes longer than the interval -- which
with a multi-frame burst draining on the holder's own tick is the normal case. Pace on SILENCE
instead: time since the later of the last ask and the last byte that landed.

**AND THE CEILING IS A BUDGET.** A burst is written strictly sequentially, so one frame lost in a
burst of n wastes the rest of it: large bursts amplify loss into wasted airtime rather than into
errors. The requester asks for the missing runs on the next exchange -- RANGES can name them exactly
-- so the cost is one extra round trip, not correctness. The relay asks for four.

## 11. Airtime, which disciplines all of the above

At 2.4 kbps, a 240-byte frame is roughly 0.8 s on air, carrying 224 bytes.

| object | frames | pure airtime | at 1% duty |
|---|---|---|---|
| 512 KiB image | ~2340 | ~31 min | ~2.1 days |
| 200 KiB image | ~915 | ~12 min | ~20 h |
| 75 KiB image | ~343 | ~4.5 min | ~7.5 h |
| 20 KiB bsdiff delta | ~92 | ~74 s | ~2 h |
| 5 KiB calibration blob | ~23 | ~19 s | ~30 min |

Frame counts are identical whether chunks are 16 or 32 bytes, since both fill a frame with 224.

So: encodings are not a nicety, they are the difference between feasible and not; expiry must
exceed the transfer duration with room to spare; and a relay cache is close to a necessity for a
fleet rather than an optimisation.

### The last hop does not amortise, and that is accepted

A relay cache takes the object off the **backhaul** once. It does nothing for the hop to the
sensors: the relay still transmits the whole object once per sensor, and that cost scales with the
fleet.

| | pure airtime | at 1% duty |
|---|---|---|
| 512 KiB to one sensor | 31 min | 2.1 days |
| 512 KiB to ten sensors | 5.2 h | **21 days** |

**Broadcast push was considered and rejected.** Pushing chunks to the broadcast station would serve
a whole fleet in one transmission, and the encoding already allows it, since CHUNKS is an ordinary
down frame. It fails on the receivers rather than on the sender. Endpoints wake, receive and sleep
on their own schedules, so a broadcast reaches only whoever happens to be listening at that instant,
which in a fleet of independently-cycling sensors is almost nobody. Making it work would mean
synchronising the fleet into a common receive window -- a scheduling mechanism and a shared time
base this system deliberately does not have -- and it would buy that by taking away the property the
whole design rests on, which is that the station decides when it listens.

So the cost stands, and the decision is to **state the scale of the system rather than engineer
around it**. This is a low-bandwidth, telemetry-oriented network. Large transfers, OTA included, are
the exception rather than the workload; they are long-winded by nature; and they should be
infrequent. Relay caching is the right answer for the backhaul and for a gateway serving several
relays, and the last hop is simply what it costs.

## 12. Configurables

They fall into two groups, and the split matters: the first group is the protocol and has to agree
across the mesh, the second is one node's private policy and nobody else can see it (§9).

Protocol, shared by everyone:

| knob | what it bounds |
|---|---|
| chunk size | **fixed at 32 bytes, not configurable** (16 was the alternative, see §4) |
| signature block size | 2 KiB, and a multiple of the chunk |
| manifests tracked | how many distinct content-ids a node keeps offers for |
| content-ids tracked | concurrent transfers and cache entries per node |
| max ranges per request | and with it the request frame size |
| content-id width | **fixed at u24**, which is what makes the frame land on 240 exactly |

Backend policy, private to one node:

| knob | what it bounds |
|---|---|
| `DOWN_CACHE_BYTES` | how much content this backend will hold, its only real limit |
| `CONTENT_CACHE_TTL_MS` | this backend's own data lifetime, capped by the manifest expiry |
| write granularity | the flash backends' alignment; the filesystem's is 1 |
| whether it persists, and whether it is writable at all | a read-only baked store serves and never accumulates |

## 13. Encoding shape, and the type space

**One CONTENT type (0x07) with a leading sub-kind nibble** -- MANIFEST / RANGES / CHUNKS -- rather
than three TLV types. That is the mechanism the system TLVs use generally, and it spends none of the
scarce type space. It costs nothing on the wire either, since the nibble shares the 32-bit header
with the tag and the id (§5).

**`request(CONTENT)` asks a node what it holds**, and the answer is a list of manifest entries --
which content-ids it has and what they are. That is a third thing alongside the two below it: an
advertisement is *pushed* by a holder, the bytes are *fetched* with RANGES, and this *enumerates*.

**An advertisement states an expiry; a response reports the remainder.** §3 forbids decrementing the
offset on a flood, because a flood takes seconds and the arithmetic would buy nothing -- but that
reasoning is false for a cache that has held an entry for a day, and such a holder knows exactly how
long it has been, since NODE's `status.content` obliges it to track that anyway. So a
`request(CONTENT)` response carries the expiry it has **observed remaining**, where an
advertisement **states** one from receipt. Same field, different semantics, and the rule that only
the advertiser originates an advertisement is untouched. See NOTES_NODE §3.8.

```c
#define IOTDATA_CONTENT_MANIFEST  0x0   /* one manifest, one content-id                    */
#define IOTDATA_CONTENT_RANGES    0x1   /* which chunks are wanted                         */
#define IOTDATA_CONTENT_CHUNKS    0x2   /* the chunks themselves                           */
```

**The names state what the TLV IS, not what it is doing.** A CHUNKS frame carries chunks whether it
was pushed, pulled, advertised or answered, and a RANGES frame is a set of ranges whoever sent it
and whichever direction it is travelling -- so neither name has to change for the upward case, or
for any future use that moves them for a different reason. Direction itself needs no values of its
own: it is carried by the sequence field, so the upward case reuses the same three kinds unchanged.

**Content is a node extension; the down path it rides on is core protocol.** The framing convention
and the flood-and-hold rules belong to the base, because a station cannot be addressed at all
without them (NOTES_DOWNSTREAM §1). The CONTENT TLVs and everything in this note sit above that, in
the same relationship the mesh has to the base: additive, and a node that never takes content is
still a correct node. The one thing content asks of the core -- the short dedup lifetime of §6 --
is a configurable of the core, not a content mechanism, and so is the answer jitter it relies on.

If a relay ever wants to filter on bulk versus metadata at the type level -- a plausible cache or
airtime policy -- promoting CHUNKS to its own type is a one-line change that leaves the manifest and
request encodings untouched. Un-spending a type slot is not.

> **DONE (2026-09-26), and it affects this space.** `IOTDATA_NODE_TLV_MESH_STATIONS` (0x08),
> `_MESH_PEERS` (0x09) and `_MESH_FILTERS` (0x0A) have been **folded into STATUS** and retired.
> They are now STATUS keys. The key space is **two linear ranges and nothing finer** -- `0x00..0x3F`
> any node, `0x40..0x7F` the mesh -- packed in the order things are invented, with no scalar/table
> sub-ranges and no arithmetic relating one key to another. Stations and filters sit in the ANY NODE
> range because neither is a mesh concept; peers is the only table in the mesh range. A table is
> described by an explicit `{count, entry, width, scope}` record, not derived. Asking for a table is
> `STATUS_REQUEST` with a scope bit, so their three request commands went too, and the per-type
> `row_size`/`is_table` machinery no longer exists.
>
> **Counts are scalars, and every scalar is emitted before any entry**, so a report whose tail is
> lost still says how big each table was. A caller asking only for a table's entries gets no count,
> and that is its own choice.
>
> **0x08-0x0A are free but NOT renumbered.** `TIMESTAMP` stays at 0x0B, so `SYSTEM_COUNT` is still
> 0x0C and there are three holes inside it. Moving TIMESTAMP down would shrink every per-type array
> by a quarter, but `0x08 << 3` is 0x40, which is `CONTROL_MESH_BASE` -- so the renumber needs the
> mesh CONTROL range moved to 0x48 first. Left for the node normalisation pass.

## 14. What has to change

- `iotdata_node_content.h` exists as a commented-out include in every app; it becomes the module
  described here.
- The CONTENT TLV gains the three sub-kinds -- MANIFEST, RANGES, CHUNKS -- and their codecs. The
  manifest is bitpacked positional, one per TLV, repeated per flavour (§3); it is NOT a kvr.
- Four backends behind one seam (§9): RAM for the host harness first, then the gateway's
  filesystem, then a sensor that can complete a transfer, then the relay's cache.
- The down path needs nothing new for the first pass except what it wanted anyway: the answer
  jitter (NOTES_DOWNSTREAM §4), a short dedup lifetime for content frames (§6), and the exemption
  that keeps a response to a directly-heard request (§10).
- **The advertiser re-originates its advertisement periodically** (§3) -- gateway application
  behaviour, not module behaviour, and the only thing that lets a late joiner discover content.
- A manifest entry that differs in size or gross hash **destroys** what a holder has for that id
  (§3).
- The eviction class bit (§6) when bulk starts displacing commands in practice.
- The upward direction, when something needs it.
- The chunk size is the parameter most likely to be revisited after testing. 16 bytes remains the
  alternative and changes nothing structural: only the bitmap size, the index ceiling and the
  chunks-per-block constant.

## 15. Asking what a node has: STATUS carries VOLUME, CONTENT carries DETAIL

DECIDED 2026-11-24 and BUILT by 2026-11-25, in the four steps below. It reversed a shape that was
already built: the question "what do you know about content" was answered by a **13-byte row per
object in STATUS** (`IOTDATA_NODE_STATUS_CONTENT_ENTRY`), unioning the store, the offers table and
the in-flight insert. That was the right first answer and the wrong steady-state one, for one
reason:

**THERE CAN BE A LOT OF CONTENT.** A per-object table inside STATUS makes a node's health report
grow with its disk, and STATUS's job is to be readable at a glance on a cadence. A listing on a
cadence is not a status; it is a listing that arrives whether or not anyone asked.

So the two questions separate, and each goes where it belongs:

    STATUS   VOLUME, in a fixed number of bytes: how many objects, how many bytes, how many
             complete and how many not, the average age, how many manifests, how much room is
             left. A SYSTEM-CONTEXT view -- enough to understand the shape of what a node is
             carrying, and to notice it filling up, without naming a single object.

             AND PROGRESS, AGGREGATED: chunks held against chunks wanted, summed over every
             object. That keeps the one thing the per-object table was actually watched for --
             "is anything moving" -- answerable at this level, which is what lets the table go
             without losing the instrument. Two numbers climbing together is a fleet making
             progress; held static under a non-zero want is a fleet that has stalled, and neither
             question needs an object named. The per-object version of the same question is
             CONTENT's, for whoever has decided which object they care about.

    CONTENT  DETAIL, and only when asked. Two scopes, and within each, everything or a selection:

                 manifests   all of them, or one named id
                 content     all of them, or a selection -- the SUPERSET, because a node can hold
                             an object no manifest describes

**THE STORE IS ABSTRACT; THE MANIFEST IS DESCRIPTIVE.** This is the line that decides what each
scope's record carries, and it is why the manifest must NOT be the vehicle for store facts:

    the store knows    an id, a size, how much is held, what state it is in, when it last moved.
                       Nothing about what the bytes MEAN. It does not know a name.
    the manifest knows a name, the exact on-air size, the gross hash, the signature stream, the
                       encoding, an expiry. It is somebody's STATEMENT about an id.

Returning a manifest to answer "what are you holding" conflates the two and lies by omission in
both directions: an object held by cable has no manifest and would be invisible, while a manifest
heard on the air describes an object that may not be here at all. The current STATUS row documents
exactly those two cases (`chunks total` 0 for the first, nothing held for the second) -- which is
the evidence that they are two different questions rather than one.

**WHAT THE CONTENT RECORD GAINS BY NOT BEING A STATUS ROW:** bytes instead of chunks. The STATUS
row carries `chunks_held` and `chunks_total` because thirteen bytes had to cover both tables, and a
chunk count cannot recover an exact size -- the final chunk is short whenever the size is not a
multiple of 32 (§4), so `chunks x 32` over-states by up to 31 bytes. A content record carries u24
bytes, the same width and unit MANIFEST's `size` already uses, and the loss goes away. It also
drops `expiry`, which was never the store's: an expiry is a property of an OFFER.

**SEQUENCING, and it is the opposite of the obvious order.** STATUS's table is the only instrument
that shows a transfer MOVING -- `chunks_held` climbing is the one number the content system tests
and the bench both watch, and the row builder's own comment says so. So the table is removed LAST:

    1  CONTENT answers `items` scope, for everything            DONE 2026-11-24
    2  CONTENT answers `manifests` scope, for everything        DONE 2026-11-24
    3  SELECTION: one id, or a chosen set, in either scope      DONE 2026-11-25
    4  STATUS's per-object table becomes the volume summary     DONE 2026-11-25

Removing it first would leave a window with no detail anywhere and blind the suites that watch a
transfer.

**WHAT STEP 1 BUILT, and the one thing it changed about the plan.** Sub-kind `0x3` INVENTORY, with
the shared header doing both jobs no new field had to: the **tag is the SCOPE**, so a reader knows
which question it is holding the answer to before parsing a byte, and the **id is the SELECTION** --
`IOTDATA_CONTENT_INVENTORY_ALL` (0) for everything or one content-id for one. That needed no new
mechanism at all, because §4 already makes `0x000xxx` unassignable, so 0 was never available to mean
an object; it is the same property `SIG_NONE` relies on. **Which is why step 3's single-id case
landed with step 1** rather than waiting: once the selection travels in the header there is nothing
left to design for it. What step 3 owed was a chosen SET rather than one id, which is below.

The entry is thirteen bytes, `id:u24 | state:u8 | flags:u8 | size:u24 | held:u24 | since_s:u16`,
repeated until the value is exhausted so the count is derived and cannot disagree with the payload.
Two flags: PERSISTENT, and DESCRIBED -- the single bit that says a manifest exists for this id,
which is the only cross-reference between the two scopes and deliberately carries no manifest
content. Eighteen entries fit a maximum-size value.

The scope is an **ENUM, not a bitmask**: `ITEMS` is 0 so that NO SELECTION lands on it, since "what
have you got" is the question with no qualifier and the items are the superset. A mask's 0 would
have had to mean "both", and both cannot ride in one value when each scope is its own sub-kind.

`manifests` is **REFUSED rather than answered empty** until step 2, and that distinction is the
point: an empty items answer means "I hold nothing", which is a fact, while an empty manifests
answer would mean "I offer nothing", which is a claim the code is in no position to make. The
refusal leaves a trace in `stat_reports_failed` and tells the truth.

**And the build seam changed to carry it** (`iotdata_node_build_fn`): a lone `uint8_t scope` cannot
carry a u24 content-id, so the seam now takes `sel`/`sellen` -- verbatim the bytes a REQUEST carries
after the subject, with the meaning belonging to the subject. That ended an adaptation already being
done by hand, since SETTINGS' builder always took that pair and the dispatch synthesised a
one-element list from the scope byte to feed it. It also means every subject can now be asked a
narrowed question over the air, where before only STATUS could: the REQUEST decoder read one byte,
for STATUS alone, and dropped the rest.


**WHAT STEP 2 BUILT, and the decision it turned on.** The manifests scope answers, and the entry it
repeats is **a complete MANIFEST value, nested whole** -- so this scope invents no record at all.
The alternative was obvious and would have been the mistake this whole section exists to prevent: a
flatter "manifest digest", a second encoding of the same facts, free to drift from the first, and
one that could not carry the NAME at all, since a name is variable-length and the digest would have
been fixed-width. A manifest value is already self-delimiting -- 21 fixed bytes then a
NUL-terminated name, which is what the name was made NUL-terminated for -- so nested entries pack
back-to-back and need no length, no count and no padding.

So the two scopes have two entry shapes, and that is the asymmetry the tag was put in the header
for: ITEMS repeats a fixed 13-byte record, MANIFESTS repeats whole manifest values, and a reader
knows which before it parses a byte. The items arithmetic is named `_item_count` / `_item_capacity`
for the same reason -- handed a manifests value, a length-only count answers confidently and
wrongly.

**NESTED, AND NOT N MANIFEST TLVs, which is what keeps a LISTING from being an ADVERTISEMENT.** §3
has it that a manifest TLV *is* an offer: a node that hears one adopts it. Answering "what
manifests have you got" with manifest TLVs would therefore turn one question into a burst of offers
at every node in earshot -- the precise burst the advertise cadence refuses to make, one at a time,
oldest first. Inside an INVENTORY value those same bytes are never dispatched as an offer, because
the TLV's sub-kind is INVENTORY and the offers table never sees them. The format is shared; the
meaning is not. (It was also the only shape available: a builder returns ONE TLV's value, by the
seam's own contract.)

Three things the listing builder deliberately does NOT do, each of them something `advertise()`
does, and together they are the rest of that same distinction:

    no generation bump    the generation counts ORIGINATIONS and has four bits. Sixteen and it
                          wraps onto a value relays still remember, after which the offer is
                          deduped away. Six listings must not spend six of them.
    no restamp            `stated_ms` is when the offer was stated and `advertised_ms` when it last
                          went out. A listing is neither, and touching either would move an expiry
                          a holder is counting on, or silently reset the re-advertise floor.
    no verify, no drop    advertise() checks the bytes still match the description and drops the row
                          if they do not, because it is about to tell somebody to come and fetch
                          them. A listing makes no such promise, and a row whose bytes were replaced
                          under it is a fact worth reporting rather than one to delete mid-answer --
                          the items scope shows the mismatch.

**The expiry a listing reports is what is LEFT**, which is §13's form and the only one true of a
snapshot -- and it reports what THIS node is honouring rather than what the advertiser claimed,
since an arriving indefinite expiry is capped on the way in. 0 there means "expired, and the next
tick will drop it", not the revocation it would mean in an advertisement; the nesting is what makes
that re-use of the field safe, and a reader must not lift an entry out and hand it to an offers
table. **No `local` flag**, because §4 puts the originating station in an id's top twelve bits, so
"yours or heard" is `(id >> 12) == the station that sent the report` -- the same test the offers
table applies to itself, and a field for it would be a second copy of what the id already says.

**And two things had to be built for either scope to be READABLE AT ALL**, both of them holes step 1
walked past:

    the gateway could not render a CONTENT TLV. It is the one system TLV that is not a kvr, and the
    generic renderer walked its packed positional bytes as key/length/value triples and published
    whatever that invented. Nothing had noticed because nothing had ever built a CONTENT report.
    One renderer now serves an advertisement and every nested listing entry, because they are the
    same bytes -- and the CRC-64 goes out as a hex STRING, since a JSON double makes a hash
    approximate and a hash a consumer cannot compare is worse than none.

    the control tool could not ask. `cont` carried ARG_NONE, so the one tool the bench is driven
    from could not request either scope -- including the items scope step 1 had already built. It
    now takes `[items|manifests] [id]`, and the scope byte travels even when it is ZERO if an id
    follows it, because the id's meaning is its POSITION: dropping a leading zero slides the id a
    byte left and the node reads the first third of it as a scope. (`cont manifests` is not
    `content manifests`, which prints to the node's own console and is therefore readable only by
    somebody standing at it. That local-only stand-in was H2's whole complaint.)

**WHAT STEP 3 BUILT, and the one decision in it.** A selection may now name SEVERAL ids:
`[scope][id:u24]*`, repeated with no count and no separator, so the length says how many and the
one arithmetic that could disagree with the payload does not exist. The ids are a set -- the order
somebody typed them in is not information about them, a repeat costs three bytes and changes no
answer, and naming none of them is still the unqualified question.

**THE DECISION IS WHAT THE ANSWER'S HEADER SAYS, because three bytes cannot name two objects.** The
header id has three readings now, and the third is the new one:

    INVENTORY_ALL (0)  everything in this scope
    a content-id       one object, named -- AND A SET OF ONE IS THIS CASE, because three bytes can
                       name it and naming it is strictly better than saying "a set". Nothing on the
                       wire changed for the question step 1 already answered.
    INVENTORY_SET      two or more, as asked for. It names none of them, and does not have to: the
                       entries are the list, and the asker knows what it asked.

**WITHOUT THAT THIRD READING A NARROWED ANSWER WOULD HAVE TO TRAVEL AS `ALL`**, and anything
keeping "this is what that node holds" -- a gateway's last-known table, a relay's view of a peer --
would record a selection as a complete picture, which is the one direction of wrongness that does
not announce itself. So the sentinel is what makes a set answer safe to publish at all, and it is
free: §4 leaves station `0x000` AND station `0xFFF` (which is BROADCAST) unassignable, so
`0xFFFFFF` belongs to no node. It is the TOP end rather than `0x000001` because `0x000xxx` is
already spoken for locally -- that is the scratch namespace an insert stages into.

**AN ID THAT IS NOT HERE IS SIMPLY ABSENT FROM THE ANSWER**, which is the vocabulary the
unqualified question already uses: an object not listed is an object not held. A record saying
"nothing" was the alternative and it cannot be written in the manifests scope at all -- an absent
manifest has no name, no size and no hash to carry -- so the two scopes would have had to answer a
set differently, which is exactly the asymmetry the shared header exists to avoid.

**EVERYTHING ELSE IS THE SAME MACHINERY, which was the point of doing this third.** The gather, the
id order, the cursor, both entry shapes and both packers are untouched: the selection sits ABOVE
the entry shape, so a set needed nothing new in either scope. The one consequence worth naming is
that the page order is the GATHER's and not the asker's -- the cursor is a position in a sorted
gather, which is what lets a set page at all, and every page of a set carries the SET header
because every page answers the same question.

**AND THE SELECTION IS NOW READ IN ONE PLACE.** It used to arrive at the builder as a (scope, one
id) pair, which meant the gateway's node layer and the relay's each picked the id out of the byte
string before calling -- two readers of a grammar, with a third to come. The builder takes the
bytes verbatim now and the library owns the accessors (`_select_scope` / `_count` / `_has` /
`_header`), so the header a page carries and the filter its entries pass through are decided by the
same code and cannot disagree.

**WHAT THE TOOLS TOOK.** `cont [items|manifests] [id ...]` at a console, one word per id; a JSON
array for the request form (`"content":["1a2b3c","4d5e6f"]`), which is the spelling `target`
already has -- one object must not have to be written as a list of one. Naming more than fit is
REFUSED and never truncated, through both media, because a selection cut down to size would be
answered in full and the answer would describe a question nobody asked. The control tool also now
CHECKS the scope word, which no other scope is checked for: everywhere else a word it does not know
is the node's to reject and the cost of being wrong is an error coming back, but here `cont 1a2b3c`
would travel as the scope "1a2b3c" -- read by the node as the default scope with no id -- and a
node's whole inventory would come back as the answer about one object.


**WHAT STEP 4 BUILT, and the shape decision in it.** The 13-byte row per object is gone and STATUS
carries nine SCALARS instead -- objects, complete, manifests, bytes held, chunks held, chunks
wanted, average idle seconds, free space, persistent -- 42 bytes in all, naming no object. Keys
`0x11..0x19`; `0x0D` and `0x0E` are RETIRED and left unassigned, because a node that has not been
reflashed still sends them and a capture must decode as the thing it was.

**ONE KEY PER FACT, not one key carrying a record, and that is the decision.** The old table HAD to
be a record: a row repeats, so one key had to carry all of it. A summary does not repeat, so the
kvr does the job it exists for -- and the job that matters here is that **these numbers will grow**.
The transfer half will want active transfers, retries, failures, bytes moved since boot; as keys,
each is an addition an old reader skips, where a packed record is a layout two builds can disagree
about. A record would also have put nine facts behind one key, against this header's own rule that
a key names a field.

**CONTENT IS NOW A STATUS GROUP, LIKE THE MESH'S, AND IT IS IN THE DEFAULT SET.** That is what the
table could never have been: a fixed handful of numbers is affordable on a cadence, and the
aggregated progress pair is only an instrument if it arrives WITHOUT being asked for -- which is
the whole of what step 4 had to preserve. `SCOPE_CONTENT` keeps its bit and keeps its meaning as a
selector, so `stat content` is still "just those numbers", and a node with no content module omits
the group entirely and pays nothing, exactly as a node in no mesh omits that one.

**TWO UNITS, DELIBERATELY.** Volume is BYTES, because "is the disk filling up" is a question about
bytes and §15's own record exists to stop a chunk count standing in for a size. Progress is CHUNKS,
because it is read by WATCHING IT CLIMB rather than by arithmetic, and a chunk is what a transfer
moves -- "16 of 30" is already in the unit RANGES and CHUNKS will speak. What is NOT there is a
second spelling of anything: INCOMPLETE is objects minus complete, and the nominal total size is
chunks-wanted in the transfer's own unit.

**AND IT IS THE SUM OF THE ITEMS SCOPE, OBJECT FOR OBJECT.** The summary walks the same gather and
calls the same `_inventory_of()` the listing does, so the aggregate a manager watches and the detail
an operator asks for are the same numbers added up differently. The suite asserts it directly --
parse every item out of an `items` answer, add them up, compare. The row this replaces was a SECOND
OPINION and did differ: its total came strictly from the OFFER, so a file put here by cable reported
a size of nothing, and `chunks_wanted` for a console insert in flight read as "0 of 0" -- which in
aggregate would have hidden exactly the transfer somebody was watching.

**THE MEAN IS THE RIGHT REDUCTION FOR IDLE**, because the question it answers is "has this store
gone quiet": one object moving among twenty settled ones is not a busy store, and twenty stalled
ones are not excused by one that is fresh. And `space_free_bytes` is the one field that is OMITTED
rather than zeroed when a backend cannot answer, since "cannot say" and "nothing left" would
otherwise read the same.

**TWO THINGS CAME OUT WITH IT.** The lifecycle suite's mid-transfer observability moved over rather
than being deleted -- it now watches `held` climb BOTH per object (the items scope) and in aggregate
(the volume), which is the one property the move had to not break. And the platform runtime's own
CONTENT builder, a stub since step 1, is wired: it had to be, because that layer's STATUS now
reports the volume of what a node holds, and leaving the stub would have had one subject describing
content that the subject whose job it is denied having. **So the SENSOR class answers `cont` now
too** -- the app template drops the table seam entirely (content was the only table it ever had
rows for) and installs the inventory and the summary instead.

**ONE THING FOUND ON THE WAY.** `iotdata_node_status_scope_name()` truncates silently, and a
16-byte buffer was enough right up until the default set gained a third word, at which point it
began answering `node,mesh,conte`. The bound is now declared
(`IOTDATA_NODE_STATUS_SCOPE_NAME_MAX`, the longest rendering, which is what `all` comes out as) and
asserted against the formatter, so the next word added cannot do it again.

**NOTED, NOT BUILT: a MANIFEST THAT IS NOT AN OFFER.** A sensor producing files may want to say
they exist without OFFERING them -- "here is what I have made", not "come and get it". That is a
manifest whose descriptive half is wanted and whose availability half is not, and it probably has
**no expiry** at all, because an expiry is what an offer needs in order to lapse. It touches the
offers table's meaning (`_is_ours`, re-origination, the advertise cadence) and §3's claim that a
manifest IS an advertisement, so it is recorded here and deliberately left alone. The scopes above
now exist to carry it -- which was the stated precondition -- so what is left is the offers table's
own question, not a missing place to put the answer.

---

## 16. What the TRANSFER step owes two mechanisms that now exist

Two things landed around the edges of content on 2026-11-25 and are deliberately inert. Both are
things a transfer must consult, so they are written down here rather than left as comments in the
headers that hold them -- and both exist to stop a sleepy node paying for content it was never
going to take.

### 16.1 A RECEIVE window states what it is FOR, and nothing screens by it yet

`IOTDATA_NODE_RECEIVE_KINDS` is a u16 bitmask over `IOTDATA_CONTENT_KIND_*` -- FIRMWARE, COREDUMP,
SNAPSHOT, THUMBNAIL, four bits so sixteen kinds fit a u16 exactly -- carried in a node's own
advertisement and stored per station in `iotdata_node_down_t`. A node states it from its RECEIVE
rule's `specific`, so narrowing a window is a SETTINGS write over the air rather than a firmware
change, and it is PER RULE: "firmware on the six-hourly window, thumbnails on every window" is two
rules with two periods and two masks, which is the system-management lever the mask exists for.

**It is an ADVISORY that saves airtime, not a barrier.** The receiving application decides what it
does with what arrives, as it always did. What the mask buys is that a sender need not spend a
window -- and the node's wake, and its battery -- offering something that was going to be refused.
A holder that ignores it is wasteful, not wrong.

Three things are needed to act on it, and none is built:

1. **MANIFEST must state an object's KIND.** It cannot today: `encoding` is
   `content-type:4 | compression:4` and says what the bytes are WRAPPED in -- binary, bsdiff,
   tarball -- not what they are FOR. Without a kind on the offer there is nothing to match a mask
   against, so this is the first thing the transfer step owes. Whether it is a new MANIFEST field or
   a second nibble somewhere is open; a new field at the END of the value is free (§3's positional
   tail), and that is the obvious shape.
2. **THE SENDER WITHHOLDS.** Before a gateway or relay puts a MANIFEST or a CONTENT frame into a
   station's window, it asks `iotdata_node_down_station_accepts_kind()` and keeps the frame for a
   window that wants it. That accessor exists and has no caller.
3. **THE RECEIVER SCREENS.** A node drops content outside its own mask on arrival. Belt and braces
   to (2), because the mask is advisory and a sender may be older than the rule.

### 16.2 An offer is advertised to a sleepy node for ever, and it should not be

**Observed on the bench, 2026-11-25:** a duty-cycled sensor gets the same MANIFEST in every window
it opens, for hours and then days. Every one of those is a wake, a decode, an offers-table apply
that changes nothing, and a battery paying for it. The offer is not wrong and the cadence is not
wrong -- §3's re-advertise floor is about how often an offer may be RE-STATED, which is a rule
about the advertiser's own airtime, and it has nothing to say about how many times one particular
node has already been told.

**WHY IT REPEATS, which is not what it looks like.** The down table already refuses to hand the
same broadcast frame to the same station twice inside `repeat_ms` (five days). What defeats that is
that every re-advertisement is a NEW FRAME: the cadence re-originates, the generation bumps, the
bytes differ, the hash differs, and the suppression has nothing to match. So the repeats are not a
delivery fault -- they are the 12-hourly cadence doing exactly what it was told, for ever.

**BUILT 2026-11-25: THE FLEET-WIDE HALF, at ORIGINATION.** `IOTDATA_NODE_CONTENT_READVERTISE_MAX`
(default 8, 0 = for ever) caps how many times the cadence will state one offer. The count is a byte
on the offers row -- `told` -- and `due()` skips a row that has reached it, so the node simply stops
volunteering that offer. Three properties make it safe:

- **GOING QUIET IS NOT A REVOCATION.** The row stands, the offer is still served to anybody who
  asks, it still expires on its own clock, and nothing went on the air. No holder can tell, which is
  why the cap needed no wire change, no flag and no new state anywhere else.
- **AN OPERATOR ASKING IS THE RESET.** `content-advertise` calls
  `iotdata_node_content_manifest_retell()` before it originates, so the run starts again and that
  origination is the first of it. Re-DESCRIBING it resets too, without going through retell: a new
  description is a new statement of a new thing.
- **IT IS VOLATILE.** `told` is not in the sidecar -- which is a MANIFEST value and has nowhere to
  put it -- so a restart says everything once more. That is the right default: the fleet may have
  changed while the node was down, and a node that came back silent about everything it holds would
  be worse than one that repeats itself once.

`stat_toldEnough` counts the crossings, once each, so a fleet that has gone quiet is readable off a
node rather than inferred from silence -- **except that nothing renders it yet.** None of the offers
table's counters (`stat_tooSoon`, `stat_crowded`, `stat_stale`, `stat_foreign`, and now this one) is
published anywhere: they are read by this suite and by nothing else. The manifests scope reports the
ROWS, so an operator can see an offer still stands but not that this node has stopped volunteering
it. That is the one observability gap the cap adds, and the natural home for it is the volume
summary (§15 step 4) or the manifests scope's entry, whichever earns it first.

**BUILT 2026-11-25: THE PER-STATION HALF, at DELIVERY.** A cap at origination is fleet-wide by
construction, because an advertisement IS a broadcast (§3) -- that is how a node nobody knew was
there hears one. The per-station dimension exists at DELIVERY, where one held frame is handed into
each station's window separately, so that is where a per-station count belongs. Four parts:

1. **A TOPIC ON THE FRAME.** The down table knows frames and hashes, not offers, and a hash changes
   on every re-statement -- the very thing being counted. So an originator tags a frame with a
   stable identity (`iotdata_node_down_offer_topic()`; for CONTENT the content id, derived by
   `iotdata_node_down_topic_of()` from the TLV type and value, so no caller can forget).
   **A REVOCATION CARRIES NO TOPIC**, deliberately: `EXPIRY_REVOKED` is "drop this, everybody" and
   is the one message a cap must never swallow.
2. **ONE RECORD, TWO LOOKUPS, and this is the part that bit.** "Have I given this station this
   FRAME" is keyed by HASH and is about time; "how often have I told it about this THING" is keyed
   by TOPIC and is about count. Keying both on the topic was the first shape and the suite caught it
   immediately: one statement went out and the next four were refused as repeats, because the
   record's DATE was recent even though its frame was gone. A frame is suppressed by its own hash or
   by nothing.
3. **SIXTEEN SENT SLOTS, up from four**, because a count must survive a campaign:
   `READVERTISE_MAX x READVERTISE_S` is about four days, and in four days a station can be told
   about every row in the offers table (eight) plus whatever else broadcasts. Eight slots would be
   the offers table with no headroom; thirty-two buys headroom nothing uses, at 12 KB more on a
   relay. **And the eviction rule matters more than the count** -- oldest-first alone would let a
   fresh uncounted frame throw away a count still bounding a campaign, so the order of preference is
   now: this topic's own record, an empty slot, a record past `repeat_ms`, a record with no count,
   and only then the oldest.
4. **A DEFAULT AND AN OVERRIDE**, as asked: `iotdata_node_down_set_told_max()` for the table (8 by
   default) and `iotdata_node_down_set_station_told_max()` for one station, 0 meaning "use the
   table's". The override is on the STATION row, not in `sent[]`, because a station row is evicted
   only when the table runs out of stations where a sent record is evicted whenever sixteen topics
   compete -- and policy does not belong in the shorter-lived of the two.

**THE RESET IS THE SAME EVENT AS THE FLEET-WIDE ONE**, and it needs no new seam: the gateway's
originate path reads `told <= 1` off the offers row -- advertise() has just counted this origination,
so a 1 means the first of a run -- and calls `iotdata_node_down_topic_forget()`. That covers all
three fresh starts: an operator asked (retell), the offer was described again (author), or it has
never been stated.

**AND ORIGINATION IS NOT WHAT REACHES A SLEEPY NODE, which is worth stating because getting it
backwards makes the origination cap look far more dangerous than it is.** A duty-cycled node is not
served by a fresh advertisement timed to its waking: it publishes a RECEIVE when it wakes, and the
holder hands it a frame it has been HOLDING -- the window drives the delivery, not the cadence. A
broadcast is kept for `TTL_BCAST` (a week by default), and the 12-hour re-advertise cadence exists
precisely to keep a fresh one in that table, which is the constraint already written beside
`READVERTISE_S`: it has to be well shorter than the slot expiry "or a late joiner never hears it".

So the discoverability horizon is **the last origination plus a week**, not the campaign: with
`READVERTISE_MAX` 8 at twelve hours the originations span four days and the last frame stays
deliverable for seven more, so a node waking any time in roughly the first eleven days is served.
Only past that is there nothing held to hand over, and then a retrigger is the way back -- which is
the designed behaviour rather than a gap.

**WHICH CHANGES WHAT `READVERTISE_MAX` IS TRADING.** It is not trading a sleepy node's battery: the
per-station cap does that now, properly, and a late joiner gets its own full allowance whenever it
turns up. What the origination cap trades is AIRTIME against the length of that horizon -- one
broadcast frame per offer per twelve hours, against how long the offer stays discoverable to a node
nobody has heard from. Leaving the cadence running for ever (`0`) is now a defensible setting in a
way it was not before the per-station half existed.

**STILL OPEN: A FORWARDER CANNOT COUNT.** Only the ORIGINATOR tags topics today. A relay holding
somebody else's advertisement could tag one just as easily -- it has the decoded frame in hand --
but it has no way to know a campaign restarted: an operator retrigger and a cadence re-statement
look identical on the air, both being a manifest with a bumped generation. A relay that counted
would therefore eventually silence an offer for a node FOR EVER, with no way back. Fixing it means
the wire saying "this is a fresh statement, forget what you were told" -- which is a protocol
addition and wants deciding, not guessing. Until then a relay keeps its existing repeat suppression
and nothing else, which is exactly what it did before.
