# NOTES — The CONTROL channel: subjects, actions and the argument grammar

> Working note, 2026-11-25; **updated 2026-11-27 for the REQUEST split, and again the same day for
> subject-as-key**. Specifies what travels inside a REQUEST or a CONTROL TLV: the subject keying,
> the number spaces it addresses, and **the argument bytes of every command**. Sits alongside [NOTES_NODE](NOTES_NODE.md) §3.4, which says
> what the two are FOR and sketches the command set, §2b1, which says why they are two types, and
> [NOTES_CONTENT](NOTES_CONTENT.md), which specifies CONTENT's own commands in full.
>
> **Why this file exists.** The audit finding (S4, `iotdata-testing/doc/node-tlvs.md`) was that the
> protocol defines subjects and actions while the ARGUMENT GRAMMAR lived only in
> `iotdata-platform/include/iotdata_node_control.h` -- so a second implementation could not parse a
> command without copying a C table, which makes it protocol in everything but location. This is
> that table, written down as protocol. It is **normative**: where this file and an implementation
> disagree, the implementation is wrong.
>
> **It is an interim home.** The planned work -- after the system-test pass -- is an independent
> node protocol/platform specification covering this part of the technology on its own. This file is
> written to be folded into it, which is why it states rules rather than describing code.

---

## 1. The subject is the key, and that is the whole of what they share

A REQUEST TLV and a CONTROL TLV are each a kvr, and **neither defines any keys of its own**: the key
of an entry is the **subject**.

| TLV            | key           | value                | direction      |
|----------------|---------------|----------------------|----------------|
| `REQUEST` 0x0A | the subject   | `[selection...]`     | "send me this" |
| `CONTROL` 0x03 | the subject   | `[action][args...]`  | "do this"      |

An **empty** REQUEST value is the unqualified ask. A CONTROL value is never empty: the action is the
one byte a command cannot do without.

**This arrived in three steps, all within two days, and a decoder needs only the last.** Two keys of
one CONTROL type until 2026-11-27 (`REQUEST` 0x00 and `CONTROL` 0x01, each value leading with the
subject); then one fixed key each of two types; then no key at all, because a fixed key per type is
a constant and says nothing the TLV type has not already said. NOTES_NODE §2b1 has the pairing
reason: REQUEST goes with SETTINGS as the platform's fixed pair, CONTROL with CONFIG as the
application's.

**The two spaces fit exactly, and that is why this works.** A kvr key is a full byte halving
system/proprietary at 0x80; so does the subject space. A vendor subject at 0x90 is a *proprietary
key*, which an unknowing reader skips for the right reason.

**ONE KEY SPACE FOR BOTH TYPES IS THE COST.** The TLV type is the only thing that distinguishes a
question from a command: `[STATUS][1][0x01]` is "the node group" in a REQUEST and "dump your
filters" in a CONTROL, the same three bytes either way. Implementations must not look for a
discriminator inside the entry; there is none. Before reading a CONTROL value's first byte as a
verb, a reader SHOULD check the subject bears verbs at all -- NODE, MESH, STATUS, DIAGNOSTICS,
CONTENT, and the whole proprietary half -- which refuses a misrouted question whose subject takes no
verbs, and cannot catch one whose subject takes both.

**A selection is a list of SUBJECTS when the subject is an inventory.** `requ version status` asks
which of two subjects are askable; `ctrl mesh` asks what the mesh can be told. A subject the report
has nothing for answers EMPTY -- not refused, because the question was understood.

**Positional, packed, big-endian, no padding.** There is no length field inside either value and no
alignment: the kvr's own length bounds the value, and a field's width is declared here. A reader
that knows the action knows the widths; one that does not must not guess.

**A value may be SHORTER than the grammar below allows** where a field is marked optional, and the
omission always means something stated. It must never be shorter than the mandatory part.

---

## 2. The number spaces, and the ownership rule

```
SUBJECT   0x00..0x3F   the TLV types, verbatim (keeping their own system/proprietary split)
          0x40..0x7F   system subjects that are NOT types   -- NODE 0x40, MESH 0x41
          0x80..0xFF   PROPRIETARY: the implementer's

ACTION    0x00..0x7F   the subject's own
          0x80..0xFF   PROPRIETARY: the implementer's
```

An action is scoped by its subject, so `DIAGNOSTICS/0x00` and `MESH/0x00` are different verbs and
cannot collide.

**THE OWNERSHIP RULE, which is what makes this channel symmetric with SETTINGS and CONFIG.** The
protocol/application line is drawn in the NUMBER SPACE, not in a second TLV type:

| | protocol's own | the application's |
|---|---|---|
| values that are SET | `SETTINGS` (type 0x09) | `CONFIG` (type 0x05) |
| verbs | a system subject, or a system action under one | a **proprietary** subject (0x80+), or a **proprietary** action (0x80+) under a system subject |

So "CONTROL carries both the protocol's commands and the application's" is true of the TYPE and
must not be true of the NUMBERS: an application verb belongs at 0x80 and up, where no future
protocol action can land on it and no protocol reader has to know it exists.

**Nothing in this protocol derives one number from another.** A subject is not "the key minus one";
an action's meaning is not implied by its number. Both are allocated, and this file is the list.

---

## 3. REQUEST: key = subject, value = `[selection...]`

The selection is **the subject's own vocabulary**, carried verbatim and never interpreted by the
layer that routes it. An EMPTY VALUE is always legal and always means "everything", which is what
every unqualified request sends -- so an unqualified request is **two bytes**: the subject and a
zero length.

| subject | selection | meaning |
|---|---|---|
| `RECEIVE` 0x00 | -- | (no builder yet; see NOTES_NODE §3.1) |
| `VERSION` 0x01 | -- | ignored |
| `VARIANT` 0x02 | `u8` | `VARIANT_WANT_*` bitmask |
| `CONTROL` 0x03 | `u8 * N` | a LIST of SUBJECTS: which of this node's verb-bearing subjects to list. `ctrl mesh` is the mesh's verbs alone |
| `STATUS` 0x04 | `u8` | `STATUS_SCOPE_*` bitmask; absent or 0 = the default groups |
| `CONFIG` 0x05 | `u8` | `CONFIG_SCOPE_ALL` (0) or `_WRITTEN` (1) |
| `DIAGNOSTICS` 0x06 | -- | ignored |
| `CONTENT` 0x07 | `u8 scope` then `u24 id * N` | scope: `ITEMS` (0) or `MANIFESTS` (1); the ids are a SET, and naming none asks for all (NOTES_CONTENT §15) |
| `SETTINGS` 0x09 | `u8 * N` | a LIST of SETTINGS keys |
| `REQUEST` 0x0A | `u8 * N` | a LIST of SUBJECTS: which of this node's askable subjects to list. `requ version status` is two of them |
| proprietary 0x80+ | the implementer's | |

**AN INVENTORY'S SELECTION IS A SUBJECT LIST**, which is what the subject-as-key form gave it. While
each inventory had one fixed key its selection had that key to narrow and nothing else -- the same
answer said twice -- so it could only be asked wholesale, and "what verbs do you have for the mesh?"
was unsayable. A subject the report has nothing for answers **EMPTY** rather than whole: `ctrl
version` is empty because VERSION bears no verbs, and `requ node` is empty because NODE reports
nothing. An answer wider than the question is the one failure this rule exists to prevent.

**`ctrl request` has reversed twice and now parses.** It was the half-picking question until the
split, then refused by name (`request` being REQUEST's key, not CONTROL's), and now parses again as
a subject narrowing -- "what verbs for the REQUEST subject" -- answered empty. The question an
operator wants is `requ`.

**A ZERO FIRST BYTE IS NOT THE SAME AS AN ABSENT ONE when anything follows it.** `CONTENT`'s
selection is the case: `[scope][id]` puts the id at a fixed offset, so a sender that drops a zero
scope slides every id one byte left and the receiver reads the first third of the first id as a
scope. Where nothing follows the byte, absent and zero mean the same thing and either is legal.

**A node MUST answer a REQUEST for every subject it emits**, and an empty answer is an answer: a
node that holds nothing says so, which a manager cannot otherwise tell from a node that is gone. A
request for a subject the node does not know is UNKNOWN (§6), not an empty report.

**The names a console and a manager use for these**, one per subject, are `recv`, `vers`, `vari`,
`ctrl`, `stat`, `conf`, `diag`, `cont`, `sett` and `requ`, plus `reports` (§4.1). They are the
REQUEST half of the same vocabulary §4.2 lists the verb half of; `requ` is the newest and asks for
this very table -- what this node will answer for.

---

## 4. CONTROL: key = subject, value = `[action][args...]`

### 4.1 The argument shapes

Eleven shapes cover the whole command set. Each row is the bytes AFTER the `[action]` -- the subject
being the kvr key and no longer part of the value, so every shape here is one byte nearer the front
than it was before 2026-11-27.

| shape | bytes | rule |
|---|---|---|
| **none** | -- | the command is the whole instruction |
| **fixed** | `u8` | a value the COMMAND fixes, not the sender: `enable` sends 1 and `disable` sends 0, which are one action with two spellings |
| **scope-status** | `[u8 scope]` | optional; **omitted when 0**, because an absent STATUS scope already means "the default groups" and sending zero would say it twice |
| **scope-filter** | `u8 scope` | **always sent, zero included**, because `FILTERS_SCOPE_ALL` is 0x00 and is a real instruction -- dropping it would turn "clear everything" into a silence |
| **scope-content** | `[u8 scope][u24 id]*` | the scope byte travels whenever any id follows it, zero included (§3). With no ids and scope 0, nothing is sent at all |
| **station** | `u16 station`, `u8 action` | the action is fixed by the command. **No command uses this shape today**; it is here because the shape is allocated and a reader meeting one must know its layout |
| **station-action** | `u16 station`, `u8 action` | the action is named by the sender: `FILTERS_NONE`/`_BLOCK`/`_ALLOW`, `PEER_*` |
| **content** | `u24 id` | sent even when zero: a content command with no id is not one with a default, it is one that will be REFUSED, and refusing it at the node keeps that decision in one place |
| **content-audience** | `u24 id`, `u16 station` | the audience is who the OFFER is for, which is not who the COMMAND is for; station 0 is not a station, so an unsaid audience means BROADCAST and the substitution is made by the sender so that two media cannot disagree about what saying nothing means |
| **manifest** | `u24 id`, `u8 encoding`, `u16 expiry_m`, `u24 sig_id`, `name` NUL-terminated | the name is NUL-terminated and not length-prefixed, as it is in the MANIFEST TLV itself: there is then no length field to disagree with the value's own, and a lone NUL is no name. An omitted expiry MUST be `EXPIRY_INDEFINITE` (0xFFFF) and never 0, which is the revocation sentinel |
| **reports** | n/a | not a command at all: a convenience that expands to one REQUEST per reportable subject, in type order, travelling as a REQUEST TLV. It exists in a tool's vocabulary, never on the wire |

### 4.2 The commands

Subject and action are the wire; the name is what a console and a manager call it.

| name | subject | action | arguments |
|---|---|---|---|
| `boot` | `NODE` 0x40 | 0x00 `REBOOT` | none sent; the protocol allows an optional `u16` delay seconds and no sender states one yet |
| `node-rollback` | `NODE` 0x40 | 0x02 `ROLLBACK` | none |
| (`NODE` reset) | `NODE` 0x40 | 0x01 `RESET` | identity token, then `RESET_*`; **no sender implements it** |
| `diag-bbox-enable` / `-disable` | `DIAGNOSTICS` 0x06 | 0x00 `BBOX_ENABLE` | fixed 1 / fixed 0 |
| `diag-bbox-clear` | `DIAGNOSTICS` 0x06 | 0x01 `BBOX_CLEAR` | none (the protocol allows an optional `u32` stamp, for idempotence) |
| `diag-bbox-dump` | `DIAGNOSTICS` 0x06 | 0x02 `BBOX_DUMP` | none -- to the node's OWN console |
| `diag-cart-enable` / `-disable` | `DIAGNOSTICS` 0x06 | 0x03 `CART_ENABLE` | fixed 1 / fixed 0 -- **see §7: this is an application verb on a system action number** |
| `node-stations-dump` | `STATUS` 0x04 | 0x00 `STATIONS_DUMP` | none |
| `node-filters-dump` | `STATUS` 0x04 | 0x01 `FILTERS_DUMP` | none |
| `node-filters-update` | `STATUS` 0x04 | 0x02 `FILTERS_UPDATE` | station-action |
| `node-filters-clear` | `STATUS` 0x04 | 0x03 `FILTERS_CLEAR` | scope-filter |
| `mesh-peers-update` | `MESH` 0x41 | 0x00 `PEERS_UPDATE` | station-action |
| `mesh-peers-clear` | `MESH` 0x41 | 0x01 `PEERS_CLEAR` | none |
| `mesh-peers-dump` | `MESH` 0x41 | 0x02 `PEERS_DUMP` | none |
| `content-list` | `CONTENT` 0x07 | 0x00 `LIST` | none -- to the node's own console |
| `content-delete` | `CONTENT` 0x07 | 0x01 `DELETE` | content |
| `content-inspect` | `CONTENT` 0x07 | 0x02 `INSPECT` | content |
| `content-validate` | `CONTENT` 0x07 | 0x03 `VALIDATE` | content |
| `content-ota` | `CONTENT` 0x07 | 0x04 `OTA_STATUS` | none |
| `content-ota-apply` | `CONTENT` 0x07 | 0x05 `OTA_APPLY` | content |
| `content-manifest` | `CONTENT` 0x07 | 0x06 `MANIFEST_SET` | manifest |
| `content-manifests` | `CONTENT` 0x07 | 0x07 `MANIFEST_LIST` | none -- to the node's own console |
| `content-advertise` | `CONTENT` 0x07 | 0x08 `ADVERTISE` | content-audience |
| `content-revoke` | `CONTENT` 0x07 | 0x09 `REVOKE` | content |
| `content-forget` | `CONTENT` 0x07 | 0x0A `FORGET` | content |

**The STATUS subject carries the stations and filters verbs**, which looks odd beside `NODE` and is
right: those tables are REPORTED inside STATUS, so mutating them is a verb about that subject. A
subject is a superset of a type, not a department.

**FOUR OF THESE PRINT TO THE NODE'S OWN CONSOLE** -- `diag-bbox-dump`, `content-list`,
`content-inspect`, `content-manifests` -- and are therefore readable only by somebody standing at
the node. They are genuine commands and not reports, and where the same question has an over-the-
air answer it is a REQUEST for a subject instead: `cont` (CONTENT's inventory) is the air-side
answer to `content-list` and `content-manifests`.

---

## 5. What is NOT in this channel, and why

**WRITES ARE NOT VERBS.** Setting a value is a write and a write belongs to a mutable TYPE:
`SETTINGS` for the protocol's own values, `CONFIG` for the device's. This range once had a band at
0x00..0x0F for `set-trigger`/`get-trigger`, which were writes wearing a command's clothes; they are
SETTINGS keys now and the band went with them. **A conformant implementation MUST NOT add an action
that assigns a value.**

**BYTE STREAMS ARE NOT ARGUMENTS.** `insert` and `download` are store words with no wire command,
and never will have one in this shape: both are a byte stream, and the protocol's answer to that is
the CONTENT TLVs (MANIFEST, RANGES, CHUNKS), not a command with a very large argument.

**A SELECTION IS NOT AN ARGUMENT.** `REQUEST` narrows what comes back; `CONTROL` changes something.
When a question and a command look alike -- "list your content" -- the question is the REQUEST.
Since 2026-11-27 that distinction is also the TLV, so a medium does not choose it: it asks the
vocabulary (`iotdata_node_control_tlv()`), and a word's key, its type and the frame it is staged in
cannot disagree.

---

## 6. What a node does with one: three answers, not two

| outcome | meaning | counted as |
|---|---|---|
| **serviced** | understood and done | serviced |
| **refused** | understood, declined on a condition it can NAME (no fallback slot, feature configured off, store not mounted) | refused |
| **unknown** | never heard of this subject or action | unknown |

**REFUSED IS A SUCCESSFUL DELIVERY.** A handler that returns "no" has the verb, understood the
request and declined; a handler that has never heard of the verb has not. Collapsing the two into
one boolean -- which this implementation did until 2026 -- made `node rollback` on a node with no
fallback image read as though the firmware had been built without the feature, and made a refused
cart command read as "ok". So: a run of refusals is a node that needs its configuration looked at, a
run of unknowns is a manager talking to the wrong kind of node, and the two want different fixing.

**A refusal MAY name its reason** and the reason is LOCAL -- it reaches the console and the
requester's response channel, not the wire. There is no refusal-reason field in a TLV, and adding
one would be a protocol change rather than a logging change.

**An unknown subject or action MUST NOT be serviced as something else.** No nearest match, no
default action, no treating a bad argument as an absent one.

---

## 7. Open: the ownership discipline

**`diag-cart-enable` is an application verb at a system action number.** `DIAGNOSTICS/0x03` is
defined in the protocol header for a feature one application has (a relay's cart window), where
§2's rule puts an application's verbs at 0x80 and up. Nothing is broken today -- there is one
implementation and the number is spoken for -- but it is the protocol knowing about a cart, which is
exactly what the proprietary range exists to prevent, and it is the concrete instance of the
"CONTROL does both" observation recorded against S2 in `node-tlvs.md`.

The fix is a renumbering and no wire mechanism: an application verb moves to a proprietary action
(or a proprietary subject), the protocol header stops declaring it, and the application's own header
declares it instead. Open, deliberately, because it is a decision about where the line is drawn and
not a repair.

**AND S4's PATTERN HAS A SECOND INSTANCE, found while writing this file.** `VARIANT`'s selection is
a `WANT` bitmask whose bits are defined in `iotdata-platform/include/iotdata_node_variant.h`, not in
the protocol header -- so a second implementation reading §3's table above has to be told the two bit
values by this file rather than by the protocol. Same finding as S4, one subject over: a wire
vocabulary living in the implementation that happens to use it. The bits are
`WANT_ENTRY = 1 << ENTRY` and `WANT_NAMES = 1 << NAMES`, derived from the VARIANT key numbers, and
the default is `ENTRY` alone.

**What the specification work should fold in**, beyond this file: the REQUEST selection
vocabularies (§3) belong beside each subject's own specification rather than in one table here; and
the CONTROL report -- `request(CONTROL)`, which answers "what can I be told" with the `(subject,
action)` pairs a node implements -- should state whether it also answers "what can I be ASKED",
which it does not today.
