# NOTES - OPEN ISSUES

> System and protocol issues that need a DECISION, not a patch. Each one is something the code
> cannot catch for itself: a coupling that crosses a node boundary, an assumption held in two
> places that nothing reconciles, or a behaviour that is correct in isolation and wrong in a fleet.
>
> An entry says what the problem is, what the evidence for it is, why nothing catches it today, and
> what the options look like. It does not say what to do -- that is the decision, and it is open.
>
> Resolved entries move out: into the specification if the answer is a rule, into the code if the
> answer is a guard. An entry that has been here a long time is a question nobody has needed to
> answer yet, which is information too.
>
> **A RESOLVED ENTRY LEAVES A TOMBSTONE, NOT A HOLE** (convention set 2026-12-07, when six of them
> were pruned and the doc lost a sixth of its length). Numbers here are cited from code comments --
> `I.19` alone is named at fourteen sites -- so deleting an entry outright turns every one of those
> into a pointer at nothing. A tombstone keeps the heading, the DECISION, and where the full
> reasoning now lives; the argument that produced it goes to the code, which is where somebody about
> to change it back will be standing.
>
> **THIS DOC IS FOR THE SYSTEM, NOT FOR THE LOOP WE WORK IN.** Things that cost time rather than
> correctness -- a gate you have to assemble from memory, a staleness check that restages the whole
> bench over a comment, a flash that cannot be distinguished from one that did not finish -- live in
> `iotdata-testing/doc/friction.md` as `P.n`, with what each one actually cost on the day it cost
> it. Keep them out of here: an entry whose answer is "write a Makefile target" is not a decision.
>
> **THE 2026-12-07 AGREED ORDER IS COMPLETE** (I.26 + I.28, then I.16, then I.12; I.29 and I.18
> landed with their decisions). What is open as at **2026-12-13**, grouped by what it is waiting for
> rather than by number -- the index below carries the detail:
>
> - **Answered 2026-12-13 and recorded in place:** I.60 (do NOT add `id_is_valid` at the delete door
>   -- it would break orphan-scratch cleanup, and the entry says so where somebody would try it) and
>   I.25 (the `written` word STAYS -- it is the only surface the 2026-12-07 fix is observable
>   through). I.25's chosen-flag still rides the SETTINGS lift.
> - **Waiting on a measurement:** I.58's own experiment (three answers aired, nothing received),
>   I.61 (the transfer's throughput ceiling).
> - **One question asked at two layers, and Matt is thinking about the pair:** whether a repeat is
>   distinct by default -- I.33's remnant (the harness) and I.58 (the holder's answer). Automatic
>   discrimination is REFUSED; the direction chosen for content is **the ask opens the gate at the
>   relay**, which belongs to the relay-cache exercise. Both entries carry the reasoning.
> - **DECIDED AND BUILT 2026-12-13, host-proved, NOT YET DEPLOYED:** **I.7 option 3** (only an
>   ADVERT may suppress a held copy); **I.56** (an unanswerable ask is answered with an empty CHUNKS
>   value -- a NAK that ends the wait, with a three-strike budget at the requester); **I.54(b)
>   option B** (a transfer survives a deep sleep: a resumable insert that RE-SUMS rather than trust
>   a retained crc, and the sleep inhibitor retired); **I.7 option 4** (the cadence as a persisted
>   DURATION, for the six-hour unreachable cold boot). Two corrections fell out of building them:
>   I.54(b) is **not** the same work as I.7 option 1, and option 4 needed neither a clock nor extra
>   flash writes. One real defect fell out too: the startup sweep would have reaped the live scratch
>   on every wake. I.47 needs no work: **closed, leave it.**
> - **NEXT, and the gate on believing any of the above:** a deploy and a system run. The app-side
>   half of I.54(b) -- the retention, the warm-boot resume, the retired inhibitor -- cannot be
>   exercised on this bench at all, because it builds `NO_SLEEP_DEEP=1`. That is now the largest
>   unproven surface in the subsystem.
> - **STILL OPEN from the queue: I.7 option 1** (`sleep_ms = min(transmit due, window due)`), left
>   last deliberately: it is a main-loop restructure on battery nodes, it carries the only clock
>   requirement remaining, and nothing here can test it.
> - **Specified and unbuilt, no decision owed:** I.36 (a UART that overflows says nothing) -- the
>   entry says what it needs.
> - **Sequenced behind something else:** I.17 then I.24; I.22 (PARTIAL); I.2 (frozen until after
>   Sweden, it moves a wire format).
> - **Read before building the relay cache:** I.43's "never at a relay" premise, I.58's gate, I.56's
>   two open sub-questions, and I.10's duty declaration for a second serve path. **I.47 is NOT on
>   this list** -- its premise is enforced in two places (`m->local` and I.41), so a caching relay
>   serves but cannot describe.
> - **Nothing to do until it recurs:** I.59's mechanism -- it will announce itself now.

---

## Index

| | | |
|---|---|---|
| I.1 | mesh beacon interval is a fleet-wide constant | **resolved** 2026-09-28 |
| I.2 | DIAG is cargo inside FORWARD | open |
| I.3 | a command over the air is never acknowledged | **DECIDED 2026-12-08: the STATUS counter triple (already built) is the answer for now.** The ACK TLV is deliberately not opened before deployment: a new reply direction needs a loss story, and an identical retry is a DUP for a day (I.8) |
| I.4 | a node disowns its own broadcast, a relay hands it back | parked |
| I.5 | a TLV's admissible length vs what a packet can carry | answered; **the error WORDING is fixed too, 2026-12-08** -- one code, two shortfalls, now worded for both |
| I.6 | the protocol/application line in CONTROL's number space | **RESOLVED 2026-12-08**: CONTROL's key space has TWO OWNERS (the platform below 0x80, the application at 0x80 and up), and the test for a verb is whose FEATURE it is. The check this row used to call unbuilt IS built -- `iotdata_node_control_init()` plus registry asserts, with `test_key_ownership` over them. The sub-question dissolved at its premise (I.18). Pruned to a tombstone 2026-12-13 |
| I.7 | a node states a receive window it does not keep | **(d) FIXED 2026-12-08** with I.10's duty table. **(a) (b) FIXED 2026-12-13** by option 3 (only an ADVERT may suppress the held copy -- a computed belief is not evidence). **(c) FIXED 2026-12-13** by option 4 ("WIN1" state block: the cadence is a DURATION, so it survives a cold boot with no clock and no extra flash writes -- a power-cycled sensor is no longer unreachable for six hours looking healthy). **OPEN: option 1** -- `sleep_ms = min(transmit due, window due)`, the only part left, and NOT the same work as I.54(B) as this entry first claimed. Option 2 skipped |
| I.8 | a retry needed a DISCRIMINATOR | **FULLY CLOSED 2026-12-08.** First half resolved 2026-12-07 (`--again` mints one). The second half was a MIS-READING: the gateway has nothing to dedup downward because MQTT input is unique by construction, and the relay honours the verdict because it is a flooding mesh node. A role difference, not an asymmetry -- `down_transmit`'s name/comment and two duty answers corrected instead |
| I.9 | no node has ever stated which TLV types it accepts, and the gate that reads it is dead | **BUILT 2026-12-08**: `iotdata_node_receive_types()`, DERIVED from `iotdata_node_on_frame()`'s arm list, with an agreement test that drives every type through the real dispatch. The answer to "who sets the mask" was NO ONE -- it is a fact about the build, not a policy |
| I.10 | a platform rule is not in force on the relay until written twice | **BUILT 2026-12-08**: `IOTDATA_NODE_LAYER_DUTIES` + `_DECLARE(n)`, a static assert on the count of duties a substituting layer has answered. Found two defects on the way -- `build_missing()` could not detect a hole, and the GATEWAY had I.7(d) as well |
| I.11 | a diagnostics dump writes to the store it is reading | **resolved** 2026-12-07 -- a snapshot bounds the walk, AND a finished walk releases the slot; the first alone was not enough |
| I.12 | does a flash-backed store recover the pool a panic left behind | **CLOSED 2026-12-08, ON SILICON.** Panic: YES -- `diag panic` on the relay, then `adopted=16rec/782b` against a pre-panic pool of 37% (753b). Brownout: NO, so a record TYPE now declares `critical` -- `LC` and `PWE` marked, and a critical insert checkpoints the whole staged pool. The confirmation needed a new INSTRUMENT (`adopted=`), not a new firmware |
| I.13 | a station in a diagnostic record is decimal | **resolved** 2026-12-07 |
| I.14 | `blackbox_filter_clear()` cleared the mode too | **resolved** 2026-12-07 |
| I.15 | a station filter did not persist | **resolved** 2026-12-06 |
| I.16 | `IOTDATA_NODE_DIAG_*` is both a macro and a wire value | **resolved** 2026-12-08 -- the wire family is `IOTDATA_NODE_DIAGNOSTICS_TYPE_*` now, named after its own key; 5 refs, 5 files, nothing on the air moved |
| I.17 | the platform's own module rows live in CONFIG | open, deliberately deferred |
| I.18 | the cart window is a RECORDER action and is not the recorder | **FIXED 2026-12-08** -- and not with a subject: it is the relay's own application CONTROL key `0x01`, which is what `_APP` already meant. RECORDER 0x03 freed, the platform's two NAMES deleted, `cart open\|close` added to the relay's console. Also settles I.6's open sub-question |
| I.19 | `NODE/RESET` advertised and implemented nowhere | **built** 2026-12-07 |
| I.20 | `iotdata_node_control_init()` has no production caller | **resolved** 2026-12-07: kept and documented |
| I.21 | a report is sized to the PROTOCOL's maximum, not the RADIO's | **resolved 2026-12-07** -- an accessor beside the transmit; its non-convergence claim belonged to I.11 |
| I.22 | PARTIAL is sent but never reassembled | open, knowingly deferred |
| I.23 | the station shared the settings block's version | **resolved** 2026-12-07 |
| I.24 | REQUEST wants SETTINGS' class/form shape | agreed, sequenced after I.17 |
| I.25 | the CONFIG `written` scope | **DECIDED 2026-12-08**: documented as the last write's echo (internal to the write path); differs-from-default ruled OUT because the store is dense. The patch half landed 2026-12-07. **CLOSED 2026-12-13: the scope WORD stays** -- it is the only surface that fix is observable through, and its one test guards it. The chosen-flag rides the SETTINGS lift |
| I.26 | a CONTROL command carries no reply, so REFUSED is unobservable | **CLOSED 2026-12-08**: both cheap halves built and the STATUS field proved to MOVE on silicon; the remaining reply half IS I.3's question, decided there. One question, one number |
| I.27 | the cart's CONFIG block reaches nothing | **CLOSED 2026-12-08.** Matt chose per-row notify -- and the mechanism was already complete: the table names a notify per row and `config_apply()` calls it for every row NAMED AND MOVED. The relay already overrode mesh's and content's; the cart's was a third instance of that pattern, plus `cart_reconfigure()` and ONE builder shared by init and notify. ddup's four rows want the same two lines |
| I.28 | the platform node layer's counters have no reader | **resolved** 2026-12-07 -- an accessor + a `node stat`; EIGHT counters, not the seven this entry listed. Its title and its "same spelling as the relay" claim are both WRONG, corrected in place 2026-12-08: see I.31 |
| I.29 | an absent numeric column reaches a JSON reader as `0` | **resolved** 2026-12-08 -- `null`, Matt's call; one line in csv2json.js, 6 assertions, mutation-verified both ways (absence is null AND a real zero stays 0) |
| I.30 | a node mid-dump is deaf, and the clear that would end the backlog cannot reach it | **FIXED AND PROVEN 2026-12-08**: three conservative knobs (queue depth 3, fill 75%, 10 frames/60s). Measured 0 of 15 replies before -> 11 of 11 frames received and 9 of 10 replies after, dump 23.4 -> 9/min. Mutation-proved, relay suite 853 |
| I.31 | the relay reimplements the node layer, so the PLATFORM's counter set is structurally ZERO there -- and I.28 pointed the relay's STATUS `refused` at it, publishing 0 for every refusal | **defect fixed** 2026-12-08 (STATUS reads the relay's own counter; `node stat` field order aligned). **The missing test now EXISTS and bites**: `node.status/the_refusal_count_moves` proved refused 1->2 then 2->3 on the relay. It needed a DISCRIMINATOR to do so -- sent as a bare `_control` it passed once a day and then failed accusing this entry of being unfixed (friction P.15) |
| I.32 | "a diagnostics dump starves the GATEWAY's control plane" | **PREMISE WITHDRAWN** 2026-12-08, the day it was filed: `ctrl=0` was the wrong counter (mesh frames on the air, not MQTT arrivals), and requests do arrive, parse, stage and air during a dump. The real counter `ctrl{req=}` exists now. **The remnant is closed too, measured the same evening**: under saturation (23.4/min) a node is DEAF -- 15 discriminated asks, all 15 staged AND aired by the gateway, 0 answered, `rx` unmoved on a validated counter. They never arrive, so the fault is I.30's and I.30's title is confirmed rather than withdrawn. (The row had a fourth cell in a three-column table and contradicted itself; rewritten 2026-12-13.) |
| I.33 | the first full 103-item run: 4 failures, 0 of them firmware | **ALL SIX FIXED AND VERIFIED 2026-12-09**. Every failure was a test asserting what the system never promised (incl. one demanding a SENDER a down frame deliberately does not carry, and one where setup chose a sensor by reading it then the next item re-asked and called it dead). One red suite was my own guard sweep's. Discriminator-by-default still OPEN for Matt |
| I.34 | a content advertisement the radio REFUSED is counted as an origination: the commit (generation, `told`, `advertised_ms`, sidecar) happens when the frame is BUILT, before `originate()` is even called | **FIXED 2026-12-10.** `READVERTISE_MAX` is 8, so eight refusals silenced an offer permanently, 12h apart, having aired nothing -- and a buffer-starved relay mid-dump (I.30's pool) is the ordinary way to refuse. Found by the first unit test `readvertise()` ever had (friction P.20). Fixed by neither candidate: the commit at build time is RIGHT, so `manifest_untell()` takes back the two fields that claim an audience heard something (`told`, `stat_advertised`) and leaves the generation spent. Both call sites untell; mutation-proved both ways |
| I.35 | the GATEWAY's content store reads STALE bytes after a file is replaced behind its back: `read()` keeps one `FILE*` open per id, and stdio served a small file wholly from its own buffer | **FIXED 2026-12-10, found on the bench.** `content-validate` recomputed the OLD crc64 from a file whose md5 had demonstrably changed, and the node then advertised that description. Only this backend, and only a write the module did not make -- every path it owns calls `_release()` first. The gateway's store is a plain DIRECTORY, so an operator's `scp` is the ordinary way in. Fixed with an unbuffered stream (in-place rewrite) plus a dev/ino comparison (replace-by-rename); both halves mutation-proved. **It is the read path TRANSFER will serve ranges through** |
| I.36 | a UART that OVERFLOWS says nothing | **OPEN**, tracked for later (Matt, 2026-12-10). It is the silence behind BOTH of 2026-12-10's hours-long hunts (the 119-byte frame tear, the flash-write deafness), each of which presented as a stalled transfer with every content counter healthy. ESP-IDF raises the events; the driver is installed with queue size 0 and a NULL handle, so they are never delivered. Wants a queue, a drain point, two saturating counters per port |
| I.37 | the re-ask could never be answered in time | **defect fixed** 2026-12-11 -- the retry path was five seconds short of useless |
| I.38 | `esp32-tool` sent a console verb the nodes stopped having, and the node's own help named the same dead word | **fixed** 2026-12-11 |
| I.39 | a node could be told about only four of its gateway's objects at a time, and the refusal was correct | **gap closed** 2026-12-11 |
| I.40 | a manifest destroyed the bytes it contradicted and THEN got refused, claiming it had superseded them | **two defects fixed** 2026-12-11 |
| I.41 | §8's only protection for our own content was checked against a station the node had stopped being | **defect fixed** 2026-12-11 |
| I.42 | a manifest off the air could state eight times the protocol's own maximum size, and be recorded | **defect fixed** 2026-12-11 -- `decode` enforces `encode`'s 2 MiB ceiling |
| I.43 | one object offered in five packings cost five offer rows, because nothing chose between them | **gap closed** 2026-12-11 -- and read it again before building the relay cache: the collapse happens at the RECIPIENT and *never at a relay*, a premise that expires the day a relay holds and re-offers |
| I.44 | there was no way to remove an offer a node had been told about | **gap closed** 2026-12-11, two ways |
| I.45 | the transfer timings were build constants, and the re-ask decision belonged to the application | **first slice of the transfer policy**, 2026-12-11 -- config rows 0x71/0x72/0x73, and the shape a fourth figure would follow |
| I.46 | loss could be waited for but not CAUSED, so no recovery path had ever been tested on purpose | **`diag drop` built** 2026-12-11 |
| I.47 | a replayed OLD advert destroys current bytes, and the generation cannot stop it | **CLOSED 2026-12-13: leave it** (Matt). The churn is bounded -- the corrected description supersedes the replayed one at its next origination, so the cost is one wasted transfer, not a stuck node. The alternative wants an advertiser-scoped monotonic that does not reset, more than four bits of wire, and persistence OUTSIDE the manifest row a withdraw deletes -- spent on a frequency nobody has measured. **And its premise SURVIVES the relay cache**: re-advertisement is gated on `m->local`, and I.41 forbids describing another station's id, so a caching relay serves but cannot describe |
| I.48 | a revocation arriving mid-transfer took the offer, left the bytes, and counted itself a success | **fixed** 2026-12-11 |
| I.49 | the console's argv was SHORTER than the longest command it had to carry, and the parser guessed | **fixed** 2026-12-12 -- a unit test had PINNED the truncation as intended |
| I.50 | the offers table was RAM, so a sleeping node forgot every offer about once a minute | **fixed** 2026-12-12 -- offers are node state on all three classes, with monotonic stamps |
| I.51 | opportunism: a node takes the answer to somebody else's question | **built** 2026-12-12, and measured on the air -- `stat_snarfed` counted apart from `stat_served` |
| I.52 | a withdrawn offer can come back, and a revoked one comes back describing nothing | **found and fixed** 2026-12-12 |
| I.53 | "nobody has stated this one" is a question the dense CONFIG store cannot answer, and a fix that asked it stopped working | **found and worked around** 2026-12-12 |
| I.54 | a duty-cycled requester asks without checking it will still be listening | **half FIXED** 2026-12-12 (the window check). **(b) BUILT 2026-12-13, option (B)** -- a transfer survives a deep sleep: optional `resume` on the filestore vtable, `insert_resume()` that RE-SUMS rather than trusting a retained crc (trusting it would manufacture I.59 at a brownout), RTC-held transfer plus a magic-guarded identity on the sensor, and the sleep inhibitor retired. Found and fixed a real defect on the way: the startup sweep would have reaped the live scratch on every wake. **Host-proved only** -- this bench builds `NO_SLEEP_DEEP=1` |
| I.55 | every exchange of a transfer cost a whole re-ask period, so 5 KB to a sensor took nineteen minutes and did not finish | **fixed** 2026-12-12 -- `_due()` answers progress as well as silence, and a continuation costs `SETTLE_S` (8s) |
| I.56 | a blind downlink is sent twice, and the second copy ACTS minutes later | **harness fixed** 2026-12-12. **The protocol question is DECIDED 2026-12-13**: an unanswerable ask is answered with an EMPTY CHUNKS value -- four bytes, already legal, already handled by every receiver -- acting as a NAK that ends the WAIT and not the transfer, with the requester counting NAKs against a budget and giving up as `ERR_ABSENT`. The holder stays stateless |
| I.57 | "I am busy" and "you already have it" were the same refusal, so neither could be tested | **found and fixed** 2026-12-13 -- `ERR_HELD`, and the manifest check comes FIRST on both classes |
| I.58 | three answers put on the air by the holder, not one chunk received | **OPEN** 2026-12-13, with the deciding experiment named. The loss path is confirmed real and sharper than first written: a relay dedups DOWNWARD on the frame hash for a day, and the four-bit attempt tag wraps every 16 asks -- which the 5 KB rung already reaches. **Direction chosen 2026-12-13: the ASK opens the gate at the relay** (content only), not an automatic discriminator; design open, and it belongs to the relay-cache exercise |
| I.59 | a whole object, assembled and checked, destroyed at commit -- and not one of the three classes said a word | **INSTRUMENT fixed** 2026-12-13 (nothing had ever read `content_tick`'s return but `REBOOT_REQUIRED`). The **mechanism is unreproduced**: the suite has passed twice since. Nothing asserts the new verdict, and nothing can until `diag drop` can corrupt a chunk rather than discard one |
| I.60 | an insert occupies TWO ids and only one of them was protected | **found and fixed** 2026-12-13 -- `content-delete 000001` would destroy a transfer's staging from underneath it. **And the tidy-up is refused, 2026-12-13**: `id_is_valid` at the delete door would break orphan-scratch cleanup, which the lab clear depends on |
| I.61 | a transfer's throughput ceiling is a build constant nobody has measured against a node that is awake and asking | **OPEN**, raised 2026-12-13 from the 5 KB rung's own counters. The 100-250 KB rungs are the first that cannot afford it |

---

## I.1 The mesh beacon interval is a fleet-wide constant held on one node — **RESOLVED 2026-09-28**

By **option 3**: the root STATES its cadence in the beacon rather than every node compiling the same
constant, and a relay derives its own tolerance from that. Stating the interval rather than a derived
timeout was the deliberate part — the root knows its cadence, the relay knows its tolerance, and the
relay is left with something it can take apart rather than an answer it must accept.

Reasoning retired from this doc 2026-12-07; it lives at the beacon's own definition.

---

## I.2 DIAG is cargo inside FORWARD rather than a peer of it

**Status: OPEN, deliberately parked 2026-10-04.** Raised while designing DIAG kind TRACE. Not to be
taken on before the Sweden deployment: it changes FORWARD's wire format, the duplicate-suppression
key, every relay and the gateway, and that firmware has to be frozen.

### What

FORWARD (ctrl 0x1) is simultaneously two things: the inward transport, and a wrapper announcing
"here is a packet I am carrying". Nothing names the direction a frame should travel, so direction is
implied by WHICH control type carries it -- FORWARD inward, rebroadcast outward. DIAG therefore has
a split personality: bare when it floods outward, wrapped in a FORWARD when it travels inward.

### Why it is worth revisiting

Four symptoms, all already present rather than anticipated:

1. **A payload that travels both ways needs two implementations.** TRACE appends a hop record on
   every hop, and so needs an append site in `forward_on_forward()` for the inward leg and another
   in `survey_rebroadcast()` for the outward one -- the same operation written twice because the two
   directions are different mechanisms.
2. **The transport parses its own cargo.** The dedup key is the ORIGIN's station and sequence, which
   lives in the inner packet, so a relay reads bytes 6-9 of the frame it is carrying to do its own
   routing job. The spec says so outright. A routing header holding origin and sequence itself would
   not need to look inside.
3. **A bare DIAG RESPONSE has no inward path.** `relay_receive_frame_diag()` drops it as "not ours
   to act on", because being carried inward is a property of FORWARD and not of the frame. It is
   harmless today only because every originator wraps its own.
4. **A leaf has to fabricate tree headers.** `app_survey.h` builds its own FORWARD with
   `TTL_DEFAULT` and itself as `sender_station`, despite not being in the mesh and having no cost.
   It works because the gradient check treats a never-heard sender as TTL_INFINITY away -- a node
   outside the tree constructing the tree's transport for itself.

### The shape it wants

A routing header that states direction, ttl, origin station and origin sequence, with sensor data
and DIAG as peer PAYLOADS of it rather than one nested in the other. Then direction is a field,
appending happens once, dedup reads the header it belongs to, and a leaf asks to be carried instead
of describing how.

### What it costs to leave

Every new DIAG kind that travels both ways pays symptom 1 again -- two append sites, two code paths,
two chances to disagree. TRACE is the first; a reachability kind would be the second.

## I.3 A command sent over the air is never acknowledged, so the manager cannot tell refused from unknown — **DECIDED 2026-12-08: deliberately NOT built**

Raised 2026-10-12 while widening the app control seam so a refusal stops reading as a missing
feature. That fixed the wording at the node; it could not fix it at the far end, because there is
nothing at the far end to fix.

### What

A CONTROL key travels in a DOWN frame and produces no reply. The node services it, declines it, or
has never heard of it, and in all three cases the manager sees exactly the same thing: nothing. The
only evidence a command existed is a side effect the operator has to go looking for -- a STATUS
field that changed, a reboot, a report that arrived anyway.

The node knows which of the three happened. `node_process_control` counts `stat_commands`,
`stat_refused` and `stat_unknown`, and holds the last refusal's words. None of them leaves the
node: they are read by the relay's own console and by nothing else. The CONTROL report answers
"which commands do you accept", which is a different question -- a node advertises `node-rollback`
whether or not it has a slot to roll back to, because it does implement the verb.

### The evidence

- `iotdata_node_control_encode()` packs the INVENTORY only. There is no counter, no last-command
  field, and no per-command status anywhere in the five reports.
- The relay console gets the answer by snapshotting `stat_unknown` and `stat_refused` around
  `node_process_control` and seeing which moved. That trick works because the console is INSIDE the
  node. Over the air there is nothing to snapshot.
- The gateway reaches the same outcome a third way: for its own content commands it borrows the
  content module's emit and forwards the SAY lines to MQTT as `diag` responses. That is a module
  being helpful, not a protocol feature, and only the content module does it.
- Three dispatchers -- `iotdata_node_runtime.h`, `relay_node.h` and the gateway's
  `iotdata_gateway_node.h` -- each keep their own copy of these counters, which is a sign the
  counters are incidental rather than part of anything.

### Why nothing catches it

Every host test drives the handler directly and reads the counters directly, because it is linked
into the same process. The testbed proves a command WORKED by observing the effect -- a relay that
rebooted, a bundle that applied. Neither harness can notice that a command which did NOT work is
indistinguishable from one aimed at a node that never had the verb, because neither harness ever
has to ask a node what happened.

In the field it shows up as the thing that prompted this entry: `node rollback` to a relay with no
fallback slot looks exactly like `node rollback` to a build compiled without it, and the operator's
next move -- check the build flags, reflash -- is wrong in one of those two cases.

### What the options look like

1. **Leave it.** The operator confirms by consequence: ask for STATUS afterwards and see. Cheap,
   and it is what every command does today. The cost is that the confirmation is a second
   round-trip the operator has to know to make, and on a node whose receive window is minutes wide
   that is minutes before "did my command land" can even be asked.
2. **A counter triple in STATUS.** `commands`, `refused`, `unknown` as three u32s in the node
   group, so the manager diffs them across two reports. Nearly free on the wire, reuses a report
   that is already being asked for, and needs no new format. It says how many, not which: two
   commands in one frame and the manager can tell that one was refused but not which one.
3. **An ACK TLV on the UP path.** The node answers a CONTROL frame with one record per key --
   subject, action, result. Exact, and it makes `iotdata_node_control_result_t` a wire type rather
   than an internal one. It is also a new TLV, a new direction for an exchange that has so far been
   one-way, and a question about what happens when the ack is the frame that gets lost.
4. **A refusal is a DIAGNOSTICS record.** The node already has a recorder with a report nobody has
   to extend, and a refusal is exactly the kind of thing it exists to remember. Costs nothing new
   in the protocol; costs a diagnostics pull to find out, and says nothing on a node built without
   the recorder.

### **DECIDED 2026-12-08 (Matt): option 1/2 — the counters, and no reply on the air yet**

The counter route is **already built and working**, which is what makes this the cheap answer rather
than the lazy one: `commands`, `refused` and `unknown` are in STATUS's node group (I.26's second
cheap half), the relay reports its own `refused` correctly since I.31, and a manager diffs the triple
across two reports. So "did my command land, and was it refused" IS answerable today -- just not
"which of the two commands in that frame".

**What is deliberately NOT being built, and why it stays written down:** the ACK TLV (option 3) is
exact, and it is also a new TLV, the FIRST reply direction for an exchange that has been one-way
since it was designed, and a question nobody has answered about what happens when the ack is the
frame that gets lost. That last part is the real cost: an unreliable acknowledgement invites a retry,
and a retry of an identical command is a DUP for a day (I.8) unless every retry discriminates. Not
worth opening before the deployment.

**Revisit when:** a single frame routinely carries more than one CONTROL key (the counters stop being
enough the moment *which one* matters), or when CONTENT's transfer needs a reply direction anyway --
at which point the loss semantics get answered once, for both.

### What it costs to leave

Every verb that can be refused for a runtime reason adds another way for a remote operator to
misread silence. There are four already -- rollback with no fallback slot, an OTA apply with
updates switched off, an OTA apply while one is running, a cart command with `CART_ENABLE` off --
and each of them is a condition that can only be discovered by standing in front of the node.

---

## I.4 A node disowns its own broadcast for thirty seconds, but a relay hands it back minutes later

**Status: PARKED 2026-11-09**, deliberately and with the evidence already in hand. Option 1 is
ruled out. Between 2 and 3 the answer turns on what provenance MEANS on a down frame, which is a
specification question rather than a patch, and the next documentation pass -- consolidating what
is written against what implementation has since taught -- is where it should be answered. A
protocol change is acceptable if that is where it lands.
>
> IT DOES NOT BLOCK CONTENT, which is why parking it is safe rather than merely convenient. §4's
> station rule already refuses an inbound manifest naming one of our own ids, so nothing a node
> holds or offers can be damaged by its own echo; what is wrong is a diagnostic counter and the
> double execution of a broadcast CONTROL frame, neither of which is in the manifest or transfer
> path. The one thing to re-check when TRANSFER lands is the eight-slot ring against a chunk frame
> rate -- and acting twice on a chunk writes the same bytes at the same offset, so even that is
> idempotent.

Raised 2026-11-09 from the content system tests, which made it visible on the bench for the first
time: the gateway's log shows it refusing its OWN content ids, by the hundred, over a twenty minute
run.

### What

A node records every down frame it originates in the acted ring, so the echo coming back off a
relay is a repeat by construction and nothing acts on it twice. That is what let `broadcast` stop
being a special case for the gateway, and it is the right model.

The ring has one window for two different jobs:

  ONE, the same frame heard by two paths within seconds. Wants a SHORT window, because -- as the
  header says in as many words -- "a deliberate repeat after the window is a new command and is
  acted on, which is what makes the window short: re-sending something because it seemed not to
  arrive has to work".
  TWO, the echo of our own origination. Wants a window as long as the frame can still be in
  flight, which is not seconds: a relay HOLDS a broadcast down frame and delivers it to each
  station when that station is next listening. On this bench that is a 60s receive period. In
  deployment it is six hours, and the frame stays live in the relay's slot table for a week.

Thirty seconds serves the first job and cannot serve the second. Eight slots make it worse: the
ring evicts by age, and a gateway staging control frames and re-advertising content fills eight
slots well inside the window, so an origination can lose its slot before its echo returns.

### The evidence

From the gateway's journal, station 001, during the content suite. It broadcasts, the relay repeats
it, and the frame comes back byte-for-byte identical:

```
20:49:24.802  node: down -> FFF (43 bytes, stored, content)
20:49:24.813  device-e22900t22: write: sent 43 bytes
20:49:24.813  0000: 0F FF FF FF 40 0E 24 01 00 10 08 00 01 C0 BA 68 ...
20:49:24.813  content: 001008 re-advertised
20:49:28.709  device-e22900t22: read: 43 bytes, rssi=-39 dBm
20:49:28.709  0000: 0F FF FF FF 40 0E 24 01 00 10 08 00 01 C0 BA 68 ...   <- the same bytes
```

and then, repeatedly, the node declining its own work:

```
20:51:43.816  content: offer 001008 not taken -- that id belongs to another station
20:52:47.610  content: offer 00100a not taken -- that id belongs to another station   (+34s)
20:53:44.327  content: offer 00100a not taken -- that id belongs to another station   (+45s)
20:53:55.528  content: offer 00100a not taken -- that id belongs to another station   (+7s)
```

Station 001 is the gateway. `001008` and `00100a` carry 001 in their upper bits, so by §4 only the
gateway can have authored them: every one of those lines is the node meeting its own echo. The +34s
and +45s cases are outside the window. The +7s case is inside it, which is the eviction.

### Why nothing catches it

The host test hands the echo straight back:

```c
/* exactly the bytes we put on the air, handed back as a relay would */
ASSERT(!node_on_packet(&ns, captured_packets[before], (size_t)mine_len, IOTDATA_STATION_BROADCAST));
```

Same tick, same `now_ms`, one frame in the ring. It passes, and it will keep passing. What it does
not model is the two things that actually happen: a delay, because the relay holds the frame for a
station's window, and traffic, because a real node originates more than one frame at a time.

Both are a loop and a clock away from being covered, and `iotdata_node_down_acted()` takes `now_ms`
as an argument, so neither needs a bench to demonstrate. Driving the ring directly:

```
the window: a relay holds a broadcast and hands it back on the station's own window
  ok   we originate it, and record it as we go
  ok   the echo 4s later is a repeat -- what the host test covers
  FAIL and the echo 45s later is STILL a repeat
  FAIL and after a 6h deployment receive window

the slots: a node originates more than one frame at a time
  FAIL our frame is still disowned after 8 more went out
```

THE THIRD ONE IS THE SHARPEST, and it was not what prompted this. The echo in that case comes back
after ONE SECOND -- well inside the window -- and is acted on anyway, because eight other
originations have taken every slot and ours was evicted by age. A gateway mid-test stages control
frames and re-advertises content; eight is not many.

### What it costs today, which is not nothing

For CONTENT the damage is already stopped, but by the OTHER guard: §4's station rule refuses an
inbound manifest naming one of our own ids (`ERR_STATION`). So the bytes are safe -- and the cost
is that `stat_foreign`, whose job is to count peers naming ids that are not theirs, counts mostly
US. A field gateway shows a climbing foreign count caused entirely by its own advertisements, which
is a diagnostic that cannot be read.

For a broadcast CONTROL frame there is no second guard. A command addressed to the fleet is
addressed to us as well -- that is the point of accepting broadcasts -- so when a relay hands it
back after the window, the originating node executes its own fleet command a second time. Nothing
in the acted ring's own reasoning intends that; it is what the thirty seconds is for.

### What the options look like

  ONE: make the window long enough for the second job -- `ttl_bcast_ms`, since that is exactly how
  long the frame can still be in flight -- and accept that an operator re-sending a command inside
  that window is ignored. Cheapest, and it breaks the thing the short window was protecting. NOTE
  that on its own it does not even fix this: the eviction case above fails after one second, so
  whatever the window becomes, the ring also has to hold as many frames as a node can have in
  flight. A longer window with eight slots is a ring that forgets faster the busier it gets.

  TWO: two rings, because there are two jobs. A small short-window ring for "heard twice", and a
  separate origination record kept for as long as our own frame can live. Costs a second ring and
  says what it means.

  THREE: stop using time for the second job at all. Our own origination is knowable exactly -- a
  sequence we issued -- so a node could recognise its own frame by identity rather than by bytes
  inside a window. Cleanest, and the largest change: it wants a field, or a rule about what the
  header already carries.

The choice turns on whether a deliberate re-send has to work, which is an operator question rather
than a protocol one, and is why this is here rather than patched.

---

## I.5 A TLV's admissible length was never checked against what a packet can carry

**Status: RESOLVED 2026-11-22**, the same day it was raised, by a static bound in the setter.
Kept here rather than deleted because the reasoning explains why an error code that looked dead
was not, and why the check is deliberately not the one it first appears to want.

### What

A TLV's length field is eight bits, so `iotdata_encode_tlv()` can never be handed more than 255
and a comparison against `IOTDATA_TLV_LENGTH_MAX` is unreachable by construction. That is why
`IOTDATA_ERR_TLV_LEN_HIGH` sat in the error enum raising nothing and read as dead weight.

But 255 is not the bound that binds. What a packet can carry is the compiled maximum packet size
less the header, the presence bytes and the TLV's own framing -- `IOTDATA_TLV_VALUE_MAX`, which
comes to 246. A caller offering 247 was accepted and failed later as a buffer error that named
nothing.

### The evidence

The constant already existed, and the whole system already sized its buffers by it: the node
variant TLV, the runtime key-value buffer, the control payload, the TSA encoder. Only the library
itself never checked.

And a test had written the problem down and worked around it:

```c
/* header(4) + presence(3) + tlv_header(2) + data(255) = 264, exceeds pkt[256] */
uint8_t big_pkt[512];
```

The sum was right. The conclusion -- that 255 is therefore not a legal length -- was never drawn;
the buffer was enlarged instead so the oversized TLV would go through.

### The answer, and why it is not the obvious one

```c
if (length > IOTDATA_TLV_VALUE_MAX)
    return IOTDATA_ERR_TLV_LEN_HIGH;
```

One comparison, against a build constant. The tempting alternative -- check against the space
ACTUALLY left in this frame -- was built first and then rejected, for two reasons:

- it makes the same call answer differently depending on where it appears in a sequence, and
  differently again between the ordered and deferred modes, because only one of them knows a real
  write position when a TLV is offered;
- it assumes the frame length is already decided, and it need not be. A caller may pack
  everything, look at the total, and only then choose a frame -- offering the compiled maximum as
  the buffer and transmitting `packed_bytes`. At the moment a TLV is offered there may be no frame
  length to measure against.

So the two questions are kept apart. **Can any packet carry this TLV** is a property of the TLV
and the build, answered at the setter as `IOTDATA_ERR_TLV_LEN_HIGH`. **Does this packet fit this
buffer** is a property of the whole packet, answered at `encode_end` as `IOTDATA_ERR_BUF_TOO_SMALL`.

Three sibling codes that raised nothing and marked nothing were removed the same day:
`TLV_UNMATCHED`, `TLV_KV_MISMATCH` and `TLV_VALUE_HIGH`, all describing validation of the KV
payloads that was never written.

### The wording — **FIXED 2026-12-08**

`IOTDATA_ERR_BUF_TOO_SMALL` read "Buffer too small for minimum packet", and one code is raised by
two different shortfalls: a buffer under the minimum a packet can possibly need (`buf_size <
IOTDATA_HEADER_BITS / 8 + 1`, one site) and a buffer that ran out while this packet's content was
written (every other site, and the common one) -- which is an OVER-a-maximum case the words
described as its opposite.

Now: **"Buffer cannot hold the packet (under the minimum, or out of room for its content)"**. A
rewording rather than a second code, because a reader of either case needs the same thing done about
it: a bigger buffer or a smaller packet. Nothing asserted the old string, and `test-failures`
(81/81) plus `test-suites` (24/24) pass.

---

## I.6 The protocol/application line is drawn in CONTROL's number space, and nothing holds it — **RESOLVED 2026-12-08**

**THE DECISION, in Matt's words:** *the platform may go on adding arbitrary OPTIONAL features, as
long as it keeps their keys below 0x80 and non-clashing; the app just includes them, for its config
and control, and does as it pleases with 0x80 and up.* So CONTROL's key space has **two owners**,
and the question for any verb is WHOSE FEATURE IT IS — not who happens to register it. That is
neither of the two options this entry offered (renumber everything an application registers, or
declare the range decorative).

**BY THAT TEST BOTH EXISTING KEYS ARE THE PLATFORM'S**, which is the opposite of what I.18 had
concluded hours earlier: *"not the protocol's"* does not make a thing *"this application's"*. The
cart's driver and its eleven CONFIG rows live in iotdata-platform, and `measure`'s argument is an
`IOTDATA_NODE_SENSOR_MASK_*`. An application that includes the cart must send the same byte as every
other, or `ctrl-send 0x01=01` means something different per node. Both are allocated in
`iotdata_node_control.h`'s registry **at the values they already had** — a declaration move with no
wire change and nothing reflashed.

**WHAT HOLDS THE LINE** is `iotdata_node_control_init()`, the one seam every application's table
passes through, plus asserts generated from the registry: a CONTROL key must be one the platform
allocated or 0x80 and up, and a SUBSYSTEM action (0x40..0x7F) registered by an application must be
0x80 and up. Covered by `test_node_control`'s `test_key_ownership`, including the instrument check
and two fork death-tests, because a guard nobody tests is what I.10 is about.

**THE SUB-QUESTION DISSOLVED AT ITS PREMISE.** This entry asked whether a proprietary SUBJECT or a
proprietary ACTION is the right home for an application verb about a *system* subject. The one
instance — `ACTION_DIAG_CART_ENABLE`, a system action number in the protocol header for a feature
one application has — is deleted (I.18). The verb was never about a system subject: opening the 5V
rail to a side Pi is not a fact about the recorder, the node, or anything this protocol defines.

**STILL NOT GUARDED, DELIBERATELY:** nothing stops the LIBRARY allocating an action >= 0x80. The
registry's band asserts keep the platform half honest; the library's actions are per-subsystem and a
sweep there would be a lint, not a seam. Cheap if it ever matters.

Full reasoning retired from this doc 2026-12-13 — it lives at the registry and its asserts in
`iotdata_node_control.h`, which is where somebody about to change this back will be standing. The
ownership rule and the argument grammar are in [NOTES_CONTROL](NOTES_CONTROL.md) §2 and §7.

## I.7 A node states a receive window it does not keep, and a holder spends that promise — **(d) FIXED 2026-12-08; (a) (b) (c) DECIDED 2026-12-13, unbuilt**

**Status: OPEN.** Measured 2026-12-03/04 on the bench and by reading the template; moved here from
`iotdata-testing/doc/node.md` findings 23, 26 and 27 when that document was cut back to the tests it
owns. Four parts, one subject: what a RECEIVE report MEANS, and who may act on it.

### What

A sleeping node advertises when it will listen; a holder uses that to decide whether to send now,
hold, or discard. Four things make the promise and the behaviour disagree.

**(a) THE WINDOW IS A PASSENGER ON THE TRANSMIT CADENCE.** `elapsed_ms` only advances in whole
transmit cycles (`iapp_cycle_elapsed(awake_ms + sleep_ms)`), and the sleep is computed from the
transmit period alone -- `app_sleep__delay`: `TRANSMIT_PERIOD_S - awake_ms` -- so the window opens at
the first cycle boundary at or after it is due, overshooting by up to a full period. But the delay a
report STATES is the nominal one: `window_delay_s()` answers `(every_ms - elapsed_ms) / 1000`, which
knows nothing about when the application will next be awake. At the shipped defaults -- transmit
300s, window interval 6h, window 5s -- the believed window overlaps the real one about **1.7% of the
time**.

**(b) AND THE HOLDER ACTS ON THE BELIEF BY DISCARDING.** `iotdata_node_down_window()` sets
`st->window_at_ms = now_ms + delay_s * 1000`, so a report heard hours earlier fixes an instant in
the future; then `down_offer_topic()` does

```c
else if (remaining > 0u && iotdata_node_receive_fits_ms(len, bps, remaining))
    keep = false;   /* its window is open and the rebroadcast fits inside it */
```

so a command arriving while the gateway BELIEVES the window is open is transmitted once and not held
at all. The node is mid-sleep, up to five minutes short of its real window, and there is no second
copy anywhere. Compounded by I.8, a retry of the same command is a DUP. **A command lost by
arithmetic, with every counter reading zero.**

**(c) THE CADENCE SURVIVES A DEEP SLEEP ONLY BECAUSE THE APPLICATION PUT THE NODE IN RTC MEMORY.**
The window itself never spans a sleep -- it opens, polls and closes inside one wake -- so nothing
needs persisting there. What must survive is `elapsed_ms` and `window_pending`, and they do only
because `_iapp_operating` is `RTC_NOINIT_ATTR` and holds the node BY VALUE.
`iotdata_node_runtime.h` states this as a fact about callers, not a requirement it enforces. An
application that deep sleeps with the node in `.bss` gets `elapsed_ms = 0` on every wake, so
`window_pending` never becomes true: it never opens a window and never advertises one. It reports
normally, answers everything it is awake for, and is simply unreachable -- no error, no log, nothing
to grep for. A cold boot restarts the cadence by design, so a power-cycled sensor at the shipped
default is out of reach for **six hours** while looking perfectly healthy.

**(d) AND AN ALWAYS-ON LAYER REPORTS A DUTY-CYCLE WINDOW IT NEVER KEEPS -- FIXED 2026-12-08, with
I.10's duty table; (a), (b) and (c) are what remains open.** The relay's `LAYER_DUTIES` answer for
`RECEIVE_WINDOW` now states no duration at all rather than the window SETTING, which there is a
cadence scope and not a duty cycle -- and the same hole was found in the GATEWAY on the way. Left in
place below because it is the clearest statement of why the platform's rule exists. The description
that follows is of the defect as it was.

The platform's rule is
explicit -- `iotdata_node_build_receive()` states `receive_always ? 0 : window_s` and omits a zero,
because "unstated" and "a window too short to use" must never look alike. **The relay does not use
that builder**: it has its own (`relay_node.h`), which reads
`iotdata_node_settings_window_s(st->settings)` unconditionally and has no `receive_always` to
consult (see I.10). So it reports the 30s window scope that happens to sit in its RECEIVE rule. A
manager reading `duration-s: 30` from the relay concludes it is duty-cycled and may wait for a
window that never opens.

### Why nothing catches it

The bench cannot see any of it. Here the transmit period EQUALS the window interval (60s) with a 30s
window, so the nominal and real openings coincide to within one awake time and every delivery is
advert-triggered (`57D is listening -> delivering`), which is the path that works. In the field the
two differ by orders of magnitude. Nothing exercises the deep-sleep path either: both bench sensors
are flashed `NO_SLEEP_DEEP=1`, and the unit groups all run in one process. And (d) has never hurt
because the relay never calls `receive_append`, so no advert carries that window -- the 30 exists
only in an answer to a question.

### The options

1. **THE SLEEP HONOURS THE WINDOW** -- `sleep_ms = min(next transmit due, next window due)`, with a
   window-only wake that listens without building a packet. The correct fix and the complex one: the
   sleep hook has to consult the node layer, the wake path has to skip the sensor read and the packet
   build, and a window-only wake sends nothing -- so the holder has only the previously stated delay
   to go on, which is now accurate BY CONSTRUCTION, which is the point.
   `iotdata_node_receive_announce()` already exists and is unused: an advert-only frame at the top of
   such a window would make delivery advert-triggered again, for one short transmit per window.
2. **THE NODE STATES A DELAY IT WILL KEEP** -- quantise the answer up to the next transmit boundary.
   Cheap arithmetic, no extra wake, no power cost, and the promise becomes exact; the window just
   opens later than it nominally should. It needs the node to know the application's cycle period,
   which is a new downward coupling and would have to arrive as configuration (`cfg->cycle_period_s`)
   rather than as a platform `#if`, per the seam rule.
3. **AND REGARDLESS OF 1 AND 2: A CALCULATED BELIEF MUST NOT DISCARD THE ONLY COPY.** The hold table
   does not record WHERE its window belief came from -- "I heard it say *I am listening now*" (an
   advert, delay 0, heard this instant) and "I computed that it ought to be listening by now" (a
   countdown from a report heard hours ago) are the same `window_at_ms`. Only the first is evidence.
   Keeping the provenance and letting only an advert suppress the held copy is a two-line change,
   costs one buffer, and turns *command lost* into *command delivered at the next advert*.
4. **For (c):** put the cadence in the STATE BLOCK -- persistence rather than retention, which covers
   the cold boot as well. `iotdata_node_runtime.h`'s own "NO PERSISTENCE YET" is waiting for this.
5. **For (d):** give the relay layer an `always listening` flag of its own and honour the platform
   rule; or stop seeding a window scope into an always-on node's RECEIVE rule; or accept that the
   report means "my configured window scope" rather than "my window" and say so here.
   **-- TAKEN 2026-12-08, the first way, with I.10's duty table.**

### DECIDED 2026-12-13 (Matt): 3 now, then 1 with I.54(B), and 4 for (c)

**OPTION 3 IS BUILT, 2026-12-13.** `iotdata_node_down_station_t` carries `window_witnessed`, set from
`iotdata_node_receive_delay_s(rx) == 0u` on every snoop -- assigned rather than OR-ed, so a station
that said "now" and later states a countdown is believed about the countdown -- and
`down_offer_topic`'s suppression now requires it. A computed window therefore transmits AND holds, so
a wrong sum costs one duplicate down frame (which the receiver's own acted-window throws) instead of
the command. Covered by `test_node_down`'s `4b. a computed window does not discard the only copy`,
and **mutation-proved**: removing the `window_witnessed &&` fails exactly the computed-window
assertion and nothing else. NOT yet exercised on hardware -- the bench cannot see it (this entry's
own "why nothing catches it" says why), so the unit test is the whole of the proof for now.

**OPTION 3 GOES IN FIRST AND ON ITS OWN MERITS**, independently of everything else here, because it
is right under every other choice: *a calculated belief must not discard the only copy.* The hold
table cannot today distinguish *"I heard it say I am listening now"* -- an advert, delay 0, heard
this instant -- from *"I computed that it ought to be listening by now"*, a countdown from a report
heard hours ago. They are the same `window_at_ms` and only the first is evidence. Keeping the
provenance and letting **only an advert** suppress the held copy is two lines and one buffer, and it
turns *a command lost by arithmetic, with every counter reading zero* into *a command delivered at
the next advert*.

**OPTION 1 IS THE REAL FIX AND IS THE ONLY PART OF THIS ENTRY STILL UNBUILT** -- `sleep_ms =
min(next transmit due, next window due)`, with a window-only wake that listens without building a
packet.

**AND IT IS NOT THE SAME WORK AS I.54(B), WHICH IS A CORRECTION TO WHAT I WROTE HERE.** I called
them one mechanism when these were being decided; building (B) showed otherwise. (B) needed the
transfer to SURVIVE a sleep, and it then runs on the ordinary transmit cadence -- it is built and
this is not. Option 1 is the separate claim that a sleep should WAKE for a window, so the delay a
node states is accurate by construction rather than by arithmetic. It also carries the only clock
requirement left in this entry, and it is a main-loop restructure on battery nodes that this bench
cannot exercise (`NO_SLEEP_DEEP=1`), which is why it is last.
`iotdata_node_receive_announce()` already exists and is unused: an advert-only frame at the top of
such a window makes delivery advert-triggered again, which is the path that demonstrably works.

**OPTION 2 IS SKIPPED.** Quantising the stated delay up to the next transmit boundary is the cheap
stopgap, and option 1 makes the promise accurate *by construction* rather than by arithmetic that
has to be kept in step. It would also need `cycle_period_s` to arrive as configuration (the seam
rule forbids a platform `#if` in a node header), which is a new downward coupling bought for
something option 1 deletes.

**OPTION 4 FOR (c)**, and (c) is the one with the worst field symptom in this entry: a power-cycled
sensor at the shipped default is unreachable for **six hours** while reporting normally, answering
everything it is awake for, and leaving nothing to grep for. The cadence goes into the STATE BLOCK
-- persistence rather than retention, which covers the cold boot as well as the sleep.
`iotdata_node_runtime.h`'s own *"NO PERSISTENCE YET"* is waiting for exactly this, and **I.50 is the
precedent**: the offers table made the same move, for the same reason.

### BUILT 2026-12-13 -- option 3 and option 4; option 1 remains

**OPTION 3 (for (a)/(b)):** `window_witnessed` in the down table. Only a station that ADVERTISED an
open window (`receive_delay_s == 0`) earns the suppression of the held copy; a window this node
merely COMPUTED gets no such credit, because a computed belief is not evidence. Mutation-proved
(remove the flag from the condition and exactly one check fails: *a COMPUTED open window delivers
now AND keeps a copy*).

**OPTION 4 (for (c)):** `IOTDATA_NODE_WINDOW_STATE_TAG` ("WIN1"), with
`iotdata_node_window_persist_pack()`/`_restore()` beside `window_advance()`, registered by the
sensor app before `state_load()` and packed immediately before the flush.

**TWO THINGS MADE IT MUCH CHEAPER THAN THIS ENTRY ASSUMED, both found by reading rather than
assuming:**

1. **IT COSTS NO EXTRA FLASH WRITES.** I was about to put the wear question to Matt as a design
   call. The sensor's state blocks are already flushed *write-through at the end of every cycle* --
   the app's own comment says so -- so this adds eight bytes to a write that was happening anyway.
2. **IT NEEDS NO CLOCK, so I.50 is NOT the precedent after all.** The offers table persists
   INSTANTS and therefore needed `sched_clock_ms`. `elapsed_ms` is a DURATION: persist it, restore
   it, keep advancing. That is what makes this work on a node that has not yet heard the time from
   anybody -- which is exactly the node this fixes, since a cold-booted sensor has no time either.

**TWO DELIBERATE NON-FEATURES.** `window_open`/`window_end_ms` are not persisted: a window opens,
polls and closes inside one wake, so there is never a meaningful one to restore, and a restored
half-open window would have a cold-booted node believe it was listening before its radio was
configured. And nothing is validated against the currently configured interval -- an `elapsed_ms`
larger than it means the interval was shortened while the node was off and the node is overdue,
which the test asserts opens a window at once rather than being clamped away.

**A PENDING ADVERT COMES BACK PENDING**, because the frame that would have carried it demonstrably
never went -- the node went down instead of sending it. Being wrong costs one window opened early;
the other error costs the six hours this exists to remove.

Mutation-proved (make the restore a no-op and four checks fail, including the one that distinguishes
it from the old behaviour: *without the restore, nine seconds after a cold boot is nine seconds*).

## I.8 An operator could not retry a command: nothing minted a DISCRIMINATOR (FIXED), and the gateway still ignores its own dedup verdict (OPEN)

**Status: FIRST HALF RESOLVED 2026-12-07. The second half is still OPEN and is still a decision.**
Traced 2026-12-03 (doc/node.md findings 24 and 25). The protocol defines the remedy, the down
table's whole design depends on it, and nothing that originates a command had ever used it.

> ### RESOLVED: an originator can now write one, and an operator can ask it to
>
> `iotdata_node_down_discriminator()` mints four bytes next to the hash it exists to defeat;
> `node_send_down()` appends the TLV when asked; `--again` on the control tool and `"again": true`
> on the ctrl channel are the asking. **Never automatic** -- an originator that discriminated every
> frame would stop any flood terminating, since no relay could recognise its own copy coming back.
> Unit cover in three suites, and `node.discriminator` (4 items) asserts the pair on hardware: the
> same MEASURE sent twice is acted on ONCE, sent twice discriminated is acted on TWICE. It is
> visible in the gateway's own log, which is the shortest statement of the whole issue:
>
> ```
> node: down -> F1B (10 bytes, tracked,   control)                  <- the command
> node: down -> F1B (10 bytes, duplicate, control)                  <- sent again: judged a dup, SENT ANYWAY
> node: down -> F1B (16 bytes, tracked,   control, discriminated)    <- sent again with --again: a new down
> ```
>
> Six bytes buys the retry: a two-byte TLV header and the four-byte value.
>
> **A second defect fell out of it and is also fixed.** No TLV walk in the tree NAMED the type, so
> a discriminator fell through to the `unknown` arm: every deliberate retry would have bumped a
> counter that is read as "a manager is speaking a dialect I do not have", and the platform walk
> would have written a blackbox record saying so. The frame still worked, which is why it would
> have stayed -- nothing fails, a number just stops meaning what it says.
>
> **What this does NOT do is change what a repeated click means today**, because the gateway still
> does not honour its own verdict. See the paragraph below, which is the open half.

### CLOSED 2026-12-08: THE GATEWAY IS RIGHT, AND THIS HALF WAS A MIS-READING OF THE ARCHITECTURE

**Matt, asked to decide it:** *"i am not sure why we dedup down frames at all on the gateway? i
think we were only dedup upwards?"* -- and that instinct is correct. There are TWO mechanisms here,
they belong to two different roles, and this entry had collapsed them into one:

| | UPWARD | DOWNWARD |
|---|---|---|
| **gateway** (an MQTT<->air bridge; does NOT need to be a mesh node) | `ddup`, on `{station, sequence}`, on a peering fast path before anything reaches MQTT -- for co-existing gateways hearing the same node from different physical locations | **NOTHING, and nothing is needed**: what arrives from MQTT is UNIQUE BY CONSTRUCTION |
| **relay** (definitely mesh; the architecture is a flooding mesh) | a recently-seen `{origin_station, origin_sequence}` is never re-forwarded (`relay_mesh_forward.h`) -- the same frame by two paths IS the same frame | the **FRAME HASH**, and this is one of the reasons `IOTDATA_NODE_TLV_DISCRIMINATOR` exists |

**SO THERE IS NO ASYMMETRY TO RESOLVE.** The relay honours the verdict because a flooding node that
re-forwards what it has already seen is the flood; `IOTDATA_NODE_DOWN_DUP`'s own comment -- *"seen
before: throw it, and stay quiet -- that silence bounds the flood"* -- is written from exactly that
caller's point of view. The gateway calls `iotdata_node_down_offer_topic()` for a different purpose:
to put the frame in the HOLD TABLE so a duty-cycled sensor can be served when its window opens.
There, `DUP` means "I already hold this exact frame for this target", which is no reason to go
silent and arguably a reason to transmit, because a held frame is one that has NOT been delivered.

**WHAT IS ACTUALLY WRONG IS A NAME AND A COMMENT**, not a missing caller. `iotdata_node_down_transmit(ev)`
and its *"Everything except DUP means put it on the air"* encode only the repeater's reading of a
verdict that two callers consume differently -- which is what led this entry, and then the
DOWN_VERDICT duty answers in `relay_node.h` and `iotdata_gateway_node.h` (I.10, written the same
day), to record a role difference as a defect "nobody chose". Both duty answers are corrected.

**A DELIBERATE NON-GOAL, RECORDED SO NOBODY "FIXES" IT.** Two different MQTT clients sending the
same command WOULD be a genuine duplicate, and this gateway does not dedup that. *"it's an
architectural change if there would be."*

**AND ONE OBSERVATION FOR LATER:** `ddup` is architecturally independent of mesh -- a gateway need
not be a mesh node -- but its ring is `iotdata_mesh_dedup_ring_t`, declared in `iotdata_mesh.h` and
owned by `mesh_state`, which `ddup_begin()` borrows a pointer to. It works only because `mesh_begin()`
is always called first. An ownership mismatch of the same kind as the cart sitting under RECORDER;
it does not bite today.

### WHAT THE OPEN HALF USED TO SAY

The second half of the original finding was read as a DECISION rather than an edit. `node_send_down()` computes `iotdata_node_down_offer_topic()`'s verdict, logs it, and
transmits regardless; `iotdata_node_down_transmit(ev)` exists for exactly this and still has no
caller in the gateway. So an undiscriminated repeat still goes on the air, and whether it does
anything depends on who is holding it -- the acted window at the far end for thirty seconds, a
relay's hold table for a day.

**Why it was deliberately NOT fixed alongside the above.** Honouring the verdict would make a
repeated command silently do nothing, everywhere -- more honest and less useful -- and `--again` is
what makes that acceptable rather than merely strict: there is now something for an operator to do
about it. So the fix is cheap and the question is no longer blocked, but it is still a behaviour
change and it is still the user's call. `node.discriminator` deliberately does not assert either
way on it: every claim in that file holds whether the gateway honours the verdict or not, which is
what made the test writable before the decision.

### What

A down frame has no identity of its own -- its sequence is invariant -- so the dedup key is THE HASH
OF THE WHOLE FRAME, and `iotdata_node_down.h` says why at length: *"THERE IS NO UNILATERAL RESEND
... there is no acknowledgement anywhere on this path, so there is no 'lost' to detect and nothing a
retry could be driven from. A command that misses is the ORIGINATOR's problem, and its remedy is a
new frame -- which, being content-addressed, has to differ (see `IOTDATA_NODE_TLV_DISCRIMINATOR`)."*

The design is sound and the gap is at the other end. `grep -rl TLV_DISCRIMINATOR` over the whole
tree finds it in the library that DEFINES it, in the down-table comment that NAMES it as the remedy,
and in three unit tests. **Not in the gateway. Not in the control tool.**

### The evidence, and what it costs

`ctrl node boot` to a sleeping sensor builds a frame whose content is fixed, so its hash is fixed.
Then:

* **A RELAY REFUSES TO FORWARD IT** -- correctly, honouring the verdict (`app_process.h:217`,
  `if (iotdata_node_down_transmit(ev))`) -- for `IOTDATA_NODE_DOWN_TTL_MS_DEFAULT`, which is **a
  day**. So a sensor reachable only THROUGH a relay cannot be retried at all with identical content.
* **THE GATEWAY RE-TRANSMITS ANYWAY**, and that is the second half: it computes the verdict, logs
  it, and transmits regardless --

  ```c
  const iotdata_node_down_ev_t ev = iotdata_node_down_offer_topic(...);
  PRINTF_INFO("node: down -> %03X (%zu bytes, %s, %s)\n", ...);
  ok = st->tx(buf, (int)len);            /* unconditional */
  ```

  `iotdata_node_down_transmit(ev)` exists for precisely this decision and has **no caller in the
  gateway**. The relay is the counter-example and shows the intended shape.

So the operator's experience is that a repeated command works sometimes, depending on topology,
which is worse than either a clean yes or a clean no. The cost of the gateway's half is bounded --
one unnecessary transmit, since every relay refuses to forward a frame it already holds -- but it is
a contract not being kept, and **fixing it alone would make a repeated command silently do nothing,
everywhere**, which is more honest and less useful.

### The options

The shape that makes both right: honour the verdict in the gateway, AND have an originator that is
RE-sending add a DISCRIMINATOR TLV carrying anything that varies, so the frame is a new down by
construction. It belongs in the control tool and in the gateway's own `ctrl` path, not anywhere near
the hold table, which is behaving exactly as designed. **The second clause is done (2026-12-07);
the first is the one still waiting.** It changes what an operator's repeated click
means, from "no-op for a day" to "genuinely try again" -- almost certainly what they expect, but a
behaviour change either way. See also I.3: with no acknowledgement on this path, a retry is all the
operator has.

## I.9 No node has ever stated which TLV types it accepts, and the gate that reads it is dead

**Status: BUILT 2026-12-08.** Matt: *"i think we should build the producer for node receive types."*
`IOTDATA_NODE_RECEIVE_TYPES` is a u16 bitmask
in the RECEIVE advert -- *"bit N = I accept subject N"* -- and `iotdata_node_receive_build()` writes
it only `if (types != 0)`. **Every producer in the tree passes 0**: `receive_append()` (the advert)
and `build_receive()` (the report) both hard-code it. So `has_types` is false on every frame on the
air, and `iotdata_node_receive_accepts()` -- the gate at `down.h:751` that decides whether a held
frame is worth delivering -- returns true unconditionally, forever.

The codec is fine and tested, and since 2026-12-04 so is the predicate (the mask, the unstated case,
a stated zero, and the boundary at `TLV_TYPE_SYSTEM_MAX`). What is missing is a PRODUCER. It is
harmless today, and that is exactly why it wants deciding rather than leaving: the gate defaults
OPEN, so nothing is lost, but the moment a node states a narrower mask that predicate becomes the
thing that decides every delivery to it.

**THE PRODUCER IS `iotdata_node_receive_types()`, AND IT IS DERIVED FROM THE DISPATCH.** Not a
setting, not a declaration beside the dispatch -- it mirrors the TLV arm list in
`iotdata_node_on_frame()`, which is the only authority on what this node accepts: a type with an arm
is acted on, a type without one increments `stat_unknown`. REQUEST/CONTROL/CONFIG/SETTINGS
unconditional exactly as their arms are, CONTENT conditional on `cfg->content` exactly as its arm
is, DISCRIMINATOR set because its arm deliberately does NOT count unknown. Wired into both producers
that passed 0: the advert (`iotdata_node_receive_append`) and the report (`iotdata_node_build_receive`).

**WHY DERIVED AND NOT DECLARED:** a hand-kept mask is a second statement of the same fact, which is
the shape that produced I.10 four times. So `test_node_runtime.c` drives a frame of EVERY system
type through the real dispatch and asserts `stat_unknown` moves exactly when the bit is clear.
Mutation-proved, and the failure names both sides: *"DISAGREE on settings (0x09): the mask says not
accepted, the dispatch understood it"*. An arm added on one side only fails that test.

**THE DANGEROUS BIT, FOUND WHILE BUILDING IT.** The gate is
`accepts(rx, IOTDATA_NODE_DOWN_HELD_TYPE)` and that constant is **REQUEST**, because a held slot does
not record what is inside its frame. So a mask omitting REQUEST would not narrow delivery to a node
-- **it would stop all of it**. That is why those four bits are unconditional, and why the test
asserts REQUEST's bit on the ENCODED value a holder reads rather than on the producer's return.

**THE QUESTION THIS ENTRY ASKED -- "does a node ever narrow its types, and who sets the mask" -- is
answered NO ONE SETS IT.** Narrowing by hand was the wrong frame: the useful mask is not a policy an
operator writes but a FACT about the build, and the only bit that saves a holder real airtime is
CONTENT's on a node with no store. An operator-writable mask would also be a way to lock yourself
out of a node, for no gain.

**TWO THINGS FELL OUT.** A unit check asserted the ABSENCE -- *"`recv types` is an EMPTY report...
no node stores that mask (E2/U2)"* -- and failed, correctly; it now asserts the mask and its
REQUEST/CONTENT bits. And `IOTDATA_NODE_RECEIVE_BUILD_MAX`'s own comment had warned the advert
buffer *"cannot truncate TODAY only because that caller passes types=0"* -- today is that day, and
the sizing it was given at the time covers it.

**RECORDED, NOT FIXED: types 16..31 cannot be expressed.** The key is a u16 while
`iotdata_node_receive_accepts()` range-checks against `IOTDATA_TLV_TYPE_SYSTEM_MAX` (0x1F), so a
type above 15 reads as "not accepted" from any node that states a mask. Every system type today is
<= 0x0A; the next one added past 15 inherits this.

## I.10 A platform rule is not in force on the relay until somebody writes it there a second time

**Status: BUILT 2026-12-08 -- the seam exists, and it found a defect before it had ever failed a
build.** Matt chose the build-time assert. The relay is not an application on the platform; it is a
LAYER over it. `relay_node.h` has its own `node_report_paged`
-- its own builder dispatch, its own buffer pool, its own transmit -- and its own radio seam.

**The evidence is three separate findings that are all this one fact:**

| | |
|---|---|
| its own RECEIVE builder has no `receive_always`, so it reports a window it never keeps | I.7(d) |
| it honours `down_transmit`'s verdict where the gateway does not | I.8, as an asymmetry nobody chose |
| diagnostics records added to the platform's `node_report_paged` did not reach it at all | doc/node.md finding 35, instrumented twice for now |

Nothing makes the two agree, and the same gap has produced a surprise four times in one week. The
instrumentation is written in both places with a comment in each pointing at the other, which is the
best that can be done without a seam.

**WHAT WAS BUILT: `IOTDATA_NODE_LAYER_DUTIES`, an X-macro list of what a substituting layer owes,
and `IOTDATA_NODE_LAYER_DECLARE(n)` which static-asserts the count a layer says it has answered.**
Five duties: BUILD_TABLE, RECEIVE_WINDOW, DOWN_VERDICT, PAGED_REPORT, COUNTERS. The relay and the
gateway each answer all five in a comment beside their build table. Mutation-proved: adding a sixth
duty stops the relay compiling, and the assert's message says to read the list and either implement
the new duty or write down why it does not apply.

**IT DELIBERATELY DOES NOT CHECK THE ANSWERS.** "Honours the down verdict" is a semantic claim no
macro can verify, and a seam that pretended to verify it would be the third thing in that file that
reads as implemented and is not. What it enforces is that the question was ASKED -- and the moment
the LIST GROWS is exactly when the forgetting happens, because a rule added to the platform is
invisible to a layer that already compiles.

**TWO DEFECTS CAME OUT OF BUILDING IT, and the second is the better argument for the seam:**

**(1) `iotdata_node_build_missing()` COULD NOT FIND A HOLE.** Its guard read `if (!n->sched_build)`,
and `iotdata_node_build_entry()` returns NULL whenever there is no table -- so a layer WITH a table
never entered the loop and always scored 0 ("complete"), holes and all, while a node using the
platform's own switch scored "every type missing". Both answers were the opposite of the truth, and
the relay's `build_table_complete` test had asserted 0 against it since it was written. **The check
built to catch a forgotten hook was itself unable to fail** -- this entry's own shape, inside the
mechanism meant to prevent it. It now mirrors the dispatch, and a removed table entry fails the
test (mutation-proved).

**(2) THE GATEWAY HAD I.7(d) TOO.** That entry was filed against the relay. Answering the
RECEIVE_WINDOW duty for the SECOND substituting layer meant reading `iotdata_gateway_node.h`'s
receive builder -- same defect, same cause: a mains-powered Linux process reporting the window
SETTING as a duty cycle it keeps. Fixed at the same time. **The seam paid for itself by making
somebody enumerate, before it had ever failed a build**, which is an argument for writing the list
even where the assert cannot reach.

**AND THE ANSWERS DOCUMENT A REAL ASYMMETRY RATHER THAN HIDING IT.** The relay HONOURS
`down_transmit`'s duplicate verdict; the gateway AIRS ANYWAY, so an operator re-asking a question is
not silently dropped. Neither is wrong, nobody chose the pair, and that is I.8's open half -- now
written where both implementations can see it.

## I.11 A diagnostics dump writes to the store it is reading — **RESOLVED 2026-12-07**

**TWO HALVES, AND THE FIRST ONE ALONE CHANGED NOTHING MEASURABLE.** That is the part worth keeping:
the entry below had named one fix, it was the right fix, it was built and deployed — and the node
ran away exactly as before. The second half was only visible once the first was in.

**(1) A WALK IS BOUNDED BY WHAT WAS IN THE STORE WHEN IT WAS ASKED.** `iotdata_node_diagnostics_budget()`
snapshots the record count at the start of a walk; the walk spends it down and stops, so a dump
reads what was there when it was asked and none of the records it causes. Full reasoning at that
function in `iotdata_node_diagnostics.h`.

**(2) A FINISHED WALK RELEASES THE PAGING SLOT HOWEVER ITS LAST FRAME WENT.** `node_report_pump()`
said `if (ok && !more)`. Keeping the slot for a refused chunk is right while a report is
INCOMPLETE — the pacing said not now, the report is still owed, the next pass offers it again. For
a refused LAST chunk it is a different thing entirely: the walk was over, so `cursor` was back to
0, so the next pass did not retry a chunk — **it began a fresh report and walked the whole store
from the oldest record again.** And a dump writes, so the store it walked the second time was
bigger than the first. Each restart was longer than the one before it. With three quarters of frames
refused on a saturated queue (measured: 1140 of 1502), the last chunk nearly always was one. Reasoning at `node_report_pump`.

**THE ENTRY'S PREMISE ABOUT COST WAS WRONG, and it is why this looked expensive.** It said the fix
"needs the recorder to expose its write head (or a record budget) to the builder, which is a
cross-repo API addition rather than an edit". `blackbox_status().count` IS the record budget, and
all three backends already maintain it — appended, evicted, erased-on-wrap, recovered-at-boot.
**blackbox is unchanged by this fix.**

**WHERE THE BUDGET LIVES, and both answers are forced rather than chosen.** It rides the `diag`
HOOK and not a call from the builder, because `iotdata_node_runtime.h` includes nothing and must
not reach up into the recorder — the platform seam, and the same reason `IOTDATA_NODE_DIAG` is a
macro with a no-op fallback. And it rides in `iotdata_node_partial_t` beside `cursor`, because the
two move together **including backwards**: when a record is read and will not fit the frame, a
builder puts it back, and a budget kept anywhere else would have been spent on a record that was
never sent. One rewind, two fields, one place.

**AND ONE OF THE THREE BUILDERS NEVER PUT IT BACK.** All three layers build this report — the
platform runtime, `relay_node.h`, `iotdata_gateway_node.h`, which is I.10 — and the relay's and the
gateway's copies both kept a `prev` and rewound. The platform's did not: it broke out of the loop
with the cursor already past the record it could not pack, under a comment saying that record
"waits for the next request". It did not wait, it was **LOST, one per frame boundary, silently**,
on every sensor and the app template. Found by reading the three side by side. Measured by the new
test at a 72-byte frame: **6 of 12 records came out.** Fixed with the same `prev` rollback the
other two had.

**THE EVICTION HALF IS ANSWERED BY ENDING THE WALK, NOT BY RESYNCING.** The second problem the entry
names — a pool that evicts during a paged dump, leaving the cursor pointing into the middle of a
record that no longer exists — shows up as a store that runs out before the snapshot does. The walk
ends there and the console dump says `short: the store lost records while it was read`. A resync
would silently skip whatever the eviction took, and a dump quietly missing its oldest records is
worse than a dump that stops.

**WHAT IS DELIBERATELY UNCHANGED: a pull is still a WALK and not a drain.** The records a bounded
dump declines are not lost — nothing removes them — so the next dump reads them from the oldest, as
it always did. That is what makes bounding safe rather than merely terminating, and it is asserted.

**PINNED, and the host is where this can be pinned at all** — a bench cannot manufacture a negative
margin on demand, so for three days the only evidence was a ratio measured after the fact:
- `test_node_diagnostics_instrument.c` / `test_dump_is_bounded_by_what_was_there` supplies a
  NEGATIVE margin on purpose — eight records written per page against the five a page reads — and
  asserts both that the dump ends and that it carries **not one** of the records written after it
  began. Without the bound: 24 pages carrying 122 records where 12 existed, against its guard.
- `test_node_diagnostics_instrument.c` / `test_a_record_that_does_not_fit_is_put_back`: twelve in,
  twelve out across however many frames it takes. Without the rollback: 6 of 12.
- `test_node.c` / `test_a_finished_walk_releases_the_slot` (relay, +7 checks) drives the slot with a
  transmit queue that goes full part way through, and asserts `paged_subject` comes back to
  `NODE_PAGED_IDLE`. Without it, the loop runs to its guard. **This is the assertion that would
  have caught half (2) before the bench did.**

**BENCH PROOF (relay f1b, 2026-12-07), and the before and after are the same hardware and the same
verb.** Before: `report diagnostics` against an **858**-record store took `reports` 138 -> 1448 and
the store 858 -> 3605 in eighty-five seconds, still climbing, and did not stop until the node was
rebooted. After, against a store **ten times bigger**:

| | reports | failed | store |
|---|---|---|---|
| T0 (trigger) | 62 | 0 | **8055** |
| T+55s | 550 | 367 | 9097 |
| T+110s | 1057 | 753 | 10149 |
| T+165s | 1564 | 1140 | 11161 |
| T+220s | **1564** | **1140** | 11168 |
| T+275s | **1564** | **1140** | 11177 |
| T+330s | **1564** | **1140** | 11189 |
| T+385s | **1564** | **1140** | 11198 |
| T+440s | **1564** | **1140** | 11207 |

**It ended.** 1502 report attempts read an 8055-record snapshot in about three minutes and then
stopped dead -- `reports` and `reports_failed` identical across **five** consecutive samples
spanning four and a half minutes, with the store growing by 7, 9, 12, 9 and 9 records across them,
which is this bench's ordinary idle recording rate and nothing else. `inserted` tells the same story
from the other side: 274 at the trigger, 3380 by T+165s, and then 3387 / 3396 / 3408 / 3417 / 3426 --
the dump stopped contributing at the same moment `reports` did. Growth was
LINEAR throughout, +~500 attempts per sample, which is what a bounded walk being spent down looks
like. (The pre-fix case was only ever sampled over two windows -- +406 attempts in 45s then +379 in
40s -- so what was MEASURED there is that it did not stop, not that it accelerated. The mechanism
says each restart walks a bigger store than the last, so it should; that is an inference and is
written here as one.)

**WHAT THIS DOES NOT FIX, and it is the next thing to look at:** the pump builds a frame every pass
regardless of whether the transmit queue can take one, so on a long report 76% of the builds
are refused — and a refused build still reads its records and writes its two. A dump therefore
costs about one record written per two or three read -- 3106 written to read 8055 above, with **76%
of the builds refused** -- where a paced one would cost a fraction of that. The walk terminates
either way; it is a cost question, not a correctness one, and it is not this entry's.

## I.12 Does a flash-backed store recover the pool a panic left behind? — **CLOSED 2026-12-08 ON SILICON: YES for a panic, NO for a brownout**

**THE HARDWARE CONFIRMATION, AND WHAT IT TOOK.** `diag panic` -- a deliberate-crash console verb
under the recorder, shown in the usage rather than hidden, because this is diagnostics control on a
node whose console can already reset it. It does NOT flush on the way out: that is the entire point,
since flushing would persist the records and prove nothing.

**THE FIRST TWO TRIALS SETTLED NOTHING, AND THE REASON IS WORTH MORE THAN THE RESULT.** Panic, read
`diag stat`, compare -- and every observable was confounded:

  - `count` is RECOMPUTED at init (`blackbox__flash_recover` scans the partition) rather than
    carried forward, so a delta across a reboot is not like-for-like. `3997 -> 4014 -> 3923` was
    that recount plus a sector eviction, not evidence of anything.
  - the fresh-pool branch counts NO corruption, so `corruptions=0` says nothing about adoption --
    a cold boot and an adopted pool both read zero.
  - `bytes` grew by 878 against 875 staged, which looks decisive and is not: the new boot's own
    records flush into the same number.

An adopted pool of 875 bytes and a reset pool refilled by the new boot's records both land at ~41%.
**Two panics produced numbers consistent with BOTH answers.**

**SO THE FIX WAS THE INSTRUMENT, NOT MORE DATA** (P.11, again): the only moment the answer exists is
inside blackbox's adopt branch, and nothing was recording it. `blackbox_status_t` now carries
`adopted` / `adopted_bytes`, set where the canaries are checked, printed in the storage group and
ONLY when non-zero -- a cold boot adopts nothing, and `adopted=0` on every line would bury the one
reading that matters among identical zeros.

**VALIDATED AGAINST BOTH KNOWN INPUTS BEFORE IT WENT NEAR THE HARDWARE**, which is what makes the
field a measurement rather than a decoration: the host panic case asserts `adopted == 4` (the staged
window exactly -- not the 10 total, because the six already in flash were never in the pool to be
taken up) and the brownout case asserts `adopted == 0`. A field that is non-zero after a panic
proves nothing unless it reads zero when the pool really was lost.

**THEN ONE READ CLOSED IT.** Pre-panic pool 37% of 2036 bytes = 753b staged; after the crash and
reboot: **`adopted=16rec/782b`**. The staged window came back almost byte-for-byte (the extra ~29b
is the records the relay recorded between the stat read and the crash). A second trial at 1% staged
returned `adopted=2rec/56b` -- small because little was staged, which is the instrument tracking the
condition rather than a constant.

**AND AN INCIDENTAL FINDING: the RTC pool survives a firmware FLASH too.** The baseline read right
after a deploy showed `adopted=9rec/556b`, so a flash-induced reset preserves the pool exactly as a
panic does. Worth knowing when reading a node's store after an update -- records from before the
flash are in there.

**THE FIELD OUTLIVES THE QUESTION.** Any node that comes back from a crash now states whether its
staged records came with it, in one read, forever.

**And the question did NOT need the deliberate-panic firmware it was parked for.** It was filed
2026-12-04 (doc/node.md finding 44) as "the one with the most consequence", with the note that
settling it *"needs a way to panic deliberately, which is a test-only firmware addition and
therefore a decision in itself"*. That was wrong, and the reason is worth more than the answer:

> **THE EXISTING RECOVERY TEST SIMULATES THE WRONG EVENT.** It does `memset(pool, 0, ...)` before
> re-init, which is a POWER CYCLE -- RAM gone, canaries garbage, init correctly starts fresh. **A
> panic is the opposite case**: the pool is `RTC_NOINIT_ATTR`, the CPU resets, and RTC RAM survives
> with its guard canaries intact and its unflushed records still in it. Nothing had ever exercised
> that, on host or hardware. The distinction was testable with the partition mock all along; what
> was missing was noticing that `memset` is a brownout, not a panic.

**THE ANSWER, both halves, asserted in `test/test_blackbox_flash.c`:**

    6 flushed + 4 staged, deinit WITHOUT clearing the pool, re-init   -> count=10, all 10 READABLE
                                                                         and in order  (a PANIC)
    4 more staged, deinit, memset the pool, re-init                   -> count=10, the 4 are gone
                                                                         (a BROWNOUT)

**SO THE ENTRY'S OWN PREMISE WAS WRONG AND THE MODULE'S DOCUMENTATION WAS RIGHT.** This entry said
*"a panic or a brownout loses up to 60 seconds of records -- including the records describing the
panic, which is the entire purpose of the subject"*. The panic half is false: adoption is
backend-agnostic (`blackbox_init` runs `blackbox__flash_recover` first and then adds
`blackbox__pool_lines` to the count either way), and the flash `blackbox_pull` flushes staged records
at the start of a walk, so adopted records are readable and not merely counted. The module's claim
that level 1 *"survives deep sleep and a watchdog or panic reset"* holds.

**WHAT THE ORIGINAL MEASUREMENT PROBABLY WAS.** "The count after a restart came back as only the
records that had been FLUSHED" is exactly what a clean restart or a power cycle produces, and
finding 43's fix (a shutdown handler that flushes on every ordinary restart path) then hid the
distinction. A panic was never the event measured.

**WHAT REMAINS, and it is much smaller than the entry claimed.** Two things, neither urgent:
1. **The brownout window — BUILT 2026-12-08 (Matt chose write-through for CRITICAL records only).**
   A record TYPE now declares `critical` beside its tag, and a critical insert is persisted at once
   whatever the handle's flush policy says. **Per type and not per call**, because the code writing
   a record about an event that may be taking the node down is in no position to remember a
   different function -- the same reason the filter keys on tags rather than on callers.
   **`LC` (lifecycle) and `PWE` (power event) are the two marked;** FRX/FTX are the highest-volume
   types there are and stay batched, and all twelve declaration sites now state their choice
   explicitly because adding the field makes `-Werror=missing-field-initializers` demand it.

   **AND THE PROPERTY IS BETTER THAN "the critical record survives": `blackbox_flush` drains the
   WHOLE staged pool, so a critical record CHECKPOINTS everything staged before it.** The first
   test written here expected `count == 1` and the code returned 2 -- the code was right. That makes
   a critical type the place for a record that MARKS an event rather than merely describes one:
   everything the node had to say up to that moment becomes durable with it. Asserted both ways
   (0 of 1 without, 2 of 2 with) and mutation-verified.
2. **The host proves the LOGIC, not the silicon.** That `RTC_NOINIT` survives a panic on the
   esp32-c3 is documented ESP-IDF behaviour and the module asserts it, but it has not been seen on
   this hardware. A deliberate-panic firmware would settle it -- and that is now a small
   confirmation of a proved mechanism rather than the only way to answer the question.

## I.13 A station in a diagnostic record is decimal while everything else in the project is hex — **RESOLVED 2026-12-07**

**A station in a record is written `0x%03X`.** `0xF1B`, not `3867`. ND, FRX and FTX; the C
decoders read it back with `strtol(base 0)`; `csv2json` keeps a `0x…` column verbatim instead of
turning it into a number. Full reasoning at `_IOTDATA_NODE_BB_STATION` in
`iotdata_node_diagnostics.h`, which is where somebody about to make it decimal again will be
standing.

**THE DECISION INSIDE THE DECISION IS THE `0x`, which no log line in this project has.** Bare `F1B`
would have matched the logs exactly and was the obvious answer; it was rejected for three reasons,
each of which cost nothing to have:

- **It makes the change retroactive.** A record is read by things that hold no schema, and `001`
  reads identically in both bases -- so a reader told "this column is hex" misreads every record
  stored *before* the change, silently: `3867` becomes 0x3867, a station that cannot exist, out of
  a record that was never wrong. The prefix lets one decoder read both spellings, so a store
  spanning a firmware upgrade stays correct. The relay on the bench was carrying **5110 such
  records** at the moment of the change, which is how concrete this was.
- **It is the form `iotdata_node_control_station()` already accepts.** A station copied out of a
  dump and pasted into a command now reaches the node it was read from. That function's own comment
  documents the opposite case: `57d` typed back from a log parsed as decimal 57 and addressed
  somebody else without a word of complaint.
- **No reader needs telling.** `csv2json`'s `Number("0xF1B")` is 3867 with no edit at all; the edit
  it did get only keeps the spelling in the JSON a person reads. A per-field schema annotation --
  the thing this entry expected to need -- turned out to be avoidable entirely, because the value
  declares its own base.

**SEQUENCE, LEN AND THE REST STAY DECIMAL**, and the line is not style: a sequence is counted and
compared, a length is measured, a result is an index into a names table. A station is *named*. Only
the named thing changed base. `subject` was considered and left alone -- it is a TLV type, read
against a names table rather than against a log line, and widening the change would have widened
nothing but the diff.

**WHAT CAUGHT IT AND WHAT NOW PINS IT.** Caught by the DIAGNOSTICS system suite's first run, which
grepped for the hex station, found nothing, and reported that the recorded frames "may be other
traffic on the bench" while the gateway's own frame sat in the evidence file -- then worked around
it by converting. It greps for the hex again now. **A ROUND TRIP COULD NEVER HAVE FOUND THIS**: an
encoder and a decoder that agree on a wrong base pass every round-trip assertion there is, and
`test_node_diagnostics_records.c` had eleven record types' worth of them. So the new assertions are
on the LINE (`test_station_is_hex`: the spelling, the field beside it still decimal, station 0 as
`0x000`, and a legacy decimal record still decoding) and the JS reader got its first assertions ever
(`blackbox/test/csv2json_test.js`) -- it had a `make` target that printed its output and nothing
that read it, which is the other half of how a base nothing else used survived in there.

## I.14 `blackbox_filter_clear()` turns filtering off as well as emptying the list — **RESOLVED 2026-12-07**

**`clear` empties the LIST and leaves the MODE.** A caller that wants filtering off says
`_mode(OFF)`, which the console already offers beside it. The old behaviour made the obvious
swap-one-filter-for-another — `mode(INCLUDE)`, `clear`, `add` — record EVERYTHING, which fails in
the direction that fills the ring and is I.11's dump margin going to zero by a second route.

**One new state came with it and is decided the fail-safe way:** a mode set over an EMPTY list
records everything rather than nothing. Read arithmetically `INCLUDE` with nothing listed means
*record none of it*, which would stop the recorder dead — and a flight recorder that stops silently
is the one failure you discover when you need the records. It is also the state the swap sequence
passes THROUGH. This keeps `clear`'s observable behaviour exactly what it was, so the change is a
pure fix rather than a fix carrying a new way to lose data.

Pinned in `blackbox/test/test_blackbox.c` (the mode survives, an empty list records, the first tag
bites) and in `test_node_diagnostics_records.c` (the swap keeps the frame and turns the ND away;
pre-fix both went in). Full reasoning at `blackbox_filter_clear` and `blackbox__filter_pass`.

---

## I.15 A station filter does not persist, and is not part of SETTINGS — **RESOLVED 2026-12-06**

The filter policy is SETTINGS key `FILTER` (0x03), persisted in the settings state block (version
4 -> 5), each row addressed by an index whose top bit is the manual/auto split. `FILTERS_UPDATE` and
`FILTERS_CLEAR` are retired: a write is not a verb. See `NOTES_NODE.md` §2b "The filter policy".
Accepted consequence: `reset defaults` now clears operator policy, as it clears the station's
schedule — and see I.19, which makes that scope real.

**IT DOES NOT RESOLVE I.14, AND THIS ENTRY CLAIMED IT DID UNTIL 2026-12-07.** The two are different
filters in different modules: this one is the node's STATION filter (`filter_*`, in
`iotdata_node_stations.h`); I.14 is the recorder's TAG filter (`blackbox_filter_*`, in the
`iotdata-depend/blackbox` submodule). Nothing done here touched a line of blackbox. The word
*filter* doing duty for both is the whole of how it happened. Kept in this tombstone because a false
resolved-by cross-reference is read once and makes a live defect invisible — strictly worse than no
cross-reference at all.

---

## I.16 Two families, one prefix: `IOTDATA_NODE_DIAG_*` is both a macro and a wire value -- **RESOLVED 2026-12-08**

**THE SECOND OPTION, WHICH IS THE ONE THIS ENTRY PREFERRED.** `IOTDATA_NODE_DIAG_BLACKBOX` is
`IOTDATA_NODE_DIAGNOSTICS_TYPE_BLACKBOX`: the family is named after the KEY it rides with
(`IOTDATA_NODE_DIAGNOSTICS_TYPE`), so the two cannot drift apart, and `grep
IOTDATA_NODE_DIAGNOSTICS_TYPE` now returns the key together with every value it can take -- which is
the question a reader of the wire actually has. `IOTDATA_NODE_DIAG_*` is now exactly the platform's
five instrumentation macros and nothing else.

**FIVE REFERENCES IN FIVE FILES ACROSS FOUR REPOS**, which is the whole cost: the definition
(`iotdata-library/iotdata_node.h`), three `iotdata_kvr_add_u8` call sites (platform runtime, the
gateway's node, the relay's node), and the platform's own adjacency comment, which said "worth a
second thought before that happens" and is now a note that it was had. `iotdata_node.h` is
hand-written -- only `iotdata_fields*.h` are generated -- so this is an ordinary edit and
`generate-check` is unaffected.

**DONE BEFORE THE DEADLINE COMMIT AND THAT WAS THE POINT.** This entry set the deadline as the day
somebody adds `IOTDATA_NODE_DIAG_FILE` from the wire spec, in a different repo, and finds it landing
in the middle of five unrelated macros. Renaming one member costs five lines; renaming it while also
adding a second member, in someone else's change, costs an argument about scope. Nothing on the air
moved: the value is still `0x00` on the same key.

**Status when filed: OPEN, tracked rather than fixed** (doc/node.md finding 36, 2026-12-03). The five
instrumentation macros -- `IOTDATA_NODE_DIAG`, `_DIAG_SCHEDULE`, `_DIAG_CONSOLE`, `_DIAG_SETTINGS`,
`_DIAG_TEXT` -- took that prefix when `IOTDATA_NODE_TRACE*` was renamed, and
`iotdata-library/iotdata_node.h` already documents `IOTDATA_NODE_DIAG_*` as the DIAGNOSTICS TLV's
type space: *"u8, IOTDATA_NODE_DIAG_* -- what DATA holds"*, with `IOTDATA_NODE_DIAG_BLACKBOX = 0x00`
its only member.

**Nothing is broken and nothing is ambiguous today.** The macros are function-like and the wire
constant is a value, so no call site can be read two ways and no build can resolve one as the other.
The cost is to a reader and to a sweep: `grep IOTDATA_NODE_DIAG_` returns two unrelated things, and
it crosses the namespace line -- a bare `iotdata_*` name is the library's, `iotdata_node_*` is ours,
and this is an OURS macro sitting inside a THEIRS value family.

**What makes it real is the second wire value.** The type space exists because the DIAGNOSTICS TLV
was designed to carry more than blackbox CSV -- a file, a coredump, a counter block -- and the day
`IOTDATA_NODE_DIAG_FILE` is added it lands in the middle of the macros, in a different repo, by
somebody reading the wire spec. **So the deadline is that commit, not this week.**

**Three ways out:** suffix the macros into their own space (`IOTDATA_NODE_DIAG_RECORD*`); give the
wire values a space of their own (`IOTDATA_NODE_DIAGNOSTICS_TYPE_*`, which matches the key they ride
with); or accept the overlap deliberately and say so at both definitions. The second is the one to
prefer -- the wire family has a single member and a name already inconsistent with its own key -- but
it is a cross-repo rename of a protocol constant. Recorded at both definitions in the meantime.

## I.17 The platform's own module rows live in CONFIG, which is the application's type

**Status: OPEN, and deliberately deferred** (raised 2026-12-04, scoped 2026-12-06 during the
REQUEST/SETTINGS refactor). Matt, on being shown the count: *"i'm still a bit uncomfortable with now
polluting config with node specific stuff (ddup, mesh, bbox, etc), but i'll live with it for now and
think about it a bit more. i suspect i will move it to settings at some point, in the same way that
diagnostic controls and mesh and other controls should also move to request, but I don't want to do
that bigger blast radius yet. it requires some more thoughtful design to be honest."*

**The facts.** CONFIG is documented as *"what the DEVICE is set to: the application's own settable
parameters"*, and NOTES_NODE §2b1 says what unites it is that it configures **the thing the device is
for**. Eighty-two of the rows in the tree are not that. They are platform MODULE parameters, offered
as X-macro blocks an application splices in:

| block | rows | what it configures |
|---|---|---|
| mesh | 28 | beacon cadence, TTLs, forward jitter, the ack engine |
| lora (E22) | 9 | channel, power, packet rate, LBT |
| cart | 8 | the availability window |
| ddup | 7 | peers, hold, delay |
| mqtt | 7 | broker URL, client id, reconnect backoff |
| blackbox | 6 | the recorder's bounds and file generations |
| battery | 5 | capacity, charge thresholds |
| stat | 5 | display and publish cadences |
| content | 4 | whether content and OTA are accepted |
| down | 3 | the downstream hold TTLs |

Apply §2b1's own test and most of them are SETTINGS material: a broker URL and a beacon interval
configure the protocol's own behaviour, not what the device is for. A battery capacity and a display
cadence arguably are the device's. **The line is real but it is not clean, and that is the design
thought this entry is waiting for.**

**Why it was not done with the 8-bit record (2026-12-06).** The refactor that made a row id a kvr key
had to decide where these rows sit, and moving them would have meant: a SETTINGS key per subsystem
carrying a sub-kvr, the gateway's fused text config file reopened, and the validate/notify machinery
(which is CONFIG's, and good) either duplicated or reached across. That is a far larger change than
the encoding, and bundling them would have made both unreviewable.

**What was done instead, and it is not nothing.** The row id space now halves at the top bit like
every other space in this protocol: `0x00..0x7F` holds the offered blocks by CONVENTION, `0x80..0xFF`
is the device's own and is never claimed. So an application's rows cannot collide with a block it
later adopts -- which was a live hazard, not a hypothetical: the relay's own five rows sat at
`0x001..0x005` and the build-time uniqueness guard refused them the moment the `down` block landed on
`0x00..0x02`. **The split is what makes the eventual move safe rather than another renumber.**

**The decision:** whether these blocks become SETTINGS entries keyed by subsystem; and if so, what
happens to the per-row validate/notify hooks, which are CONFIG's best feature and have no equivalent
in SETTINGS. Until then CONFIG carries both, and the convention above is what keeps them apart.

**DESIGN AGREED (Matt, 2026-12-06), AND IT ANSWERS THE HOOK QUESTION.** The structure is three
levels: a SETTINGS TLV key per **class**, a sub key per **form**, and the row itself below that.

| class | forms today | from |
|---|---|---|
| `node` | `down`, the station, the report rules, the filter policy | `down` block + today's SETTINGS |
| `mesh` | the private engine | `mesh` block |
| `diag` | `bbox`, and the capture policy (`cats`, retention) | `bbox` block + the console-only filter |
| `powr` | `batt` | `battery` block |
| `gate` | `mqtt`, `ddup` | `mqtt` + `ddup` blocks |
| `radi` | `lora-e22` | the E22 block |
| `stor` | `content` | `content` block |

A class is **always present even when its form differs** -- that is what makes it a class: *"yes we
have diag, and currently that's bbox. yes we have radio, and currently that's lora/e22."* Anything
application-specific (`cart`) is NOT in this list and stays in CONFIG: *"we provide it as an optional
extra in the node platform, but it's not a mandatory part of it, therefore it's not in the
request/settings."* **A form names the concrete realisation, whatever kind of thing that is** -- a
part (`lora-e22`), a protocol (`mqtt`), or a destination (`diag/slog`, `diag/file`). No abstraction
over the forms is attempted, and that is deliberate: *"I don't want to try and figure out an abstract
form that can work for all types, but rather just acknowledge that each type is whatever-it-is within
itself."*

**THE HOOKS SURVIVE BECAUSE THE LEAF IS STILL A CONFIG ROW.** This entry's open question was what
happens to the per-row validate/notify machinery. The answer is that nothing happens to it: the leaf
level keeps the X-macro row -- type, min, max, default, flags, validator, notify, help -- and only its
ADDRESS changes, from a hand-allocated flat id to `class/form/row`. Generic typed format and parse,
bounds, string slots and pinning come with it. The alternative, a hand-written arm per key in each
direction the way SETTINGS does `station` and `filter` today, is how the missing-keydef bug of
2026-12-06 would be written eighty more times.

**AND IT REMOVES THE GLOBAL NUMBERING.** The ten blocks already occupy contiguous id ranges by
convention (`down` 0x01.., `mesh` ..0x33, `mqtt` 0x3D.., `ddup` 0x45.., `bbox` ..0x4D, `stat` 0x53..,
`cart` 0x5E.., `batt` 0x63.., `content` 0x6B..), so the nesting makes explicit what the layout already
implies -- and each form's rows then start at zero again, so adding one stops being an allocation
against every other block.

**Open points carried into the implementation.** (a) `stat`'s five rows are the gateway's own display
and publish cadences and have no obvious class -- `gate/stat` or stay in CONFIG. (b) `mesh` is 29 flat
rows and needs a form name, or subdividing. (c) A class's whole subtree must fit a kvr value, so
255 bytes, and the tree as a whole exceeds a radio frame -- a read must narrow, which means the
selection grammar takes a path. (d) Multiple instances of one form (two brokers) address by index;
see I.17's successor note below.

**BLOB IS A ROW TYPE NOW (2026-12-07), AND ITS TEXT SETTER IS THE ONE THING STILL MISSING.**
`report` and `filter` are lists of fixed-size records rather than scalars, so lifting them needed a
row type with no width. `IOTDATA_NODE_CONFIG_TYPE_BLOB` had been defined and refused since the
8-bit record landed, with the note *"the same storage question with no caller to answer it"* -- and
the answer turned out to be that there was no question: a BLOB is a STRING whose bytes nobody
promised were printable, so it takes the same fixed slot, the same length-as-bounds rule, the same
borrow at decode and copy at commit. One predicate (`type_is_sized`) now covers both at every
storage site, and the two sites that are about TEXT still name STRING, so a reader can tell which
kind of site they are in. A blob's default is always EMPTY, because strlen cannot measure bytes that
may hold a zero and an empty list is what every caller wants anyway.

Its text form is HEX, which is this protocol's standing answer for bytes it cannot name, and a
clamped hex dump ends in `..` because a cut one is a different value rather than a shortened one.

**What is NOT done: setting a blob FROM text.** Every other type parses by borrowing the caller's
string -- a staged string points at argv and the commit copies it -- but a blob's text is hex, so
its bytes do not exist until something decodes them, and whatever holds them must live until the
commit. The candidates (a static scratch, an arena on the update, decoding in place over the
caller's buffer) differ in whether TWO blob rows can be written in one transaction, which matters
now that a kvr is the transaction unit. That is a question the first caller answers, which is the
console -- the same reason BLOB's storage waited for its own caller rather than being guessed at.

**SO THE ORDER IS CONSTRAINED: no row may be lifted to BLOB until the text setter exists**, or
`filter` loses the console and gateway write path it has today. Over the air is unaffected --
`value_decode` borrows the frame's bytes, which is the ordinary path.

**MULTIPLE INSTANCES OF ONE FORM.** Matt: *"each configurable for an mqtt needs an id/index ... other
than have gate/mqtt[0], gate/mqtt[1] ... ? (where they are just different 8 bit keys)."* Both were
considered and the key is the right place, not the value: an index inside each leaf value repeats
itself on all eight of that broker's rows and leaves a reader unable to tell an indexed leaf from a
plain one. VARIANT already does this at the key -- `[flavour:3][variant:4]` with index 15 the wildcard
and `__iotdata_node_tlv_key_canon()` masking it off so ONE keydef row serves every index -- so the
form key packs `[form][instance]` by that precedent, with a wildcard instance meaning all of them.
Sixteen forms and sixteen instances per class is beyond any real gateway; a two-byte form key with
the instance always present is the escape if it ever is not.

## I.18 The cart window is a RECORDER action, and it is not the recorder

**Status: FIXED 2026-12-08, and the answer was none of the three candidates below.**
`IOTDATA_NODE_ACTION_DIAG_CART_ENABLE` opened and closed a node's AVAILABILITY WINDOW -- the side Pi
and modem a relay switches 5V to. It arrived as diagnostic instrumentation and so was numbered with
the blackbox's verbs, and when every verb moved off the report types onto subsystems it travelled
with them: it is now action 0x03 of **RECORDER** (0x42), whose other three verbs are the blackbox's
enable, clear and dump.

**Nothing is broken.** It dispatches correctly and the relay services it. The objection is only that
the subject is a lie: you do not enable the cart window on the recorder, and the next person adding a
recorder verb will number it 0x04 next to something that has nothing to do with recording.

**The decision was:** NODE; a CART subsystem of its own (0x44); or a PROPRIETARY subject at 0x80+.
Matt chose the proprietary route -- *"it needs to move from diag to just be cart"* -- and reading the
resolver properly showed this protocol had **already specified** where an application verb goes, so
no new subject number was spent at all.

**IT IS AN APPLICATION CONTROL KEY, WHICH IS WHAT `_APP` HAS ALWAYS MEANT.** From
`iotdata_node_control.h`: *"`_APP` IS THE APPLICATION'S, and it is the only thing in CONTROL now. Its
key is the app's own and the platform never looks inside its value."* The control tool says the same
from the other end: *"a key is 0..255 and is the APPLICATION's, not the platform's: what it means
comes from the device."* So the cart is now **`RELAY_CONTROL_CART 0x01`**, the relay's second
application key beside `measure` -- not a subject, not an action, and not in the library at all.

**THE REAL DEFECT WAS THE NAME, NOT THE NUMBER.** `diag-cart-enable` and `diag-cart-disable` sat in
the PLATFORM's command table, which is the protocol's vocabulary -- platform NAMES for a verb the
platform does not implement. Renumbering would have left that intact. Both rows are gone, and
**RECORDER's action 0x03 is free** for a recorder verb, which was this entry's stated complaint.

**WHAT MOVED:** the action define is deleted from `iotdata_node.h` (0x03 freed); the two rows are
out of the platform table; the relay declares the key, advertises it in `s_app_control_keys[]`,
handles it in `relay_control_app` (the RECORDER arm went back to one line), and drops it from the
subsystem action-pair advert; `relay_action_diag_cart` is `relay_action_cart`.

**AND IT GAINED A CONSOLE VERB, which is the half Matt asked for:** `cart open|close` on the relay's
own console, *through the same handler the air uses* -- it builds the one-byte value and calls
`relay_control_app`, so a refusal reads identically either way and there is no second implementation
of the window to drift. It prints the RESULT rather than assuming it, which matters for the one verb
whose original sin was that a refusal could not be told from a missing feature. Registering an
`_APP` name is what makes a word resolvable in the device's own binary -- *"It makes the WORD
resolvable in this binary -- nothing more"* -- and that device is the only place it can be.

**THE COST, SAID PLAINLY: over the air this is now `ctrl-send 0x01=01` rather than a named verb,**
and the JS table's own comment named why that stings -- with `CART_INTERVAL_MIN=0` there is no
periodic window, so this is the ONLY way the rail comes up and the one command a remote site depends
on. That operational note moved into `ctrl-send`'s help, where the operator now looks. A named route
over the air would require the name to live in the platform's table, which is exactly the thing that
was wrong; the alternative is a gateway-side alias, which is a decision and not a fix.

## I.19 `NODE/RESET` is declared, advertised, and implemented nowhere — **BUILT 2026-12-07**

Advertised in the one shared `node_actions[]` since the NODE subsystem existed, and implemented on
no layer: a manager reading a node's inventory was told it could be reset, and the frame asking was
counted as a command and did nothing. The three reserved decisions, now made:

1. **The identity token is the node's own station id** (u16, first in the args) — the one fact a
   BROADCAST cannot carry, which is its whole job, since `addressed_to()` admits a broadcast as
   readily as a directed frame. Not a secret and not pretending to be one: it guards against
   BREADTH and ACCIDENT, never an attacker. A node with no station of its own refuses.
2. **The station id survives both scopes**, narrowing "wipe everything" deliberately: losing it
   costs a site visit, and a command sent from a warm room must not create a job that needs a van.
   `DEFAULTS` is settings + config; `FACTORY` adds whatever the application owns (on the relay, its
   content store and its recorder), through the `reset(scope)` hook.
3. **It always reboots and nothing goes out first**, reusing CONFIG's deferred `FLAG_REBOOT` flag,
   so every subsystem is re-initialised from the defaulted values instead of running on what it read
   at startup — I.27's one-row disagreement, avoided across the whole node.

**The app hook runs AFTER the platform's clears** (Matt, 2026-12-06), on an already-defaulted node;
`config_reset()` is its own seam beside `config_apply` because the table is a compile-time X-macro
and the datastore is the application's.

**AND THE POLICY IS WRITTEN AS FREE FUNCTIONS, which is this entry's other outcome.** Three layers
service NODE verbs — the platform runtime, `relay_node.h`, `iotdata_gateway_node.h` — each with its
own state struct, so a method on `iotdata_node_t` would have made this **I.10's sixth instance**.
`iotdata_node_reset_check()` is pure and `iotdata_node_reset_apply()` takes the plain handles all
three already have: a layer supplies its plumbing and *cannot* supply its own policy. That is the
shape I.10 names as its fix and the first thing built to it — worth copying, and worth measuring
I.10 against.

Proved on relay f1b: a token of `0x57D` sent to `0xF1B` gave `rx=1 commands=0 refused=1` and no
reboot; `node-reset-factory 0xF1B` put config row `0x83` back from 3600 to its 1800 default, the
`diagnostics` settings rule from `on-period 99m` back to `never`, the recorder from 13989 records to
19, left the station answering on `from/F1B`, and rebooted (`reset=software`). The refusal is
readable at all only because of I.26's cheap half, done the same day. Thirteen assertions in
`test_node_runtime.c`; the token check and the station-survives claim both verified by mutation.

Full reasoning at `iotdata_node_reset_check` / `_apply` in `iotdata_node_runtime.h`.

---

## I.20 `iotdata_node_control_init()` has no production caller — **RESOLVED 2026-12-07: kept and documented**

A device *should* be able to name its own verb, so the hook is right and the gap was that nothing
documented it. What the documentation had to say is also what explains the absence of callers, and it
is not "nobody needed one" — **a name must be known by whoever TYPES it, and that is three
registrations**: the device (so its own console resolves the word), the GATEWAY's C resolver (the
same table in a binary with no business knowing one device's private keys), and the control tool's
separate JS table (which `control/ make check` guards and cannot invent an entry for a word it has
never heard of).

So `ctrl-send <key>=<hex>` is the road every application command takes and should keep taking: a key
and some bytes need no vocabulary anywhere. The NAME earns its three registrations only for a verb
an operator types often enough to resent spelling in hex.

**One thing the reading turned up:** `_REQ` and `_CMD` are `#undef`'d after the built-in table and
`_APP` is not — which looks like an oversight and is load-bearing, since `_APP(key)` is how an
application spells its own entry. It had no user at all, so a tidy-up folding three macros into one
block would have removed the only documented way to name an application verb with nothing failing.
`test_node_control.c` now registers an `_APP`-spelled entry, so the recipe is compiled and the macro
has a guard.

Full reasoning at `iotdata_node_control_init()` and this file's banner in `iotdata_node_control.h`.

---

## I.21 A report is sized to the PROTOCOL's packet maximum, not the RADIO's

**Status: RESOLVED, built and verified on hardware 2026-12-07** -- but see the correction below,
because this entry claimed a symptom that was not its own.

**WHAT WAS WRONG AND IS NOW FIXED:** a report was built to the BUFFER's ~256 bytes and refused by a
driver that accepts 240. Measured on relay f1b before and after, same backlog, same console line:

```
diag: diagnostics report, 243 byte(s)     <- before, and `lora_write: invalid length 248 (> 240)`
diag: diagnostics report, 233 byte(s)     <- after
```

**THE NON-CONVERGENCE IS NOT THIS ISSUE, AND IT SURVIVED THE FIX.** This entry said *"AND IT DOES
NOT CONVERGE, which is what makes this more than a dropped frame"* and attributed the `reports=6464
reports_failed=4780` episode to the oversize frame. That was wrong, and the fix is what proved it:
with every frame correctly sized at 233 bytes, a single `report diagnostics` against a 946-record
backlog still ran away -- `reports` 458 -> 880 and `reports_failed` 341 -> 663 in forty-five
seconds, with the recorder growing 2055 -> 2931 records in the same window. **That is I.11** (a
dump writes to the store it reads, so whether it ends is arithmetic), and it is still open. The
2026-12-06 episode was the two compounding, and so was `node.request/every_advertised_subject_answers`
failing its last six subjects.

So this entry no longer claims to be the one that bricked a node: it was the half that made each
frame unsendable, and I.11 is the half that made the work unbounded. Fixing a real bug does not
entitle its entry to the symptoms that were keeping it company.

**THE DECISION, as taken (Matt, 2026-12-06): it is an INTERNAL API fact and not a setting.** A
settings row would be a STALE COPY of a runtime fact -- *"a payload may be smaller for other
reasons, incl. dynamic ones"* -- which reads plausibly and is wrong only sometimes. So the radio
answers and the node layer asks, through an ACCESSOR beside the transmit: whoever supplies the `tx`
is the only party that knows what the `tx` will take. `node_room_fn` in `relay_node.h`,
`node_room_handler_t` in `iotdata_gateway_node.h`, both optional, absent meaning "the buffer is the
only limit". Each application answers from its radio's CONFIGURED size (the relay from its
`LORA_PACKET_SIZE` config row, the gateway from `lora_config.packet_size`), never from
`LORA_PACKET_SIZE_MAX`, so neither node layer learns what part it is talking to. Both limits are
real and the smaller wins: the buffer is what may be WRITTEN, the radio what may be SENT.

**TWO CORRECTIONS THIS ENTRY GOT WRONG, both worth keeping because each is the kind of mistake that
survives review:**

1. **The gateway's broken site was not the one named here.** This entry's table pointed at
   `node_report_paged`, which PUBLISHES to MQTT and never reaches a radio -- so the protocol maximum
   is the correct bound there, and changing it would have been a wrong fix to a non-bug. The
   gateway's air path is `node_send_down()`, which was sized from its pool buffer. Both sites are now
   commented with which of the two they are, because they look identical and are not.
2. **The remaining sub-question answered itself by inspection.** "The ceiling, or the ceiling minus
   what the path will add?" -- `relay_node_transmit` submits the frame bare, and the six bytes of
   `IOTDATA_MESH_FORWARD_HDR_SIZE` are prefixed only when FORWARDING, a path that already reserves
   `BUFFER_LENGTH_PREFIX` for them. So on the originate path the ceiling IS the whole answer.

Full reasoning at the accessor's declaration in `relay_node.h`; the test is
`test_report_fits_the_radio_not_the_buffer` in the relay suite, which asserts the clamp against its
own absence (pass 1 measures what the same recorder builds with no seam, so pass 2's ceiling is a
narrowing of a known number rather than a coincidence) and asserts in the other direction too, that a
seam answering absurdly large still cannot build past the buffer.

## I.22 PARTIAL is sent but never reassembled, so a multi-frame write is not a transaction

**Status: OPEN, and knowingly deferred** (2026-12-06, during the SETTINGS regrouping design).

**The facts.** PARTIAL exists and the SENDING half is easy -- a writer that will not fit a frame
splits and marks the pieces. The RECEIVING half is not implemented at all: there is no cache that
holds a piece, no coalescing of pieces into one update, and therefore no way for a reader to know a
write is incomplete. Each frame is applied as it arrives, on its own.

**Why that matters more for the nested settings tree.** A class's subtree can exceed a frame, so a
write to `mesh` or to `gate/mqtt` may genuinely need two. Applied frame by frame, the node spends
some interval holding half of an operator's intent -- and for cross-row validation (`min` below
`max`, a peer list that must match a count) that interval is a window in which the node is
configured to something nobody asked for.

**The contract the protocol should state.** Matt: *"the multiple partials must arrive, or i don't do
anything. that's a nice consistency contract."* So the protocol defines PARTIAL as transactional:
pieces are staged and nothing is applied until the last arrives.

**And the implementation does not do it yet, deliberately.** *"i think the protocol should define the
behaviour as being transaction like, but i'm OK that our implementation does not do it yet ... so
it's a known short coming."* Until then a writer may either split across frames or use PARTIAL and
the two are treated the same -- both apply piecewise.

**What it would take, so the size of the gap is on record.** The staging machinery already exists and
already does all-or-nothing WITHIN a frame: `iotdata_node_config_update_begin` / `_stage` / `_commit`,
with `_peek` so a validator sees a value as it WILL BE. What is missing is lifetime, not mechanism --
the stage must outlive the frame, be keyed to the transaction, and **expire**. The expiry is the part
that makes this not-now rather than small: a stage that never completes has to be discarded, or a
half-written block sits in RAM until some unrelated write commits it, which is a worse failure than
the piecewise application it was meant to prevent.

## I.23 The station shares the settings block's version, so every layout change re-commissions the node — **RESOLVED 2026-12-07**

`iotdata_node_settings_attach_as()` matches a saved block on tag, version AND size, so any layout
change defaulted every field — including the station, the one field that cannot be re-derived: *"a
commissioned node needs commissioning again. That is a visit."* I.17's lift changes that layout by
construction, so it would have cost a visit per node for a change the station has nothing to do with.

**Solved more generally than it was raised.** The header proposed a state block of the station's own
under its own tag, which would have worked in three lines. Matt's call (2026-12-07): *"part of this
unit/system test and design work for settings can now implement the upgrade state mechanism for
station id. in future, we might do the same for other fields as well (it's really common in firmware
upgrade), and now we can show the way with the station id on how the mechanism works."* Right,
because a block that must never lose one field is not a peculiarity of SETTINGS, and the
separate-tag trick only ever rescues the one field somebody thought of in advance.

So `iotdata_node_state.h` gained an optional per-block **upgrade function**
(`iotdata_node_state_insert_upgrade`), called when the TAG matches and the stored VERSION is older
than this build's: handed the stored bytes and a block already holding this build's defaults, it
carries across what is worth carrying, and the block reports as `upgraded` rather than `restored`.
Policy, each clause a way to lose something: OLDER ONLY (a newer stored version is unreadable and
defaults); AN EQUAL VERSION WITH A DIFFERENT SIZE IS A BUILD MISTAKE, not a migration, and defaults;
and ONLY A FIELD AT A PINNED OFFSET CAN BE CARRIED, so `iotdata_node_settings.h` static-asserts the
station at offset 0.

Full reasoning at `iotdata_node_state_insert_upgrade` in `iotdata_node_state.h`.

---

## I.24 REQUEST should take the same class/form shape as SETTINGS, and its action space already says so

**Status: AGREED 2026-12-07, deliberately sequenced AFTER the SETTINGS lift (I.17).** Matt, having
settled the class/form structure for SETTINGS and the number alignment with REQUEST: *"that leads me
to think that we should apply the same class/form style to request as we do to settings. that
condenses the request space, and aligns it, and gives it forward scalability. then it becomes pretty
unified across both request/settings: the same KVR at the top level are equal across both, one is
settings, one actions."*

**THE EVIDENCE IS ALREADY IN THE HEADER, which is what makes this a tidy-up of the wire rather than a
new idea.** The action macros are ALREADY named by class and form -- `ACTION_DIAG_BBOX_ENABLE`,
`ACTION_DIAG_BBOX_CLEAR`, `ACTION_DIAG_BBOX_DUMP`, `ACTION_DIAG_CART_ENABLE`, `ACTION_MESH_PEERS_*`,
`ACTION_NODE_STATIONS_DUMP`, `ACTION_NODE_FILTERS_DUMP`, `ACTION_CONTENT_*`. The structure exists in
the names and is absent from the wire, where a subsystem key is followed by a FLAT action byte. So
the form is currently encoded INTO the action number: bbox takes 0x00..0x02 and cart is 0x03, not
because cart is the recorder's third verb but because three numbers were already spent. That is the
same hand-allocated flattening the config row ids had, and the same fix -- give each form its own
space and its actions start at zero again.

**WHAT IT BUYS, beyond tidiness.** A verb can address a FORM. `requ recorder dump` cannot say WHICH
destination to dump, and the moment `diag` has two (`bbox` and a `slog` or a `file`) that is not a
hypothetical -- `diag/cats` already makes diag a two-form class. `requ diag/bbox dump` says it.

**AND IT RETIRES AN ARGUMENT MADE EARLIER IN THE SAME DESIGN,** which is worth recording because the
earlier one was wrong in an instructive way. The position was that RECORDER-the-verb-target and
DIAG-the-config-domain were each correct for their own axis: you tell "the recorder" to dump
whatever its destination happens to be, while you configure "diag" with destinations as groups.
That holds only while there is exactly one destination. With two, the verb needs to name one, and
naming one means the verb needs the form -- at which point the two axes want the same two words and
the asymmetry was an artefact of the flat space, not a property of the domain.

**IT ALSO ANSWERS I.18.** The cart window's action sits among the recorder's with a comment saying it
*"wants either NODE, a CART subsystem of its own, or a proprietary number, and that is a decision."*
Class/form decides it: cart is application-specific by Matt's own line on the settings side -- *"cart
as you say is application specific ... it's not a mandatory part of it"* -- so it is a class in the
DEVICE's half (0x80..0xFF), not a form of a platform class. The structure answers the question
rather than the question needing a ruling.

**THE BLOCK TO RECONCILE.** NODE 0x40 and MESH 0x41 already agree. Outstanding: RECORDER -> DIAG is a
rename at the same number; STORE 0x43 -> STOR 0x46 is a renumber; POWR 0x43, GATE 0x44 and RADI 0x45
become subsystems REQUEST can carry verbs for. And `iotdata_node_subject_name()` should then delegate
its 0x40-and-above half to the shared class table, so the two halves of this space have ONE name
table between them instead of a switch here and a table there.

**WHAT DOES NOT UNIFY, stated so the claim is accurate.** Only the CLASS block (0x40..0x7F) is shared.
Below 0x40 the two types mean different things and should: a REQUEST key below 0x40 is a REPORT
SUBJECT and its value is a selection, while a SETTINGS key below 0x40 is about the ANSWER (TOTAL) or
is one of the four original keys moving under `node/`. `requ status` asks for the status report;
`sett node/report` says how often it is sent. Those are not the same question and no amount of
alignment makes them one.

**WHY AFTER AND NOT NOW.** REQUEST's current shape works and was proven on hardware on 2026-12-06,
the day before this was raised. The SETTINGS lift is where the mechanism gets built and proven --
the nesting primitives, the sticky form marker, the walker that refuses an unreadable one, the path
grammar. Doing both at once moves two wire shapes in one step across the node, the gateway, the
console, the control tool's vocabulary and the system tests, which is precisely the bundling I.17
records as having been declined once already because it would have made both unreviewable. Done in
order, REQUEST's change reuses a proven walker and carries its renumber once instead of twice.

**Nothing is foreclosed in the meantime.** The SETTINGS classes are allocated at the shared numbers
already, and the one disagreement (0x43) is harmless while the two remain separate tables.

---

## I.25 -- the CONFIG `written` scope answers a question nobody asked, and records rows a refused write never changed — **CLOSED 2026-12-13 except the chosen-flag, which rides the SETTINGS lift**

RAISED 2026-12-07, writing the first unit and system tests the scope has ever had. Both were drafted
against the obvious reading of the name, both failed, and the reason is the finding.

**WHAT IT DOES.** `_iotdata_node_config_written[]` is cleared at the top of every
`iotdata_node_config_apply()` and set per record as that one frame is walked. So `conf written`
answers *"which rows did the most recent over-the-air write name?"* Three consequences, all
asserted in `test_node_config.c` now:

- a LOCAL write -- the console, or any C caller going through `update_begin`/`stage`/`commit` -- is
  never in it. A row set at the console is as written as any row can be.
- the answer does not survive a reboot: it is a plain static array, not part of the image.
- the next write REPLACES it. The scope is a record of one event, never a history.

**WHY NOTHING CALLS IT.** `doc/node.md` 1.5 recorded "no system test either, and no caller" as two
gaps. They are one fact: the only party the answer can inform is the manager that just sent the
write, and that manager already knows what it sent. A scope with no possible consumer is not
under-used, it is mis-specified.

**AND ONE DEFECT THAT STOOD WHATEVER WAS DECIDED -- FIXED 2026-12-07.** `apply` no longer marks as
it walks; it copies `u.touched[]` after a successful commit, and since commit already narrows that
from "the update named it" to "and it actually moved", the answer came out better than the patch
aimed for: a row written with the value it already held is NAMED by the frame and is not WRITTEN by
it, and now says so. A wholly refused write leaves the scope empty. Confirmed on relay f1b -- a
no-op write replied `{"rows":[]}` and a real one replied `{"rows":[{"id":131,"value":"0E11"}]}`.
Two unit assertions, both verified by reintroducing the defect. **The SCOPE QUESTION BELOW IS STILL
OPEN**, which is why this entry stays: the fix only stopped the present answer being false. What
was wrong:

```c
if (i >= 0) {
    _iotdata_node_config_written[i] = true;
    (void)iotdata_node_config_update_stage(&u, id, &v); /* a rejection poisons the whole update */
}
```

A write is all-or-nothing, so one bad value rejects the lot -- but every row in that frame is
already marked written. **After a wholly refused write, `conf written` names rows that did not
change.** That is wrong under any of the options below, and it is the one part that is a patch
rather than a decision: mark on commit, from the staged set, not during the walk.

**WHAT THE USEFUL SCOPE WOULD BE.** The question an operator asks of a node they have inherited is
*"what has been chosen here, as against what this firmware would have defaulted to?"* -- because
they do not have the build and cannot diff a table against it. Three ways to answer it:

1. **differs-from-default**, computed on demand. No storage, no persistence question, and it answers
   the operator's question directly. It cannot distinguish "nobody touched this" from "somebody
   deliberately set it to what the default happens to be" -- and the next firmware may carry a
   different default underneath that choice, at which point the row silently changes meaning.
2. **a chosen-flag in the IMAGE**, one bit per row. Survives a reboot, survives a firmware change,
   and records the DECISION rather than the distance from a build constant -- which is the thing
   that actually transfers. Costs a bit per row and an image format change.
3. **leave it as the last write's echo**, document it as such, and stop offering it as a scope a
   manager may ask for -- it becomes an internal detail of the write path.

(2) is the one worth having and the only one that needs a format change; (1) is nearly free and
nearly right; (3) is honest and cheap.

**DECIDED 2026-12-08 (Matt): (3) NOW, (2) AT THE SETTINGS LIFT.** `written` is documented in
`iotdata_node_config.h` as what it is -- the last over-the-air write's echo, an internal detail of
the write path -- so nothing is built on a wrong reading of the name. The chosen-flag goes in with
the SETTINGS lift, which already needs an image format change; alone it would cost every node a
reseed for one feature, and doing it twice is the thing worth avoiding.

**AND (1) IS RULED OUT ON EVIDENCE, not taste.** The store is DENSE: `save()` writes every row and
`load()` applies defaults then overwrites them, so a saved value is always present and
differs-from-default compares it against the CURRENT build's default. Change a default and every
untouched row still carrying the old one begins reporting as deliberately chosen. Nearly free and
actively misleading is worse than absent. (The same density is why a new firmware default never
reaches a saved node at all except through a magic bump -- worth remembering separately.)

**THE PATCH HALF WAS ALREADY DONE** on 2026-12-07 and needed no decision: `apply` copies
`u.touched[]` after a successful commit, so a wholly refused write names nothing.

**THE SCOPE WORD STAYS -- DECIDED 2026-12-13 (Matt).** The remaining question was whether `written`
should stop being offered over the air and at the console, since option (3) as written says "stop
offering it as a scope a manager may ask for". It stays, and the reason is a cost that was not
visible when (3) was chosen:

**`written` is the ONLY surface the 2026-12-07 fix is observable through**, and
`node.config/config_written_scope_shows_what_moved` is the only test of it. Remove the word and you
delete the regression test for a defect that has already happened once -- a scope that named rows a
wholly refused write never changed. Option (3)'s substance was *stop anybody building on a wrong
reading of the name*, and the documentation in `iotdata_node_config.h` achieved that: the word now
answers correctly, says what it is, and guards the commit-time copy. Removing the vocabulary would
buy tidiness and pay for it with the guard.

**The chosen-flag (option 2) is unaffected and still sequenced after the SETTINGS lift**, which is
already changing the image's magic -- it wants to land in that format change rather than cost a
second one. This entry can close when it does.

## I.26 -- a CONTROL command carries no reply, so REFUSED is unobservable -- **CLOSED 2026-12-08, its remaining half IS I.3**

> **CLOSED, AND NOT BY BUILDING THE MISSING PIECE.** Both cheap halves are done (2026-12-07): the
> console's `node stat` line carries `refused`, and STATUS publishes it over the air -- and that
> field was proved to MOVE on silicon later the same day (relay f1b, refused 1 -> 2 -> 3; it needed
> a DISCRIMINATOR to prove it, see I.31 and friction P.15).
>
> **WHAT REMAINED WAS A REPLY FOR A COMMAND, AND THAT IS I.3'S QUESTION, DECIDED THERE.** I.3 --
> "a command over the air is never acknowledged" -- was decided on 2026-12-08: the STATUS counter
> triple is the answer for now and the ACK TLV is deliberately not opened. This entry asks the same
> mechanism for a narrower reason (REFUSED specifically, rather than delivery in general), and the
> narrower reason does not change the answer: there is no reply TLV, by decision.
>
> **ONE QUESTION, ONE NUMBER** (Matt, 2026-12-08). Tracking one unbuilt mechanism under two entries
> is exactly the drift this document exists to prevent -- the two would be updated separately and
> would disagree. If the ACK TLV is ever opened it reopens as I.3, where the decision lives.

RAISED 2026-12-07, writing the first application CONTROL tests on a sensor and then finding that one
coverage box could not be closed by any test, because the thing it asks for does not exist on the
wire.

**THE THREE RESULTS ARE REAL AND ONLY ONE OF THEM TRAVELS.** `iotdata_node_control_result_t` is
DONE, REFUSED or UNKNOWN, and the distinction is carefully made: REFUSED means the command was
understood, ran, and declined -- a successful delivery with a negative outcome -- while UNKNOWN means
no handler claimed the key. Both the relay's MEASURE and the sensor's produce a REFUSED with a
written reason (`"no sensor group is both asked for and permitted by SEND_MASK"`). None of it leaves
the node:

- **CONTROL has no reply TLV.** A command is a down frame and nothing is sent back. An operator who
  sends a command learns nothing about its fate except by watching for its effect.
- **`stat_refused` is incremented in four places and published in zero.** It is absent from the
  console's `node stat` line and absent from STATUS, so it cannot be read over the air OR at a
  bench console. The counter exists and no reader exists.
- **The reason string is local-only by design**, as `iotdata_node_control.h` states. That is a
  defensible choice -- a reason is a sentence and the air is expensive -- but it is a choice about
  the REASON, not about the RESULT, and the result is missing too.

**WHAT THIS COSTS.** Every refusal test in the suite asserts an ABSENCE: `test_23@`'s `0xF0` item and
`test_26@`'s policy-bounded trigger both say "nothing reached the air", which is the honest
assertion available and is strictly weaker than the claim. An absence cannot distinguish *refused*
from *never arrived*, *arrived and crashed*, or *arrived at a node that was asleep* -- and on a
duty-cycled node the last of those is the common case. So the one failure mode an operator most
needs to tell apart from silence is exactly the one that looks like silence.

**THE CHEAP HALF IS NOT THE PROTOCOL.** Publishing `stat_refused` in STATUS's node group costs a
field and closes the bench case completely: a test could then assert `refused` moved by one, which
is a positive claim about the result. It says nothing to an operator in the field at the moment they
act, but it makes the behaviour testable, and it is a field in a group that already exists.

**THE STATUS FIELD LANDED 2026-12-07** as `IOTDATA_NODE_STATUS_REFUSED` (0x1A, u32), with I.28's
counter reader in the same change -- the two answer the same question and only together do they
answer it for a sensor, which has no console table at all.

**AND IT GOES OUT EVEN WHEN ZERO, which is the opposite of every other optional field in that
group and is the whole point.** Supply and heap are omitted when absent because a zero there is a
lie -- a flat battery, an exhausted heap. A zero here is the useful answer "I have refused nothing",
and a key that disappears at zero **cannot be a denominator**: a test that wants to say "exactly one
command was refused" has nothing to subtract from. The presence flag is for an application that does
not count refusals at all, not for the count being uninteresting. Pinned by
`test_node_status.c/test_refused_is_a_denominator`, whose central assertion is literally that a zero
is on the wire; mutation-verified by making the encode skip a zero, which fails it.

**0x1A AND NOT 0x11**, because the CONTENT volume group took 0x11..0x19 inside the node group's own
documented 0x00..0x1F range and 0x0D/0x0E are retired rather than free. The arithmetic is written at
the key, since a key is forever and a capture outlives the firmware that wrote it. The keydef row
went in **with** the key, per the warning the keydef table carries about PERSIST having once existed
on the wire with no name.

**THE EXPENSIVE HALF IS A DECISION.** For an operator to learn a command's fate at the time they
send it, something has to come back -- a one-byte acknowledgement keyed by the command's
DISCRIMINATOR would do it, which is a pleasing fit since `--again` already mints one and an
operator who wants an answer is exactly the operator who sent a deliberate command. But a reply from
a sleepy node is a second transmission on its budget, and a broadcast command would ask every node
to answer at once. Not chosen here. **The STATUS field is independent of it and worth doing first**,
because it converts a whole class of absence-assertions into real ones; see `doc/node.md` 1.3, where
the box is now closed as "not a test that is missing".

## I.27 -- the cart's CONFIG block can be written and reaches nothing, and its enable flag disagrees with ddup's — **CLOSED 2026-12-08**

RAISED 2026-12-07, while looking for a CONFIG/CONTROL subject with enough shape to test properly.
The cart was the first candidate and was set aside for the sensor; these are what the reading turned
up. Neither is a bug anybody has hit, because nothing writes these rows yet -- which is exactly when
they are cheap to settle.

**(1) `IOTDATA_NODE_CONFIG_CART_NOTIFY` IS A STUB ON THE ONLY NODE THAT TOWS A CART.** All eight rows
name it, `iotdata_node_config_cart.h` defines it as a do-nothing default when the app does not, and
the relay -- the one application with a cart -- never overrides it. So a write to any cart row is
accepted, persisted and reported, and the running `cart_t` state machine is never told. The next
window opens on the old numbers, and the row and the behaviour disagree until the node reboots.
`CART_ENABLE` is the sharp one: an operator turning the cart off over the air gets a `conf` reply
saying it is off while the rail still comes up on schedule. Either the rows need a notify that
re-applies the config to the live machine, or they need `FLAG_REBOOT` so the node restarts and the
disagreement cannot exist -- and (2) is the same question.

**(2) `CART_ENABLE` WAS `FLAG_NONE` WHILE `DDUP_ENABLE` IS `FLAG_REBOOT` -- RESOLVED 2026-12-07.**
Two comparable enable-a-subsystem booleans in two sibling config blocks, disagreeing about whether
turning the subsystem on mid-flight is safe. One of them was wrong. `ddup`'s was the considered one
(a transport cannot be brought up half-configured) and the cart has the same shape: `cart_init()` is
called once at startup with the pin and the full config and never again. **`CART_ENABLE` is
`FLAG_REBOOT` now**, which makes the row and the behaviour unable to disagree rather than merely
unlikely to, and turns the notify stub from misleading into harmless for the one row where the
disagreement was sharp.

**AND IT WAS NOT TWO ROWS, IT WAS THREE -- the invariant written to pin the fix found the third.**
`MESH_ENABLE` is `FLAG_REBOOT` as well, so the convention already held two ways out of three and the
cart was the lone outlier, which settles the question more firmly than the pair did: there was no
"one of them is wrong" to adjudicate, there was a convention and a row that had missed it.
`test_node_config_blocks.c` now asserts that **every row whose name ends `_ENABLE` carries the same
flags as every other**, which is the relationship rather than a literal -- so the next block to grow
an enable row is held to the convention with no edit, and a deliberate change of mind has to move
them together. That test is also the only place in the tree where the question can be asked: no
config block includes another, so neither header can see its sibling's flags, and that file is the
single translation unit that composes them all.

> **AND (1) IS WIDER THAN THIS ENTRY CLAIMED, found while making the change.** The text below reads
> as though the relay had failed to override a hook that works elsewhere. It has not: both
> `IOTDATA_NODE_CONFIG_CART_NOTIFY` and `IOTDATA_NODE_CONFIG_DDUP_NOTIFY` default to a `return
> false` stub, and **no application overrides either of them** -- the gateway does not override
> ddup's any more than the relay overrides cart's. So `DDUP_PORT`, `DDUP_PEERS`, `DDUP_DELAY_MS` and
> `DDUP_HOLD_MS` are in exactly the position the remaining seven cart rows are: accepted, persisted,
> reported, and never told to the running subsystem. ddup is therefore the right example for the
> ENABLE row and NOT the counter-example for the rest; the notify gap is a property of how these
> config blocks were written, not of one application's oversight. Whatever answers it should answer
> both blocks at once, and that is the part still open here.

**(3) A DOCUMENTATION ERROR, FIXED 2026-12-07 ON SIGHT, recorded because of what it suggests.** The
header's own banner claimed the block was `0x0D0-0x0DF` while the eight ids are `0x58..0x5F`. A
manager reading the header to find out what to address would have addressed nothing. Fixed; worth a
line here because it is the second id-range comment found wrong in two days, and the only reason it
was harmless is that nobody has written these rows -- see also the `0x001..0x005` note under I.17.

**AND THE CART IS UNOBSERVABLE EITHER WAY**, which is why no test closes this: cart state appears in
no STATUS group and on no console line, so even a correct write could not be confirmed from outside.
That is the same shape as **I.26** and probably wants the same answer.

## I.28 The platform node layer's counters are readable on no node but the relay -- **RESOLVED 2026-12-07**

**THE TITLE IS WRONG AND SO IS ONE CLAIM BELOW, measured on the bench 2026-12-08 and left standing
here rather than quietly edited.** They were readable on NO node, the relay included. What the relay
prints is its own parallel set, which this entry knew about and still described as the same thing.
Read `node stat` off f1b and off the platform formatter side by side:

    relay     rx requests reports reports_failed commands unknown refused ignored
    platform  rx requests reports reports_failed commands refused unknown windows

`unknown` and `refused` are **in opposite order**, and the eighth field is a different counter of a
different layer in each. So "one grep now reads a sensor and a relay" is not true: a positional
reader gets two numbers swapped, and `windows` and `ignored` each exist on one side only. The
remainder -- including the fact that the relay still has no door to the counters this entry added --
is **I.31**, which is this entry's deferred deletion plus what the divergence turned out to be.

**THE FIX IS A READER, NOT NEW STATE**, which is why this was worth doing before anything bigger:
all eight counters were already maintained correctly and already correct. Nothing could obtain them.

**EIGHT, NOT SEVEN.** This entry listed `stat_rx`, `stat_requests`, `stat_reports`,
`stat_commands`, `stat_unknown`, `stat_windows` and `stat_refused` and missed
**`stat_reports_failed`**, which is declared sixty lines away in a different section of the same
struct -- the one I.21 was chased with on the relay, where it was readable only because the relay
keeps a parallel set. A counter nobody can read is also a counter nobody notices is missing from a
list of counters nobody can read.

**WHAT LANDED.**
- `iotdata_node_counters_t` + `iotdata_node_counters()` + `iotdata_node_counters_str()` in
  `iotdata_node_runtime.h`, beside the struct. The accessor returns facts and the formatter renders
  into a caller's buffer; neither logs, per the platform seam.
- `iotdata_node_console_runtime.h`: `node stat`, with an attach taking the node, exactly the
  registration pattern `report`, `conf` and `sett` already use. Added to the app template (so every
  future application gets it for nothing), the simulator and the gateway.
- **THE SPELLING IS THE RELAY'S, AND THAT WAS THE POINT.** The relay has printed
  `rx=.. requests=.. reports=.. reports_failed=.. commands=.. refused=.. unknown=..` from its own
  parallel counters since long before this; a platform verb saying the same thing in different words
  would have made the fleet LESS uniform. So one grep now reads a sensor and a relay, and the
  relay's copy becomes deletable rather than contradicted. **That deletion is the I.10 reduction
  this was really for and it is not done here** -- the relay's line carries mesh fields this one
  knows nothing about, so it is a separate step.

**AND THE RELAY'S STATUS NOW TAKES ITS REFUSAL COUNT FROM THE PLATFORM'S COUNTER, NOT ITS OWN.**
Taking it from the parallel set would have put the wire and the console in disagreement with nothing
to reconcile them, which is the complaint restated rather than fixed.

**WHAT IS STILL TRUE: A SENSOR HAS NO CONSOLE TABLE AT ALL.** Not an empty one -- none. So the
console half of this reaches the template, the simulator and the gateway, and the only door to a
sensor's counters is the air. That is why I.26's STATUS field was the right thing to land in the
same change, and it is the half that reaches the nodes that most needed it.

**PINNED:** `test_node_runtime.c`, eleven assertions -- a poisoned destination (so a field the
accessor forgets is loud), every field set to a distinct PRIME (so a crossed pair cannot cancel),
the formatter's length and all eight names, the last refusal's words last and absent when there are
none, a too-small buffer, and the three bad-argument cases. Mutation-verified: deleting one line of
the accessor fails three of them.

## I.29 An absent numeric column reaches a JSON reader as `0`, and the C decoder was hardened against exactly that -- **RESOLVED 2026-12-08**

**`null`, AND MATT CHOSE IT.** An empty numeric column in `csv2json.js` is `null`, never `0`. The
measured line from this entry now reads what it means:

    FRX,1003:91,0x001,4661,,22   ->   {"station":"0x001","sequence":4661,"rssi":null,"len":22}

**WHY NULL AND NOT THE OTHER TWO.** It is what JSON already means by "no value"; it is already what
`JSON.stringify` does with the `NaN` a malformed column produces, so it adds no new shape to the
output; and **arithmetic on it yields `NaN`, which is loud, where `0` is silently wrong**. Omitting
the key says the same thing but breaks a reader walking `Object.keys` positionally, and a key that
disappears cannot be a denominator -- the same argument that made I.26's `refused` go out at zero.
Per-field C sentinels were the third option and the one this entry already argued against: they put
per-field knowledge back into a reader whose whole design is to hold none.

**ALL-WHITESPACE COUNTS AS ABSENT**, because `Number(' ')` is `0` as well -- the same bug one space
further along.

**THE FIXTURE HAD CARRIED THE EVIDENCE SINCE IT WAS WRITTEN.** `test/records.example.csv`'s second
FRX line is `...,4661,,22`, an unmeasured rssi, and no assertion had ever looked at that column.
That is exactly how `Number('') === 0` survived in a module that has a test suite. **PINNED by six
assertions, and the pair that matters is two of them**: an absent reading is `null`, AND a present
zero is still `0` -- a fix that turns absences into null and real zeros into null has replaced one
silent lie with another. Mutation-verified in both directions: reverting the fix fails three,
nulling real zeros fails the twin.

**THE CONTRACT IS CONTAINED, which is why this was cheap.** One converter (`csv2json.js`, in the
blackbox submodule) and one consumer (the control tool), which does
`JSON.stringify(csvLineToJson(...))` and passes it straight through -- no arithmetic, no formatting.
The C decoders were already correct; they were never the half that needed changing.

**SCOPE NOTE:** this fixes every numeric column that may be absent at once, because the fix is in
the one place that decides numeric-ness -- the FRX rssi, the ND station and trigger, the NDS key and
the whole power family. Non-numeric columns and unknown tags' `_cols` are untouched: nothing claimed
those were numbers.

**Status when filed: OPEN, a reader-contract decision** (found 2026-12-07 while fixing I.13). A blackbox record
writes an absent numeric field as nothing at all -- `",,"` -- which is the whole reason these records
are CSV lines and not structs: the sentinel has to survive. The C decoders honour it, each with its
own "unknown" (`iotdata_node_bb__field_num(in, idx, absent)`), and
`test_node_diagnostics_records.c` asserts it in the one place it matters most:

> *"an unmeasured RSSI comes back ABSENT rather than as 0dBm, which would be the loudest frame ever
> received"*

**`csv2json` does the opposite, for free, in JavaScript:** `Number("")` is `0`. So the same FRX line
that the C decoder reads as "this radio gave no reading" reaches a JSON consumer -- which is the
gateway answering a request for records, and the control tool printing a dump for a person -- as
`"rssi": 0`. Measured, not inferred: `FRX,1003:91,0x001,4661,,22` renders `"rssi": 0` today.

**WHY NOTHING CATCHES IT.** The two readers of one record are in two languages and have never been
compared. The C half has a suite; the JS half had none until 2026-12-07 (see I.13), and even now it
asserts what it *does*, not what it should do about an absence -- because what it should do is this
entry.

**AND WHY IT IS A DECISION AND NOT A PATCH.** The fix is one line, and the question is which line.
`null` says "no reading" and changes the shape of every record a consumer already parses. Omitting
the key says the same thing and breaks `Object.keys` positionally. Reproducing each record's own C
sentinel (INT16_MIN for an RSSI, 0xFFFF for a station) puts per-field knowledge back into a reader
whose whole design is to hold none -- and I.13 just finished demonstrating that the *data* can
declare what the schema need not. Whichever is chosen is a contract with every consumer of a dump,
which is why it is written here rather than committed.

**SCOPE:** every numeric column that may be absent -- the FRX rssi, the ND station and trigger, the
NDS key, and the whole power family (`PWE` is almost entirely optional fields). An RSSI is the one
that misleads hardest, because 0 dBm is not merely wrong, it is the strongest signal physically
possible.

## I.30 A node mid-dump is deaf, and the clear that would end the backlog cannot reach it

**OBSERVED 2026-12-07** on relay f1b holding ~12,400 records. An over-air DIAGNOSTICS request starts
a walk that takes minutes; the node did not hear the `diag-bbox-clear` sent during it. The tell is
arithmetic: 966 records arrived across the clear and its twelve confirmation polls, which is
dump-rate and not this bench's idle rate, and the count never fell. The store's SIZE is what turns
this from a blip into minutes of unreachability, and the store had got that big because nothing caps
it by records -- `blackbox_bound` takes both a record and a byte cap and the relay sets neither.

**(a) IS FIXED 2026-12-08. (b) IS TIDINESS. AND THIS ENTRY'S REMARK ABOUT THE STORE CAP IS WRONG --
see the correction at the end.** Two separable things, and the first is the one that matters:

**(a) THE PUMP DOES NOT PACE.** It builds a frame every main-loop pass whether or not the transmit
queue can take one, so **76% of a long report's builds are refused** (measured: 1140 of 1502) and the
node spends the whole dump building, transmitting or turning around. A refused build still reads its
records and writes its own two, so the dump also costs about one record written per two or three
read -- 3106 written to read 8055. A pump that asked the queue first would leave receive windows AND
cost a fraction as much. This is the cost note I.11 left open, and the deafness is why it is not
only a cost note.

**(b) A CLEAR DOES NOT CANCEL AN OVER-AIR DUMP.** `iotdata_node_diagnostics_clear()` sets the
CONSOLE dump inactive -- "a dump in flight has a cursor about to go stale" -- but the app layer's
paged slot is untouched, and *that* is the cursor that goes stale. Since I.11 it recovers by itself
within one build (the store reads short, so the walk ends and the slot comes back), so this is
tidiness rather than a defect now. It is **I.10's shape again**: the platform cancels the dump it can
see and cannot see the layer's.

**THIS CLOSES AN OPEN TEST FINDING THAT HAD THE WRONG SUSPECT.** `iotdata-testing/doc/node.md`
finding 47, from 2026-12-04: "the relay STOPPED RECEIVING part-way through `test_22@_diagnostics.sh`
and three items failed as if the code were broken", with `reports=4604 reports_failed=3468`, and
"strongest correlate is flash write load". The flash load was a correlate OF the dump, not the cause
-- and that entry's own numbers are **75% refused**, the same ratio measured independently on f1b
three days later (1140 of 1502). Its workaround, "the whole file passes 17/17 on a relay whose store
was cleared first", is this same lever stated from the other end: a small store makes the dump short.

**FIXED 2026-12-08 -- (a), IN THE PUMP, WHICH IS WHERE THIS ENTRY SAID IT BELONGED.** A
`node_ready_fn ready` seam on `node_state_t`, attached with `node_ready_attach()` exactly as
`node_room_fn`/`node_room_attach` already were, answering one question: **will the transmit take a
frame right now?** That is a different question from `room`, which asks how many BYTES the radio
will carry -- and it is the one nobody was asking. `node_report_paged()` acquires a BUFFER before
building, so "a report with nowhere to go is never built" was already true of the POOL; the queue is
a separate resource and it is the one that saturated. Asked in both places: `node_report_pump()`
before a continuation, `node_report_select()` before a first chunk. The relay binds it to
`tx_count(&s_txq) < BUFFER_QUEUE_TX_MAX`.

**TWO THINGS IN THE FIX ARE LOAD-BEARING AND NEITHER IS OBVIOUS:**

1. **A PAUSED PUMP RETURNS `true`.** `node_tick()` reads the pump's answer as "did a frame go -- if
   so, leave the scheduler alone this pass". Returning `false` would be honest about the frame and
   wrong about the state: the scheduler would be free to start a new rule, and
   `node_report_select()` is documented to let the newest caller TAKE the paged slot -- so a paused
   dump would be **abandoned part-way** by the next rule that came due. `node_report_select()`
   returns `false` for the opposite reason: nothing is in flight there, so there is no slot to
   protect and the rule is simply still owed.
2. **A PAUSE IS NOT A FAILURE**, which is why the check is in the pump and not inside
   `node_report_paged()`. `stat_reports_failed` means "built, and then did not go" -- a defect
   signal worth reading. Returning before the build leaves the counter, the two diagnostic records
   and the record sweep all untouched, so **`reports_failed` means again what its name says**. That
   is the number that read `3468` in finding 47 and made ordinary pacing look like thousands of
   broken reports.

**PINNED, 795 -> 821 CHECKS**, in `relay/test/test_node.c`. The assertion that matters is not "it
did not send" -- that is cheap to achieve by sending nothing -- but **"it did not BUILD"**, and the
only witness to a build is the recorder being read, so the test counts calls into the diag function
across ten paused passes and requires zero. Plus: `reports_failed` does not move, the walk is still
in flight after the pause, and **it resumes where it was** when the queue drains, which is the claim
that makes pausing safe rather than merely cheap. Mutation-verified three ways: deleting the pump's
check, deleting the select's check, and **flipping the pump's `true` to `false`** -- each fails a
different assertion, the last one the slot-stealing hazard above.

**THE RECEIVE-HALF MEASUREMENT BELOW WAS INVALID TWICE, AND THE INSTRUMENT WAS THE FAULT. Kept,
because the correction is the lesson.** The probe asked the relay for `vers` three times during a
dump and reported `0 of 3 answered, rx=1 requests=1` -- which I read, twice, as the node being deaf.
**Identical command frames are DEDUPED** -- 30s by the target, a day by a relay holding one (I.8's
discriminator) -- so three identical `vers` asks are ONE request. The gateway says so in its own log,
in the word it chose:

    10:09:20  node: down -> F1B (9 bytes, tracked, request)     <- ask 1
    10:09:46  node: down -> F1B (9 bytes, duplicate, request)   <- ask 2
    10:10:09  node: down -> F1B (9 bytes, duplicate, request)   <- ask 3

So `rx=1 requests=1` was CORRECT BEHAVIOUR, not deafness, and it would have read `1` with no dump
running at all. The number I built a conclusion on was a constant. **This is the same failure as
I.31's `"refused":0`, twelve hours later and in the opposite direction: there I read a constant as a
pass, here as a failure.** And the fact was already written down -- `down-retry-needs-discriminator`
exists in memory precisely because this has cost time before. The probe now asks three DIFFERENT
subjects (`vers`, `stat`, `cont`), which is three distinct frames and cannot dedupe.

**AT PARTIAL LOAD THERE IS NO DEAFNESS.** Measured properly (discriminated frames, so no dedup
layer can interfere, on a bench confirmed quiet first), the relay answers a request mid-dump and its
own `rx` moves. The `ctrl=0` this entry once pointed at is the MESH control-frame counter, not an
MQTT arrival count, and the gateway demonstrably does receive, parse, stage and air requests while a
dump runs. For an afternoon this read as "there may be no deafness at all" and this entry's title
looked wrong twice over -- wrong about which node was deaf, and wrong that one was.

**UNDER SATURATION IT IS REAL, AND THIS ENTRY'S TITLE WAS RIGHT ALL ALONG (measured 2026-12-08,
evening -- the full figures are in I.32).** At 23.4/min sustained, FIFTEEN discriminated asks were
staged and aired by the gateway -- its own log counts 15 `staged` and 15 `node: down -> F1B` -- and
not one was answered. The relay's `rx` did not move across any of them, on a counter validated
against a known input afterwards (a reboot zeroed it; one answered ask at idle moved it 0 -> 1). So
the node is DEAF rather than deprioritising: the frames reach the air and never reach its layer.

**AND THE SECOND HALF OF THE TITLE IS CONFIRMED TOO.** `ACTION_DIAG_BBOX_CLEAR` travels over the
air, and the air is what a saturated dump closes, so the verb that would end the backlog is exactly
the verb that cannot arrive. Ending the measurement took `boot` at the relay's own console.

**FIXED AND PROVEN ON THE BENCH, 2026-12-08 (Matt's design: three knobs, all conservative by
default, all overridable).** The yield paces the BUILDER; what was missing was anything pacing the
RADIO and anything capping air use over time. Three limits now, in the two places that own them:

    RELAY_PAGED_QUEUE_MAX       3     app.c, at the `ready` seam -- never add a paged frame at or
                                      above this absolute depth, so the radio actually goes quiet
    RELAY_PAGED_QUEUE_FILL_PCT  75%   same seam -- nor past this share of the queue, whatever
                                      BUFFER_QUEUE_TX_MAX is configured to; the stricter wins
    NODE_PAGED_RATE_FRAMES      10    relay_node.h, beside burst/yield -- at most this many frames
    NODE_PAGED_RATE_WINDOW_MS   60s   in any window of this length, which is the only limit that
                                      still holds with an empty queue and every gap crossed

THE QUEUE PAIR LIVES AT THE SEAM BECAUSE THE APP OWNS THE QUEUE, and it lands on dumps alone for
free: `node_tick_paged()` is the only caller of `ready`, so single-frame reports are untouched. The
rate cap lives with the pacing knobs because it needs `now_ms` and state, and it does NOT reset when
a new paged report starts -- a cap a manager can clear by asking again is not a cap.

WHY CONSERVATIVE DEFAULTS ARE THE RIGHT ASYMMETRY (Matt): a dump is diagnostics, its records are
already durable in flash, nothing waits on them, and the only deadline is the store's own cap. The
cost of too-fast is a node that cannot be told to stop; the cost of too-slow is waiting. So "send me
a billion records" should take a very long time rather than cost the node its control plane, and an
operator who needs it faster raises the knobs deliberately.

    THE MEASUREMENT, same procedure as the one that found the deafness:

                            before (23.4/min)        after (9/min, at the cap)
      frames received        0 of 15 aired            11 of 11   (rx 1 -> 12)
      requests served        --                       12
      replies observed       0 of 15                  9 of 10
      idle control           answered                 answered (rx 0 -> 1 on a fresh boot)

EVERY DOWN FRAME ARRIVED AND WAS ANSWERED. The single "miss" is a reply that did not reach an 18s
watch -- `requests=12` says the node served it -- so this is reachability restored, not improved.
Covered by `test_a_dump_obeys_its_rate_cap` (relay suite 840 -> 853 checks) and mutation-proved:
disable the cap and the suite fails, while a no-op mutation leaves it green.

**WHAT THE OLD FIX DID AND DID NOT BUY.** The 1s -> 3s yield was a real improvement and was never
sufficient: the yield's comment says it leaves "the scheduler alone", and that is what it hands
back. The builder pauses; the radio keeps draining a queue that refuses three quarters of what the
builder offers it. A gap in BUILDING is not a gap on the AIR. Two ways forward, and the choice is
Matt's: a yield that waits for the tx queue to empty (so the gap is real), or an accepted rule that
a dumping node is reachable only through a local door -- in which case the clear should stop
pretending it can be sent over the air to a node that is dumping.

**THE LESSON ABOUT THE MEASUREMENT, which is the same one twice.** The partial-load reading was ONE
trial at ~9/min, and a single trial was read as a property -- the same mistake as the `rx=1`
constant above, in the other direction. Fifteen trials at saturation is what settled it, and the
first five alone (also 0) were NOT enough: at ~70% radio-busy, five misses is a 17% coincidence.

**THE YIELD STAYS, AND ITS JUSTIFICATION IS NOT THE DEAFNESS (Matt, 2026-12-08).** A diagnostics
dump is the worst flooder this system has until CONTENT transfer arrives, and a shared medium needs
a countermeasure against one node monopolising it whatever the symptom of the week is. That argument
does not depend on any of the measurements above, which is what makes it the better one -- and the
day's events turned that from a nicety into the point: every measurement-based justification offered
for this fix was later withdrawn, and the flood-control argument is the only one still standing. **CONTENT SHOULD REUSE THIS SEAM RATHER THAN INVENT ITS OWN:** `ready` plus a burst and a
gap is exactly the shape a multi-frame transfer needs, and content's frames will be larger and more
numerous than a dump's.

**WHAT THAT MEANS FOR THE TWO CONCLUSIONS BELOW:** the cost half (76% -> 0% refused) is unaffected --
those are the node's own counters over a whole dump and nothing about dedup touches them. The
deafness half is **unknown, not disproved**: I never measured it. The yield (burst of 4, 1s gap,
Matt's policy) is built, unit-tested and deployed, and whether it was needed is being measured now.

**MEASURED ON f1b 2026-12-08 AFTER THE FIX -- the cost half, which stands.** Against a 5070-record
store, one over-air DIAGNOSTICS dump:

    reports built+sent during the run: 153
    reports_failed during the run:     0        <- pre-fix: 1140 of 1502 (76%)
    VERSION asked 3x during the dump:  0 answered
    relay's own counters after:        rx=1 requests=1

**THE COST HALF IS COMPLETELY FIXED.** Zero refused builds where three quarters used to be refused,
so the record sweeps, the two diagnostics per refused pass and the ~3106-written-to-read-8055 are
all gone. `reports_failed=0` across a whole dump is also the first time that counter has been
readable as a defect signal rather than as pacing noise.

**THE RECEIVE HALF IS NOT, AND THIS ENTRY'S PREDICTION WAS WRONG.** It said *"a pump that asked the
queue first would leave receive windows AND cost a fraction as much"*. It costs a fraction as much;
it leaves no receive windows. **`rx=1 requests=1` is the measurement that says so: of three
requests, the relay HEARD one.** The other two never reached it at all.

**WHY, AND THE MECHANISM IS DIFFERENT FROM THE ONE THIS ENTRY NAMES.** Pacing to the queue does not
create listening gaps, because the queue DRAINS -- so there is nearly always room, the pump nearly
always builds, and the node transmits chunk after chunk for the length of the dump. The fix made the
dump **efficient**, not **polite**. The deafness was never caused by the wasted builds; it is caused
by a dump that never yields the radio, and the wasted builds were a second, separate cost sitting on
top of it. One measurement separates two things that looked like one.

**SO WHAT IS STILL OPEN IS A PACING POLICY, AND IT NEEDS A NUMBER NOBODY HAS MEASURED.** A dump has
to yield the radio periodically -- a minimum gap between chunks, or N chunks then a listening pause
-- and how long depends on what a request needs to get in: this bench's sensors listen 30s in every
60, the gateway's drain jitter is 6-9s, and `air_timeout_s` is 360. Choosing that interval is a
decision about how much slower a dump may be in exchange for staying reachable, which is Matt's to
make and not mine to invent. **Recorded rather than guessed.**

**AND THE STORE-CAP REMARK IN THIS ENTRY IS WRONG, which is worth more than the remark was.** It
says *"nothing caps it by records -- `blackbox_bound` takes both a record and a byte cap and the
relay sets neither"*, implying the relay need only set them. It cannot:
**`blackbox__enforce_bound()` is compiled only when `BLACKBOX_PERSIST == BLACKBOX_PERSIST_NONE`**,
and `iotdata_node_diagnostics.h:99` pins every node on this platform to `BLACKBOX_PERSIST_ESP_FLASH`.
So `blackbox_bound()` would set the fields, `diag stat` would print `bound=N rec` -- and **nothing
whatever would enforce it**, which is worse than leaving it unset, because the store would then look
bounded. Capping a flash-backed store is real work in the blackbox submodule (the backend has to
evict or rotate on flush), not a line in the relay's init. **RESOLVED 2026-12-08, and the self-writing part is NOT a defect.** Matt's correction: if the
recorder is capturing the tags a dump produces then a dump records itself, inherently -- that is for
an operator to understand and manage, not something to engineer away. I had called it "a feedback
loop with no ceiling", which wrongly implied a bug. The missing thing was never the behaviour, it
was the CEILING, and an operator's choice of where to put it.

> **THREE LINKS OF A FOUR-LINK CHAIN WERE ALREADY BUILT.** The config row BLACKBOX_MAX_RECORDS
> (0x49, U32, 0..1000000, "records to keep before the oldest goes") has existed all along, settable
> over the air; so has an `#ifndef` build-time default; and the gateway already reads the row into
> its diagnostics conf. What was missing: **the esp32 apps never set it** (so always 0), **esp-flash
> never enforced it** -- accepted from config, printed in `bb stat` as `bound=`, and ignored -- and
> **a change only took effect at the next boot**.
>
> So `bound=0rec/0b` was a control that did nothing, which is this file's recurring shape (I.28,
> I.31): a value that looks like a setting and is inert.
>
> **THE FIX, three parts.** `blackbox__flash_cap()` drops whole oldest sectors until the count fits,
> reusing the eviction the wrap path already did. Eviction is SECTOR-granular because a sector is
> the smallest thing NOR can erase, so the count settles BELOW the cap; and it does NOT erase --
> advancing `oldest_sec` is what makes the records gone, and the sector is erased anyway when the
> write head arrives, so erasing early would just spend flash wear. A build-time ceiling of 4000
> (IOTDATA_NODE_DIAGNOSTICS_MAX_RECORDS) means a node wanting the whole partition now sets 0
> DELIBERATELY rather than getting it by omission. And `iotdata_node_diagnostics_bound()` applies a
> change at once, which is what makes 0x49 an operator control rather than a startup value.
>
> **HARDWARE PROOF on the relay**, the same box that read `bound=0rec/0b` and 15325 records all day:
>
> ```
> before:  count=15325  bytes=737575  bound=0rec/0b
> after:   count=3973   bytes=161307  bound=4000rec/0b
> ```
>
> `3973` rather than `4000` IS the sector granularity, visible: the design says the count settles
> below the cap, and it did. One caveat recorded: the first append after LOWERING a cap does all the
> eviction in one pass (here ~133 sectors walked), so it is lumpy.
>
> **AND THAT PROOF WAS INCOMPLETE, WHICH BROKE THE DUMP FOR AN HOUR.** It showed the cap TRIMMED;
> it never showed the store was still READABLE afterwards. It was not. A store sitting at its cap
> truncated its own dump to **21 records of 3972** -- because a walk starts at the OLDEST record,
> the owner writes records while it walks (a dump records itself, inherently), the count crosses the
> cap mid-walk, and eviction takes exactly where the cursor is. The walk's own termination test is
> "the next sector is the oldest sector, so I have been all the way round", which an evicted cursor
> satisfies, so the reader was told the dump had ENDED NORMALLY. Checking the mechanism changed and
> not the operation it serves is the same error as asserting a value instead of a delta.
>
> **THE FIX TOOK TWO GOES, AND THE FIRST ONE MEASURED CLEAN ON THE HOST AND CHANGED NOTHING ON
> HARDWARE (23 records of 4006).** There are **two independent walkers** of this store: the console
> dump, which is the recorder's own and which `dump.active` reports; and the OVER-AIR dump, which
> belongs to the node layer, pages a frame at a time with its cursor in an `iotdata_node_partial_t`,
> and never passes through the recorder at all. The first fix held the cap around the console walker
> -- the one that was not in the measurement.
>
> **AND THE HOLD IS RECOMPUTED FROM STATE EVERY TICK, NOT REFERENCE-COUNTED**, via a predicate the
> app installs (`iotdata_node_diagnostics_walking_set`; the relay answers
> `paged_subject != NODE_PAGED_IDLE`). Reference counting is the obvious design and the wrong one:
> an over-air walk can be ABANDONED -- the gateway just stops asking for pages -- so a hold taken at
> the start would never be dropped and the bound would be silently gone for the rest of the boot. A
> predicate asked every tick can be wrong for at most one tick.
>
> **WHAT THE HOLD CANNOT DO**, and the entry should not be read as claiming: it does not stop the
> PARTITION wrapping. If a walk is slow enough and the writing heavy enough that the head comes all
> the way round, those records are genuinely gone, and I.11's "short" reporting is the honest answer.
>
> **TWO MORE BUGS THE HOST TEST CAUGHT**, which is what it is for: (1) skipping the erase on cap
> eviction was WRONG -- the wrap path also discounts a sector's records when it advances over one, so
> a sector left intact got subtracted TWICE and `count` drifted from the truth; sectors behind
> `oldest_sec` must be erased because the accounting says they are empty. (2) The invariant
> `count == readable`, which the wrap case has always asserted, now has a cap case asserting it too.
> The test is self-calibrating (fill unbounded, measure what the partition holds, size the cap from
> that) after a first version guessed the cap from one record's length, got the whole partition, and
> "trimmed to 1 record" while calling it a pass.

**AND I.32 PUT THE URGENCY BEHIND IT, after I had argued it away.** I wrote here that a cap mattered
less once (a) was fixed, because a large store would make a dump long rather than deafening. I.32
says the dump takes out the GATEWAY's control plane for its whole duration -- so **outage length is
directly proportional to store size**, and the cap is back to being the lever that bounds it.

**AND THE STORE GROWS BY ITSELF, MEASURED TODAY: 4335 records this morning -> 15325 by afternoon,
roughly 5000 per dump**, because a dump writes its own instrumentation while it reads. So each
measurement lengthens the next one's outage. That is a feedback loop with no ceiling in it, on a
store whose cap is compiled out.

**WHAT IT COST:** a system-suite item (`node.diagnostics/the_filter_decides_what_is_stored`) failed
with "the store did not clear", which reads like a broken clear and was not one. Three things fall
out of that, all recorded in `iotdata-testing/doc/node.md` as findings 50-52: `diag_clear` confirms
by `count == 0`, which a continuously-recording node never reaches; the suite has no guard against
being handed a node with a backlog far outside what its items assume; and **the same file also fails
intermittently for a reason that is NOT this one** -- a different item each run, never reproducible
in isolation, three hypotheses tested and disproved. Only the count=13365 failure belongs to this
entry. Do not let it absorb the others.

## I.31 The relay reimplements the node layer, so the platform's counters are dead there -- and STATUS was pointed at them -- **DEFECT FIXED 2026-12-08**

**FOUND BY THE HARNESS, NOT BY READING IT (2026-12-08).** P.3's state capture fired on its first
real failure and put the relay's counters next to the gateway's own view of the same instant:

    relay   node: rx=0 requests=0 reports=3 reports_failed=0 commands=0 unknown=0 refused=0 ignored=0
    gateway netw: F1B relay rssi=-28dBm age=58s tx=840(gap=426,1.8/min) beacons=176 fwd=633(1.3/min)

`rx=0` on a node that has transmitted 840 frames and forwarded 633 is not a contradiction -- they
are two layers -- but **nothing in either line says so**, and that is the defect. `node_state_t`
(the relay's mesh engine, `relay_node.h:173`) and `iotdata_node_t` (the platform node it drives,
held as `inode`) each carry `stat_rx stat_requests stat_reports stat_commands stat_unknown` plus
`stat_reports_failed` and `stat_refused`. **Five names identical, two layers, one verb.**

**WHAT THIS COSTS, and it is three things:**
1. **A reader cannot tell which layer answered.** Same verb, same words, same node.
2. **The platform node's counters are unreachable on the relay.** I.28 added the reader precisely to
   make them readable; `app_console.h:60` answers `node stat` from `s_node` first, so on the relay
   the new reader is never reached. The node with BOTH layers is the only one that can show neither
   clearly.
3. **The test harness anchors on these names.** `counter_of "$line" rx` is name-matched and
   layer-blind, so an assertion written against a sensor reads a different counter on the relay and
   passes or fails for a reason that is nowhere near what it claims.

**AND I.26's `refused` IS ALREADY SPLIT ACROSS THE TWO.** I.28 made the relay's STATUS take its
refusal count from the PLATFORM counter, deliberately, so the wire and the console would not
disagree -- but the console still prints the relay's own. So `refused` on f1b's console and
`"refused"` on f1b's STATUS are two different numbers today, which is the disagreement I.28 set out
to prevent, surviving in the half it did not change.

---

**EVERYTHING ABOVE THIS LINE HAS THE SYMPTOM RIGHT AND THE MECHANISM WRONG, and the correction is
the actual finding. 2026-12-08, same day.** I started to implement (b) -- swap `node stat` on the
relay to answer from the platform node -- and checked, before trusting it, whether the platform's
counters have any VALUE on that node. They do not:

**THE RELAY REIMPLEMENTS THE NODE LAYER, SO THE PLATFORM'S COUNTER SET IS STRUCTURALLY ZERO THERE.**
Eight platform functions increment a counter -- `iotdata_node_on_frame`, `_process_request`,
`_process_control`, `_process_config`, `_process_settings`, `_do_action`, `_report_paged`,
`_window_begin`. **The relay calls none of them.** Measured, not inferred: `grep -c` over
`relay/main/` returns 0 for all eight. It uses `iotdata_node_t` for identity and
`iotdata_node_build()`, and does receive, request, control and report itself in `relay_node.h`.

So this was never "two layers counting the same events, one verb". It is **one live set and one dead
set**, and the relay's is the live one. `node stat` was ALWAYS reporting the only counters that
exist on that node, and swapping it would have printed eight zeros forever and broken every suite
reading a delta through `node_counters()` (test_13@, test_25@).

**AND THAT MAKES I.28 A REAL DEFECT, NOT A WRONG CLAIM.** I.28 moved the relay's STATUS `refused` to
the platform's counter, on the stated grounds that *"the platform's is the one the node layer
increments"*. On this node it is not. So **the relay published `refused: 0` for every refusal it
made**, from I.28 landing until this fix -- which is exactly the defect I.26 exists to cure,
reintroduced on one node by the fix for it.

**IT PASSED ITS HARDWARE CHECK BECAUSE THE BUG AND THE PASS LOOK IDENTICAL.** I read `"refused":0`
off the wire from the real gateway and reported it as proof the field worked. It was 0 because it
can never be anything else. **A zero from a counter that has never moved cannot be told from a zero
from a counter that cannot move** -- which is the whole argument for asserting that a counter MOVES
rather than that it has a value, the rule this suite already states and this check did not follow.

**WHAT ACTUALLY LANDED 2026-12-08:**
- **`relay_node_status()` publishes `s_node.stat_refused`**, the relay's own, incremented in three
  places in `relay_node.h` and the only account of a refusal that node has. The wire and the console
  now agree because they read the SAME number -- which is what I.28 wanted; it named the wrong one.
- **`node stat` keeps the relay's counters and the FIELD ORDER is aligned** to
  `iotdata_node_counters_str()`: `refused` and `unknown` were swapped between the two, so a
  POSITIONAL reader got two numbers the wrong way round between a sensor and this relay. Name-matched
  readers (`counter_of`) were always fine, which is why nothing caught it.
- `ignored` stays last and is this layer's alone -- a frame that is someone else's, offered to the
  hold table rather than answered -- where the platform's eighth is `windows`, which a node that
  never sleeps does not keep. **`mesh stat` was built and then removed**: with the platform's set
  dead, a second verb would have printed the same numbers twice.

**THE COVERAGE HOLE THAT LET I.28 THROUGH IS STILL OPEN.** `relay_node_status()` is `static` in
`app.c`, so no unit test can reach it, and **no system item asserts that the relay's published
`refused` ever MOVES** -- the one assertion that separates a real counter from a constant. That test
is the honest completion of this entry and is not written yet. Stimulus: `NODE/RESET`
(`IOTDATA_NODE_ACTION_NODE_RESET`) with a wrong identity token, which is refused by name and does
not reboot.

**AND (a), THE DELETION, IS NOW A DIFFERENT QUESTION THAN IT LOOKED.** It is not "delete the
duplicate"; it is "the relay does not use the platform's node layer at all, so should it hold an
`iotdata_node_t` whose counters are dead?" That is **I.10** exactly -- a platform rule not in force
on the relay until written twice -- and it is the real end state. It needs a flash and a decision
about whether the relay adopts the platform's receive/report paths or declares that it does not.

---

**WHAT WAS WRITTEN WHEN THIS WAS FILED, kept because the correction above is only legible against
it:** (b) was to be the cheap half -- `mesh stat` for the relay's set, `node stat` from the platform
-- on the belief that both sets were live and the verb was merely ambiguous.

**THE DECISION THIS STILL NEEDS for (a)** (it was not obvious and should not be guessed):
- **(a) Delete the relay's parallel set** and let the platform's reader answer, moving the two mesh
  fields (`ignored`, and whatever else is genuinely the mesh's) to a `mesh stat`. This is I.28's
  deferred step and the I.10 reduction; it is also the only option that ends the ambiguity rather
  than labelling it.
- **(b) Keep both and name them apart** -- `node stat` for the platform layer, the relay's under
  `mesh stat` -- which is cheap and leaves two counters of the same event in the firmware.
- **(c) Keep both and print both**, labelled. Honest, and the widest line.

**(a) is the one worth doing** and it is the one with a flash behind it, so it is not a tidy-up to
be slipped into another change. The cheap half of (b) -- stop `node stat` meaning two things -- is
available immediately and would make the suite's own assertions mean what they say.

**NOT A REGRESSION AND NOT URGENT.** Both layers have always counted correctly; what is wrong is
that one verb reports one of them and the suite cannot tell. Nothing on the air is affected: STATUS
already takes the platform's number.

## I.32 "A diagnostics dump starves the GATEWAY's control plane" -- PREMISE WITHDRAWN 2026-12-08, it was the measurement

**THE ORIGINAL CLAIM WAS: `ctrl=0` for six straight minutes during a dump, no node reachable while
any node dumps, a fleet-wide control-plane outage. Every part of that is now disproved, by better
measurements taken the same day. The entry is kept rather than deleted because what went wrong with
it is more useful than what it claimed.**

**FIRST, `ctrl=0` WAS THE WRONG COUNTER.** The `ctrl=` inside the stat line's `mesh{...}` group is
`mesh_stat_total(mesh, false)` -- mesh CONTROL FRAMES ON THE AIR. It has nothing to do with operator
requests arriving off MQTT. Reading it as an arrival count is what the whole entry rested on.

**THE REAL INSTRUMENT DID NOT EXIST, AND NOW DOES.** `ctrl_state_t` has counted `stat_req_rx` and
`stat_req_bad` since it was written -- bumped on the FIRST line of the MQTT callback, before any
parsing -- and nothing could read either but a unit test. So "did the operator's request reach this
process at all?" had no answer from outside it. The gateway's stat line now carries
`ctrl{req=N, bad=M}` beside `mqtt{up}` (totals pushed down from ctrl, since the include order makes
ctrl the upper layer; `stat_set_ctrl_counts`). Validated against a known input first: three asks on
a quiet bench gave `req=2` then `req=1`, summing to exactly three, then `0`.

**AND WITH IT, THE ANSWER IS THE OPPOSITE OF THE CLAIM. During a dump, requests arrive, parse,
stage, and go on the air:**

    during a dump, 3 asks:   ctrl{req=1} ctrl{req=2} ctrl{req=1} ctrl{req=0}   = 4 arrivals,
                             which is the dump request plus all three asks. bad=0 throughout.
    the gateway's own log:   ctrl: vers target=F1B ... (staged 1)   -> node: down -> F1B
                             ctrl: stat target=F1B ... (staged 1)   -> node: down -> F1B
                             ctrl: cont target=F1B ... (staged 1)   -> node: down -> F1B
    a discriminated ask
    mid-dump:                ANSWERED, and the relay's own rx moved by 1

**SO WHY DID THE ASKS LOOK UNANSWERED?** Dedup, twice over, and both times mine. The first probe
sent three IDENTICAL `vers` asks, which are one request (I.8). The second sent three DIFFERENT
subjects -- but the same three the idle BASELINE had sent four minutes earlier, and a relay-held
frame is deduped for a DAY, so all three went out marked `duplicate`. The gateway logs the word. The
fix is `--again`, which mints a discriminator so the frame is new by construction at every layer:
I.8's own RESOLVED half documents that a judged-duplicate down frame is **sent anyway**, so dedup at
the gateway was never the reason for silence either.

**MEASURED 2026-12-08 (evening), AND THE ANSWER IS THAT A SATURATED NODE IS DEAF -- WHICH IS
NEITHER WHAT THIS ENTRY CLAIMED NOR WHAT IT THEORISED.**

    idle control, first:        1 discriminated `vers` -> ANSWERED, rx 0 -> 1, requests 0 -> 1
    saturation:                 23.4/min sustained for ~25 min (gaps cluster at 1s within a burst
                                and 4s between -- I.30's burst-of-4 plus its 3s yield, visible)
    during it, 15 asks:         5 then 10, every one discriminated (`--again`)
    the gateway's own log:      15 staged, 15 `node: down -> F1B`. EVERY ONE WENT ON THE AIR.
    replies:                    ZERO
    the relay's own counter:    rx 3 -> 3 across all fifteen, while reports went 634 -> 1086

**SO THE FRAMES REACH THE AIR AND NOT THE NODE'S LAYER, and the servicing-order theory is refuted
rather than supported.** Servicing order says the node RECEIVES and deprioritises; `rx` says it
never received. That counter is not taken on trust -- it is the shape that produced this entry's
original error, and the relay reimplements the node layer (I.31), so it was validated against a
known input after a reboot zeroed it: one answered ask at idle moved it 0 -> 1. 15 misses at even
70% radio-busy is 0.5%; this is systematic, not collision loss.

**WHAT I.30 BOUGHT, EXACTLY.** Its yield's own comment says it leaves "the scheduler alone", and
that is what it hands back: the BUILDER pauses, the radio does not. The same file records that a
saturated queue refuses three quarters of a long dump's frames (1140 of 1502) -- so a gap in
building, with chunks still queued, is not a gap on the air. **Pacing the builder does not make the
node listen.** Whether the fix is a yield that drains the queue to empty, or an accepted rule that a
dumping node is reachable only through a local door, is a design decision and Matt's to make.

**AND THE COMMAND THAT WOULD STOP IT CANNOT GET IN.** `ACTION_DIAG_BBOX_CLEAR` travels over the
air, and the air is what the dump closes -- so the one verb that ends the condition is the one the
condition blocks. Ending this measurement took `boot` at the relay's console. A saturated dump is
therefore UNINTERRUPTIBLE except locally, which is an operational fact worth knowing before a
remote site runs one.

**A SECOND FINDING, UNLOOKED FOR: THE DUMP FEEDS THE STORE IT IS WALKING, HARDER THAN ITS TEST
IMPLIES.** With `filter=off` the recorder logs its own radio traffic, so during the walk
`inserted` reached **3464** -- about SIX records written per frame transmitted, against roughly
eleven consumed. `count` sat at its bound (3972..4006 against bound=4000rec) evicting as it went,
and the walk ran ~25 minutes, well past the 16 that 4000 records at 23/min implies.
`node.diagnostics/a_dump_does_not_outrun_itself` asserts a dump "reads faster than it writes" and
it does -- but the margin is ~2:1, not the comfortable ratio that wording suggests, and it is 11:1
only when something is filtered. Worth a look before CONTENT transfer adds traffic of its own.

**WHAT WAS STILL UNMEASURED BEFORE THAT, and what this entry was good for.** The one valid mid-dump
ask was answered while the dump was running at **~9 packets/min**, during its ramp -- not at the
**23/min** saturation seen for half an hour on a 15000-record store. So *"a node is reachable during
a dump"* is established for partial load and **not** for a saturated one. That is a narrow, cheap
measurement now that `ctrl{req}` exists: dump a large store, wait for 23/min, then one discriminated
ask. Until someone does it, nothing here supports a design change, and the servicing-order theory
has no evidence behind it at all.

**WHAT MADE IT FINDABLE, and it is the second time today.** The first two attempts at this
measurement were invalid: three IDENTICAL `vers` asks, which dedupe to one request (I.8), so
`rx=1 requests=1` was a constant I twice read as a result. The fix was three DIFFERENT subjects --
and then the control measurement I should have taken first, *does the probe work with nothing
running*, which took one command and would have caught it immediately. **A probe with no idle
baseline is not an instrument.**

## I.33 -- the first full run after a day of fixes: 4 failures, 0 of them firmware -- **ALL SIX FIXED AND VERIFIED 2026-12-09**

> **WHAT THE RUN ACTUALLY PROVED.** 103 items, 30 suites, 5 suites red. Not one defect was in the
> firmware. Every single failure was a TEST ASSERTING SOMETHING THE SYSTEM NEVER PROMISED, and the
> six fixes are all on the test side:
>
>     A  _control_read's retry   "somebody answered" taken for "MY node answered"
>     B  sensor silencing        no reply taken for a node silenced
>     C  FRX diagnosis           an empty console report taken for an empty store
>     D  FRX station            a down frame asked to name its SENDER
>     E  config written scope    a write of the value already there taken for a write that MOVED a row
>     F  sensor config read      a duty-cycled node expected to answer the first ask
>
> **AND ONE OF THE FIVE RED SUITES WAS MINE**, made that same afternoon: a `have_nodes` guard
> inserted at the top of an item whose `sensors` variable is assigned 35 lines down. `set -u` killed
> it and it recorded ZERO checks -- in a sweep whose whole purpose was to stop items passing while
> asking nothing. Six real assertions went unrun for a day. See friction P.18; the lint now knows
> the three guard idioms instead of one.
>
> **D IS THE DEEPEST AND IT COULD NEVER HAVE PASSED.** The item asserted "TWO INDEPENDENT accounts
> agree on who sent it" and demanded the gateway's station in the FRX record. NOTES_DIRECTIONALITY
> is explicit: the header is `variant(4) | station(12) | sequence(16)`, there is deliberately **no
> addressing pair**, and downstream `station` is the **target**, never the sender. The test described
> a frame format this project chose not to have. It now asserts what the header does carry -- the
> DUT's own station, which only a down frame addressed to it can produce -- and passes: `names
> 0xF1B ... the target, never the sender`.
>
> **F IS THE CRUELLEST.** The suite's setup reads each sensor and drives THE FIRST ONE THAT ANSWERS;
> sensor2 answered, was chosen, and the very next item asked the identical question and got nothing,
> so the suite reported that a sensor which had just answered "did not answer". Measured by hand on
> station 0x153: ask 1 undiscriminated answered, ask 2 byte-identical got NOTHING, ask 3 with
> `--again` answered. The read is patient now (up to nine attempts, discriminated after the first).
>
> **THE FIRMWARE WAS RIGHT EVERY TIME, and two of these nearly became bug reports against it.** The
> written scope "was broken" until the bench showed it answering correctly for a write that moved a
> row. The sensor "was silenced by a write of 0" while it was on the air at `age=0s`, and with a
> patient read the item now passes on its STRONGEST branch -- `the row refused 0 and still holds what
> it had` -- which is the safety property the range exists to provide, asserted directly.
>
> **VERIFIED:** node.version_offered, node.config, node.diagnostics, node.sensor and
> content.manifest_command_over_air all re-run green after the fixes.
>
> **STILL OPEN, AND IT IS A DESIGN CALL FOR MATT** (held deliberately rather than taken at 1am): make
> the discriminator a DEFAULT in `node_asks` and the control helpers, so an item opts OUT of being
> deduplicated. It would have prevented A, E and F's shared mechanism in one edit instead of three.
> Only 9 files call those helpers, but `node.discriminator` and `node.sensor` depend on dedup
> STAYING ON -- their claim IS deduplication -- so inverting it needs a full suite run to validate.

## I.33 (as first recorded) -- three suite items assume a down frame they send is UNIQUE

**FOUND BY THE FIRST FULL RUN AFTER A DAY OF FIXES (2026-12-08/09): 103 items, 4 failures, 0 of
them firmware.** Three of the four are one mechanism, and it is the mechanism I.31 and the
`--again` discriminator exist for -- reached from the other side. A node IGNORES a down frame
identical to one it acted on inside its window (30s at the target; a relay holding one for a sleepy
node remembers for a DAY). An item that sends an undiscriminated frame therefore passes alone and
fails in sequence, which is the worst shape a test can have: it blames the firmware, it blames a
different subsystem each time, and re-running the item ALONE makes it green.

    node.version_offered/on_change_never_fires        `node: down -> F1B (9 bytes, duplicate, request)`
    node.config/config_written_scope_shows_what_moved `(11 bytes, duplicate, config)` -> `"rows":[]`

THE SECOND ONE IS THE INSTRUCTIVE FAILURE. The write never acted, so the written scope correctly
reported nothing, so the item declared the written scope broken. A test that cannot tell "my frame
did not act" from "the answer is wrong" will always accuse the code.

**THE FIX IS A DEFAULT, NOT A SWEEP.** Hunting instances found three today and will find more:
every item that sends a frame is a candidate, forever. `node_asks` and the control helpers should
carry a discriminator BY DEFAULT, so an item has to opt OUT to be deduplicated, and the few items
whose claim IS deduplication (all of `node.discriminator`) say so explicitly. That inverts the
default from "silently flaky unless the author remembered" to "correct unless the author asked for
the other thing".

**AND THAT PROPOSAL IS REFUSED AS WRITTEN -- 2026-12-13.** Two reasons, the second of which arrived
three days after this entry:

- **`iotdata_node_down.h` already argues it out**: *"NEVER ADDED AUTOMATICALLY. An originator that
  discriminated every frame would defeat every table here: a flood would not terminate, because no
  relay could recognise its own copy coming back, and a sleeping node would be handed four copies of
  one command."* Matt's position is the same (2026-12-13): *"i generally don't favour any automatic
  use of discriminator ... it breaks deduplication and other things."*
- **I.56 is the measured cost.** A blind downlink sent twice, the second copy ACTING minutes later on
  an item that had moved on. Discriminating by default would make that four distinct copies instead
  of one, on every sleepy node, for every helper.

**THE RULE THE EVIDENCE SUPPORTS IS NARROWER: a first attempt is never discriminated, every retry
always is** -- which is the operator saying *that did not land, genuinely try again*, and is exactly
what `_air_tell` already does (`[ "$try" = 1 ] && again="" || again="--again"`). So what is left of
this remnant is **an audit of the harness helpers that retry WITHOUT following that rule**, not a
change of default. Harness only: no firmware, no wire change, and `node.discriminator` keeps its
explicit bare sends because deduplication is its claim.

**HELD, with I.58's gate**, because the two are one question asked at two layers and Matt is thinking
about the pair: whether a repeat should be distinct by default, in the harness (here) and on the
holder's answer path (I.58). The harness case is the easier half -- a test harness retrying IS the
operator -- but deciding it alone is how the two end up inconsistent.

**THE FOURTH FAILURE IS A FALSE ALARM AND IT IS WORSE THAN A BUG.**
`node.sensor/the_policy_cannot_be_silenced` writes SEND_MASK=0 to a sleepy sensor, gets no answer,
and reports *"the sensor stopped answering after a write of 0 -- which is the failure this range
exists to prevent"*. The sensor was on the air throughout (`57D ... age=0s`), the row's range is
declared `min 1` and so cannot accept 0, and `refused=0` says nothing was refused because nothing
arrived -- a sleepy node gets ONE blind attempt. The item cannot distinguish three outcomes and
names the most alarming one. An item that reports a field-safety failure must prove it saw one:
check the node is transmitting before concluding it was silenced.

**AND ONE THAT STILL HAS NO ESTABLISHED CAUSE**, recorded as unknown rather than guessed:
`node.diagnostics/the_frames_it_hears_are_recorded` found no FRX record. Reproduced by hand
afterwards on the same node and it WORKS -- filter include(1), clear to 0, one `vers` ask, then
`count=5` with 3 records matching the item's own grep. So recording, filtering and rendering are
all sound and the item's logic is right. Two credible candidates remain and the captured state
cannot separate them: a lossy console read returning empty (the USB-JTAG console drops what
overruns its rx ring, which a multi-line `diag` report can), or a first page still holding the
previous item's records. The item should assert `diag stat`'s count BEFORE reading records, and say
"the console read came back empty" when that is what happened, rather than accusing the recorder.

## I.34 A content advertisement the radio REFUSED is accounted as if it aired, and eight of those silence an offer nobody ever heard — **FIXED 2026-12-10**

**FOUND 2026-12-09, by writing the first unit test `iotdata_node_content_control_readvertise()` has
ever had.** Not found by reading the code -- a by-function audit of the content module named the
function as untested (friction P.20), and the test written to close that gap failed the moment it
was pointed at a radio that says no.

**THE CHAIN, all current code.** Both apps call this once per content tick and log only its non-zero
return (`relay_node_content.h:146`, `iotdata_gateway_node_content.h:163`):

    const uint32_t said = iotdata_node_content_control_readvertise(now_ms);
    if (said != 0u) ESP_LOGI(..., "content: %06x re-advertised", said);

1. `manifest_due()` names an offer whose cadence has come round (`READVERTISE_S`, **12 hours**).
2. `manifest_advertise()` builds the frame and then **commits the whole state change** --
   `generation++`, `advertised_ms = now`, `told++`, `stat_advertised++`, and a sidecar write to the
   store (`iotdata_node_content_manifest.h:828-852`).
3. Only THEN does `readvertise()` hand the bytes to `originate()`. It returns false.
4. `readvertise()` returns 0. The commit stands. The caller logs nothing.

**WHAT IT COSTS.** `READVERTISE_MAX` is **8**: after `told` reaches it, `due()` skips the row for
good -- deliberately, and correctly, because "a cap on SAYING is not a revocation". So every refused
frame permanently spends one of an offer's eight lifetime originations, and the next attempt is
twelve hours away. Eight refusals and a node stops volunteering an object it is still holding and
will still serve to anyone who asks -- except that nothing CAN ask, because an advertisement is not
requestable (there is no "send me your manifest"; see `test_re_origination_is_what_keeps_an_offer_discoverable`).
That is four days of calendar time, and the only trace is `stat_advertised` reading 8.

**THE REFUSAL IS ORDINARY, NOT EXOTIC.** On the relay `originate` is `node_downstream_originate()`,
which returns false as soon as `buffer_acquire()` yields `BUFFER_NONE` (`relay_node.h:1100`) -- pool
exhaustion. A paged diagnostics dump is exactly what exhausts that pool, which is I.30's whole
subject. The two features are independently correct and meet badly.

**WHY THIS READS AS AN OVERSIGHT RATHER THAN A DECISION.** The commit site already reasons about
this hazard one step in, immediately above the bump:

> Only once the frame is actually built: a bump spent on a manifest that would not fit the buffer
> would make the next one look like a refresh of something nobody ever heard.

The BUFFER case was carried through. The TRANSMIT case is the same sentence one layer out, and was
not.

**STATE: FIXED 2026-12-10, and by neither of the two candidates above.** Both were framed around
the commit, and the commit turned out to be right: `advertise()` must commit at BUILD time, because
the generation and the bytes have to agree and nothing below it knows whether a radio will take the
frame. What was wrong was not WHEN the state changed but WHAT survived a refusal.

So the fix separates the two things the commit conflates:

  **a generation SPENT** -- `generation`, `advertised_ms` -- stays spent. That value went into bytes
  which may already be half out of a buffer, and re-using it on the next tick is the one outcome
  actually worth avoiding. Four bits wrapping at sixteen is cheap, and the operator path's own
  comment had already said so.

  **a statement MADE** -- `told`, `stat_advertised` -- does not. Nobody heard anything. Eight
  statements against a twelve-hour cadence is the expensive counter, and the only one that is
  terminal.

`iotdata_node_content_manifest_untell()` takes back exactly the second pair, and the glue calls it
on a refusal. It is the narrow counterpart of `retell()`, which already existed for the operator
path -- so the vocabulary for "that did not count" was half built already. It needs **no store
write**: the sidecar holds the wire form, generation and expiry, and neither moved; `told` has
always been RAM-only, so a restart starts a run from the top regardless.

Three details worth keeping:

  * the **cap crossing** fires `stat_toldEnough` once as `told` reaches MAX, so stepping back over
    it has to un-fire it, or one fleet that stopped listening would be reported as two.
  * `told` **saturates** at 0xFF in a build with the cap off, where `advertise()` skips its own
    increment -- so `untell()` skips the decrement there too, rather than inventing a statement to
    take back.
  * **the operator path untells as well** (`content-advertise`). Its existing comment accepts the
    cost of a spent generation, which `untell()` does not touch, so there is no contradiction -- but
    an operator told "could not be put on the air" must not then read `advertised` as though it had.

**WHAT WAS DELIBERATELY NOT DONE:** widening `READVERTISE_MAX`, which would have traded a silent
permanent failure for a slower one.

**THE TEST NOW HOLDS THE FIX DOWN.**
`test_node_content_lifecycle.c::test_a_refused_transmission_does_not_spend_a_statement` -- renamed
from `..._is_counted_as_an_origination`, which is what it asserted while this was open. Nine of its
eleven assertions fail with the cadence `untell()` removed (the two that do not are true either way
and correctly so), and the last two alone fail if `untell()` is mis-wired to run on SUCCESS too --
so both halves are load-bearing: the correction happens, and it does not overshoot. Its sibling
`test_the_readvertise_cadence_glue` covers the function's other four paths, which were all correct.

## I.35 The gateway's content store went on reading a file it had already replaced, and said the checksum agreed — **FIXED 2026-12-10, found on the bench**

**FOUND 2026-12-10, by a system test written that morning for a different reason.** Suite 21's
rule -- "replacing the bytes under an offer withdraws it" -- had only ever been asked of the relay.
A twin item put the same question to the gateway, whose store is a plain directory, and it failed.

**WHAT WAS MEASURED, on the bench, with waits between each step so nothing could overlap:**

    plant 96 bytes (md5 6173bfcf...)   ->  content-manifests: crc64 0x689C9F86EB196714
                                           content-validate:  crc64 0x689C9F86EB196714   agreed
    overwrite with 96 DIFFERENT bytes  ->  md5 on the box is now ebd77059...
    ask again                          ->  content-validate:  crc64 0x689C9F86EB196714   STILL
                                           content-advertise: "advertised to FFF (31 bytes)", gen 3

So the one verb whose entire job is to re-read the bytes and check them returned an answer about
bytes that were no longer there, and the node then put a description of them on the air.

**THE MECHANISM.** `_filestore_linux_read()` keeps the last-read file open so a chunked download
does not pay an open per range, and closes it only when a DIFFERENT id is asked for. Two things
then hide a replacement:

  * **in place** (`cat > file`, a shell redirection, a `cp`): the inode is unchanged, so only
    stdio could hide it -- and it did. 96 bytes sat wholly inside a 4KB buffer, so `fseek(0)` was
    answered by moving a pointer inside that buffer and the file was never read a second time.
    This is the case the bench hit.
  * **by rename** (`mv new old`, which is how a careful operator avoids a half-written object): the
    old inode is unlinked but our fd keeps it alive with its contents intact. No amount of
    unbuffering helps; the handle is simply on a file the store no longer has.

**WHY IT WAS ONLY THIS BACKEND, AND ONLY THIS WAY IN.** Every write path the module owns calls
`_filestore_linux_release()` first -- `create()`, `destroy()`, `rename()` -- so an insert through
the node was always safe, which is why the relay can never reach this: its console insert goes
through `create()`, and nothing else on an esp32 can write SPIFFS at all. The gateway's store is a
plain DIRECTORY and that is not an abuse of it, it is the reason a directory was chosen over a
flash image. An operator's `scp` is the ordinary way an object gets replaced there.

**THE FIX, both halves mutation-proved.** `setvbuf(fs->rd, NULL, _IONBF, 0)` on the handle, so
there is no buffer for an in-place rewrite to hide in; and `fs->rd_dev` / `fs->rd_ino` recorded at
`fopen` and compared against a `stat()` of the path before the handle is reused, so a rename is
caught. An `fstat` that fails records 0/0, which cannot match a real file -- unknowable is not
assumed-good. The handle is still kept, because a sequential walk of one object is exactly what a
transfer does; what changed is that the cache is now honest rather than absent.

**WHAT IT WOULD HAVE COST IF IT HAD LIVED ANOTHER WEEK.** This is the read path TRANSFER serves
ranges through. A gateway with one content object holds that handle open indefinitely -- nothing
else is ever read to displace it, and only a process restart clears it -- so a chunk server built
on top of it would have served a stale object's bytes to the whole fleet under a manifest
describing them, and on the OTA path those bytes are a firmware image. The hash check at the far
end would have caught it and thrown the transfer away, repeatedly, which is the exact failure §3's
withdraw-on-replace rule exists to prevent: "a failure that looks like a bad radio and is not one".

**AND A SECOND, SMALLER THING THE SAME ITEM FOUND.** `offer_advertise()`'s mqtt branch in
`lib/channel.sh` used `_control`, which publishes and returns, so it handed its caller the REQUEST
and never the node's answer -- a test polling for a refusal reason could not have seen one however
long it waited. The console branch beside it returns what the node said. Both existing callers were
on the console, and suite 25 -- which does want the answer over mqtt -- reached PAST the helper to
`_control_read` to get it, which was the tell nobody read. A branch no test takes has no verdict on
it. Fixed to `_control_read`; no existing caller changes behaviour.

**REGRESSION GUARD:** `test_node_filestore_linux.c::test_bytes_replaced_underneath_it`, which
drives both replacement routes against a real directory. Removing the `setvbuf` fails the in-place
assertion only; removing the dev/ino comparison fails the rename assertions only.

## I.36 A UART that OVERFLOWS says nothing, and twice in one day that silence cost hours -- **OPEN, tracked for later (Matt, 2026-12-10)**

ESP-IDF raises `UART_FIFO_OVF` (the 128-byte hardware FIFO filled before the ISR drained it) and
`UART_BUFFER_FULL` (the ring buffer filled before the app read it) as `uart_event_t` values. We read
neither, so a frame lost to either cause moves NO counter anywhere in the system.

**That silence is the common thread through both of 2026-12-10's bugs.** The 119-byte tear
(frames cut at a constant size because the FIFO thresholds never fired against an E22 pacing bytes
at the AIR rate) and the flash-write deafness (the UART ISR living in flash-backed cache, unable to
run while a flash write disabled it -- 50% of frames lost on a relay whose blackbox recorder wrote
every frame it heard) both presented as content transfers that stalled while every counter in the
content layer reported health: `asked=1 served=1 chunks=6 skipped=0 stale=0 broken=0`. Hours went
into the TRANSMITTER because nothing pointed at the receiver. What finally found it was a throwaway
flood instrument carrying its own sequence numbers -- i.e. an instrument built from scratch to
supply the count the driver already knows and discards.

**IT IS NOT A FREE READ, which is why this is an issue and not a one-liner.** `d_hardware_uart.h`
installs the driver with no event queue at all:

```c
uart_driver_install(port, rx_buf_size, tx_buf_size, 0, NULL, ESP_INTR_FLAG_IRAM);
/*                                                  ^  ^-- no queue handle
                                                    \---- queue size 0 */
```

So the events are not merely unread, they are never delivered. The work is: give the install a real
queue, find a drain point (a task, or a poll from a loop that already runs), and keep two saturating
counters per port. The drain must not become a new way to be late -- a queue that fills is itself a
silent loss, which would be this issue recursively.

Worth reporting where the existing counters are read, so an overflow shows up beside the content
layer's own figures rather than needing a separate look.

RESIDUAL: ~8% frame loss remains under a two-node flood after the IRAM fix, against a gateway that
independently reports ~14% end-to-end bench loss -- so the residual may simply BE the bench. There
is no counter behind it either way, which is the point of this issue.

## I.37 The re-ask could never be answered in time: a transfer's retry path was five seconds short of useless -- **DEFECT FIXED 2026-12-11**

A content transfer paces its retry on `quiet_ms` and re-asks after **25s** of silence
(`RELAY_CONTENT_REASK_S`, in the relay application). The store abandons an insert that has taken no
bytes for **30s** (`IOTDATA_NODE_CONTENT_INSERT_TIMEOUT_S`, in the platform's content module). The
two numbers lived in headers that cannot see each other and nothing compared them, so the answer to
a re-ask had five seconds to arrive -- against a holder that drains its down queue on its own tick
with 6-9s of jitter, which is the relay's OWN comment three functions away.

So the retry path, which both headers reason about at length and which the host suite exercises
through a simulated clock, **could not fire in time once on real hardware.** One lost frame ended a
transfer outright, and the only recovery was a human typing `cont fetch` again.

**MEASURED, not reasoned.** Offer the relay an object and then delete the bytes from the holder, so
no answer can ever come, and watch the requester's own counters:

```
## t=0   content: fetch 001014 -- ok
## t=7   fetching 001014 0/128 bytes, attempt 1, asked=1 served=0 chunks=0 skipped=0 stale=0 broken=0
## t=21  fetching 001014 0/128 bytes, attempt 1, asked=1 ...
## t=28  fetching 001014 0/128 bytes, attempt 2, asked=2 ...      <-- the re-ask
## t=36  content: nothing in flight                               <-- the store gave up at ~30s
```

Four healthy counters and no object, which is the same signature as the tear and the deafness
(I.36) and is why this is filed beside it: **every layer reported success at what it was
individually responsible for.** The requester asked twice, as designed. The store reclaimed a
stalled slot, as designed. Nothing was responsible for the relationship between them.

**THE FIX IS A PER-INSERT TOLERANCE, because one number cannot serve both feeders.** A console
upload is a continuous paced stream, so 30s of silence means the cable is dead and the slot should
go back quickly -- short ON PURPOSE, so the uploader's own retry can start a fresh insert instead of
being refused by the dead one. An over-air transfer is a conversation, where 30s of silence means a
re-ask is in flight. `insert_begin` therefore takes a `stall_s`, 0 asks for the cable default, and
`iotdata_node_content_transfer_begin` passes its own. A parameter rather than a setter called
afterwards: a setter can be forgotten, and the symptom of forgetting it is the silent failure above.

**AND THE RELATIONSHIP IS NOW A STATIC ASSERT**, in the one module that can see all three numbers:

```c
_Static_assert(STALL_S >= 2 * REASK_S + ROUNDTRIP_S,
    "a transfer's quiet tolerance must admit two re-asks AND the round trip each one needs");
```

25s re-ask, 20s round-trip allowance (the HOLDER's tick, not the air -- sizing it from airtime at
2.4 kbps is the mistake that produced the 5s window), 90s tolerance, two retries. Two and not one
because the residual frame loss on this bench is ~8% and the exchange has two frames in it.

The relay's own constant is now an alias for the asserted one rather than a second opinion about it.

**WHAT THIS IS THE SEAM FOR.** The agreed transfer policy carries a `stall_hours` of its own -- the
outer bound on a whole transfer, "fail if no progress for three days". That is a different quantity
from this one, which bounds the store's patience with a single insert; when the policy lands it
supplies this value per transfer and nothing else has to change.

**HOW IT WAS FOUND**, worth recording because it was not found by a test: by reading the two
constants while sizing the timeouts of a suite that fetches four objects in a row. At ~8% loss per
frame that suite would have failed about one run in three, and every failure would have read as a
dropped frame or a radio fault -- which is what the last two days of these have all looked like.

## I.38 `esp32-tool` sent a console verb the nodes stopped having, and the node's own help text named the same dead word -- **FIXED 2026-12-11**

The console vocabulary gives every node TLV ONE four-letter verb: `recv`, `vari`, `ctrl`, `diag`,
`cont`, `requ`. An application translates its own verb into the CONTROL vocabulary's longer spelling
before dispatching -- the relay's `cli_cmd_cont` does this, and its comment says why: comparing
against the console's word downstream is what made `cont fetch` fall through to the vocabulary, find
no `content-fetch` and answer with the help.

`esp32-tool` sits UPSTREAM of that translation and was sending the downstream word:

```
$ esp32-tool command -p /dev/ttyACM0 -r 'content insert'
unknown command 'content' (try 'help')
$ esp32-tool command -p /dev/ttyACM0 -r 'cont insert'
content insert <id> <bytes> <crc64>          <-- and the USAGE names the dead word too
```

So every cable upload failed, and the harness reported *"could not put f1b001 onto 'relay' in three
tries -- content insert: the node did not accept it"*, which reads as a device refusing a file.

**WHY IT SURVIVED: no test took that path.** The only cable uploads in the system suite are in the
manifest suites; the transfer work this week inserted into the GATEWAY instead, which is a file copy
over ssh and touches no console at all. The first manifest suite to run after the console
unification caught it immediately -- it was run on 2026-12-11 only because the per-insert `stall_s`
of I.37 had touched the console upload's caller and that path was the one thing the day's bench work
had not exercised. **A path no suite exercises has no verdict on it** (friction P.21), and the
corollary for tools is that a tool is a path.

**THIRD INSTANCE OF ONE PATTERN.** A second table of names living outside `iotdata_node_control.h`
rots at a rename and fails at the far end: the gateway control tool's JS `COMMANDS` table (twice,
guarded since 2026-10-10 by `check-vocabulary` in `control/`), the relay's own verb table, and now a
Python string literal. Where a static gate is possible it should exist; where it is not, the guard is
running the suite that uses the path.

Fixed both halves: `CONTENT_VERB = "cont"` in esp32-tool with the coupling written down, and
`IOTDATA_NODE_CONSOLE_CONTENT_VERB` in `iotdata_node_console_content.h` so the usage text states the
verb a user types -- the module cannot discover it, because by then it has been translated.

## I.39 A node could be told about four of its gateway's objects at a time, and the refusal was correct -- **GAP CLOSED 2026-12-11**

**WHAT IT WAS.** `IOTDATA_NODE_CONTENT_PER_ORIGIN_MAX` was `(MANIFESTS_MAX + 1) / 2` -- half the
table, four rows of eight -- and it was a BUILD CONSTANT. That is the right shape against the threat
it was written for (one chatty or broken node must not mint ids until the gateway cannot get in) and
the wrong number for the topology this fleet actually has. In a star where the gateway is the only
holder anybody hears from, half the table is reserved for origins that will never use it.

**HOW IT PRESENTED.** `node.content_transfer_many` used exactly four of the gateway's offers, and
its second item could never be given a fifth: `waited 45s over 2 look(s) for: 001013`. Nothing was
broken. The cap was four, the first item had used all four, and the refusal was the module doing its
job -- which is why the test had to be split into a file of its own rather than fixed.

**AND THE REFUSAL WAS INVISIBLE.** `stat_crowded`, `stat_full` and `stat_capped` were incremented at
four sites and read by NOTHING: not `iotdata_node_status_content_t`, not the console, not the
inventory. Their own comment said they existed so that is "a thing to be able to read off a node".
So a correct refusal presented as a lost frame, and an afternoon went into the radio.

**WHAT IT IS NOW.** Four CONFIG rows, filling content's block exactly (0x68-0x6F is eight ids;
these are 0x6C-0x6F, and a fifth row for this subject needs a decision about where the next block
goes):

| row | type | default | |
|---|---|---|---|
| `CONTENT_OFFERS_MAX` | u8 0..8 | 8 | rows this node will fill. **0 means hold none**, not "the whole table" |
| `CONTENT_OFFERS_ORIGIN_PCT` | u8 0..100 | **75** | one station's share **of the configured max** |
| `CONTENT_OFFERS_EXPIRE_M` | u16 | 0 (off) | forget a HEARD offer older than this, whatever it claimed |
| `CONTENT_OFFERS_FULL` | u16 | `OLDEST\|PROTECT_CLAIMED\|PROTECT_HELD` | what to do when a cap bites |

**A PERCENTAGE, AND OF THE CONFIGURED MAX RATHER THAN THE TABLE.** An operator who narrows the total
expects the share to narrow with it, and a percentage is the only form in which one default is right
for a two-row node and a sixteen-row one. 75% of 8 is 6, which leaves exactly TWO rows for everybody
else -- and two is §3's own floor, because one advertiser may offer SEVERAL FLAVOURS of one thing (a
whole image and a patch against it, each its own content id) and a share below two would stop the
endpoint ever having that choice. So the default gives one holder as much as it can while still
leaving a second advertiser the minimum it needs to say one complete thing. Truncating, not rounding:
a cap that rounded up would be wider than asked for.

**ZERO MEANS NONE, AND THAT IS THE ONE DECISION WORTH ARGUING ABOUT.** The other convention -- 0 as
"no limit" -- is used three times in the same file and was what `PER_ORIGIN_MAX` itself used. The
difference is what a MISTAKE costs: if 0 meant "the maximum", an operator typing 0 to mean "accept
nothing" would get the widest setting there is, silently, on the node they were trying to restrict.
Wrong in the permissive direction is the expensive direction -- the same shape as I.26's scope parser
answering an unknown word with the default three groups, WIDER than asked.

**THE RULE IS AN ENUM IN THE LOW NIBBLE, NOT INDEPENDENT BITS.** OLDEST and NEWEST are mutually
exclusive choices of victim, so as two bits they admit `0x3`, a value that cannot be obeyed and would
have to be given an invented meaning. Four bits of enum plus modifier flags above is the VARIANT
key's shape and leaves thirteen rules and ten modifiers spare. **An unrecognised rule reads as
REFUSE**: a config value is operator input, and the conservative answer to "I do not know what you
asked for" is to keep what we have.

**WHAT THE VICTIM RULE IS NOT.** §9 gives the module the choice by least-recent DEMAND, and demand is
a signal the requester supplies and nothing here supplies yet. That is why the refusal path used to
carry *"NO EVICTION POLICY, deliberately"*. The reasoning was right and is unchanged; what changed is
that doing NOTHING turned out to have its own cost, and that re-origination gives a signal which is
not demand but is not nothing: §3 REQUIRES an advertiser to re-state a live offer, so `stated_ms` is
"when somebody last took the trouble to say this is still true". **Demand-ordering remains the better
rule and remains unbuilt.**

**TWO HALVES, AND THE SECOND IS THE ONE THAT MAKES IT A CAP.** Admission decides what gets in; the
TICK trims a table that predates the policy. Without the second, narrowing a cap on a node already
holding more would do nothing until those rows aged out on their own -- a node told to hold three
would sit on eight and the operator's instruction would read as ignored. A trim always has an order
(OLDEST where the policy gives none), because "do not evict to let a new offer in" is an answer an
operator is entitled to give and "do not obey the cap I just set" is not an answer to that question.
**Never our own rows, either way**: what we advertise is withdrawn by withdrawing it.

**THE BROOM IS CLAMPED AT RECEIPT AS WELL AS SWEPT AT THE TICK**, and that is not belt-and-braces:
`iotdata_node_content_manifest_remaining_m` is a question about a ROW, asked in a dozen places
including four applications' log lines, and it has no table to consult. Clamping at receipt writes
the policy's life INTO the row, so every figure a reader sees is already the effective one. The tick's
own check is what makes a SHORTENED policy bite rows already held. Together they leave exactly one
window where a reported figure can exceed the policy: a row that arrived under a longer broom,
between the change and the next tick. Widening that accessor across four apps to close a one-tick
window would cost more than it buys. The two counters say which clock took a row -- `stat_expired`
when the offer ran out of the life we gave it, `stat_swept` only for the case the clamp cannot reach.

**AND THE COUNTERS HAVE A READER NOW.** `cont manifests` ends with the caps it is actually holding
itself to and, when any of them is non-zero, the refusals:

```
content: 2 offers of 8 held (table 8, 6 per station)
content: crowded 0, full 0, capped 0, evicted 3, swept 0, refused 0
```

The summary line used to say "of 8 tracked", which was true while 8 was the only answer there was; a
node held to three rows would have reported three offers "of 8" and read as having five free. One
line for the counters, and only when there is something to say -- a row of zeros on every listing
trains a reader to skip the line, which is how a non-zero one gets missed.

**THE DUPLICATE THAT CANNOT SILENTLY DIVERGE.** `iotdata_node_config_content.h` is a row-definition
header with NO INCLUDES, and the applications expand its rows at a point of their own choosing --
the gateway expands them BEFORE it includes the content module. Naming the module's constants from
there compiled on the relay and broke the gateway's unit build, which is a latent break in every
future app. So the config header carries LITERAL copies and the bottom of
`iotdata_node_content_manifest.h` -- the one place that can see both sets -- carries a
`_Static_assert` per value, guarded on the config header having been included. Verified by mutation:
changing one copy fails the gate.

**TESTED.** Host: `test_the_offers_policy_is_configurable` in `test_node_content_manifest.c`, which
runs in both the dimensioned build and the two-row `_tight` one -- the build that caught a literal
`3` in the test itself. Three mutations of the trim are each caught. Hardware: `test_38@` pins the
four rows at their ids, types and bounds and that none of them needs a reboot;
`test_43@_content_manifest_offers_policy` proves the seam -- that a non-default policy reaches the
module and is reported, and that a cap narrowed below what a relay is already holding brings the
table down on the next tick with the eviction counted. Both green on the bench, first run.

### Still open, DELIBERATELY: `PROTECT_OTA`, and why a MANIFEST will not be carrying a kind

`PROTECT_OTA` was asked for and is not built. The eviction policy can protect a row a consumer has
CLAIMED and a row we hold BYTES for -- both of which mean "we already spent something on this" -- but
it cannot protect the OFFER for a firmware image we have not fetched yet, because nothing in a
manifest distinguishes that offer from one for a thumbnail.

**AND THAT IS THE DESIGN, NOT A HOLE IN IT** (Matt, 2026-12-11, confirming the original decision).
The first version of this entry called the missing kind a protocol gap and proposed appending a byte
after the name under §3's forward-compatibility rule. Wrong on the premise. **A MANIFEST has no kind
on purpose: there are too many kinds.** One enum on the wire means every application that ever wants
a new kind needs a protocol revision to get it, and the revision has to be agreed by everybody who
speaks the protocol in order to benefit one node. So the decision was to carry the NAME -- which a
manifest already has, which costs nothing to extend, and which nobody has to agree on -- and leave
it to the SPECIFIC APPLICATION to read that name and decide what the object is and how much it
matters.

**SO THE SHAPE OF `PROTECT_OTA`, WHEN IT IS BUILT, IS NOT A WIRE FIELD AND NOT A BIT IN THIS
POLICY.** `iotdata_node_content_manifest.h` cannot know what a name means and must not start
guessing at prefixes: that would be this module adopting one application's naming convention as
protocol. The honest shape is a PREDICATE THE APPLICATION SUPPLIES -- it reads the name, it knows its
own conventions, the policy asks it "is this row precious" when it is choosing a victim. Same
inversion as the originate callback and `store_is_persistent`: the module stays ignorant and the
application stays in charge. **Not being built yet, by Matt's instruction.**

A smaller question is left over and is not the same one: `IOTDATA_CONTENT_KIND_*` exists (FIRMWARE
0x0, COREDUMP 0x1, SNAPSHOT 0x2, THUMBNAIL 0x3) and RECEIVE advertises a MASK over it, so there is a
kind vocabulary on the wire in one place and deliberately not in the other. Worth settling what that
mask is FOR before anything relies on it, but it is a separate thread from this one.

## I.40 A manifest destroyed the bytes it contradicted and THEN got refused, and said it had superseded them when it had not -- **TWO DEFECTS FIXED 2026-12-11**

Found by reading the reception path end to end before the transfer work leans on it, rather than by
a failure. Both are in one block of `_iotdata_node_content_manifest_apply` and both are about ORDER
rather than about any single rule.

### (a) Destroy first, refuse afterwards

The supersede -- *the bytes we hold disagree with what is now being said about this id, so they are
not the object this manifest describes* -- ran ABOVE the caps. So:

1. a frame arrives naming an id we hold bytes for, with a size that disagrees
2. the bytes are **deleted**
3. the per-origin share refuses the row
4. the node now has neither the object nor any description of what replaced it

**Reachable, and the offers policy made it routine.** `row == NULL` is the only path that can
refuse, and bytes-with-no-row is an ordinary state: a file put there by cable, a description that
expired, and -- since I.39 -- one that was EVICTED. Adding eviction made this reachable far more
often, which is the sort of thing worth looking for after changing a lifecycle.

Same family as *"nothing off the air may touch an offer of ours"* (the §8 note above), which was
also a refusal sitting after the delete it was supposed to prevent. **The general rule, now stated
in the file: every refusal in `apply()` happens before anything in the store is touched.**

**The fix costs one thing and it is the cheap one.** A refusal can now happen after the cap block has
evicted a row to make space -- a heard offer given up for an arrival that did not land. That is a row
the next arrival would have taken anyway, against BYTES that may have cost an hour of airtime. When
only one of two things can be destroyed on a statement that might be refused, it must not be the
bytes.

### (b) The delete's answer was ignored, and the counter said the opposite of what happened

`iotdata_node_content_delete` **refuses** while an insert is live on that id, or while a consumer is
working on it -- the store guards itself properly. `apply()` threw that answer away with a `(void)`
cast, incremented `stat_superseded`, and wrote the new description into the row anyway. Result:

* the row states a size and a hash that the bytes on disk AND the transfer in flight both contradict
* `stat_superseded` claims the bytes were replaced when they are untouched
* nothing anywhere knows the row is a lie

**This is the one the transfer work would have hit.** It needs a re-fetch to reach -- the object has
to already exist for `stat()` to see it, because a first fetch stages into scratch under another id
and there is nothing yet for a manifest to contradict -- and a re-fetch of an object whose
description has moved on is precisely the ordinary case in OTA.

Fixed: **a description we cannot make true is not recorded.** Refuse with `ERR_STATE`, count it as
`stat_busy` (a distinct thing from crowded or full), and let §3's required re-statement bring the
manifest back once the transfer has finished.

**Both verified by mutation**, which is the only way to know a test of an ordering is testing the
ordering: reverting the move fails *"AND THE BYTES ARE STILL THERE"*; reverting the `(void)` fails
*"a manifest it cannot make true is refused"*. New host item
`test_nothing_is_destroyed_for_a_statement_that_is_then_refused`.

### (c) The counters say more, and `foreign` was the one I left off

I.39 gave these counters their first reader and printed seven of sixteen. `stat_foreign` was not
among them, which was the wrong seven: it is **§8's refusal** -- a frame off the air naming an id
belonging to THIS station, which is either our own advertisement coming back off a relay or somebody
else claiming our content, and *a down frame carries no sender so the two are indistinguishable*. It
is the one figure that can mean the node is under attack rather than merely busy or misdimensioned.

Two lines now, because they answer two different questions, and sixteen figures on one line is a line
nobody reads:

```
content: refused -- foreign 0, malformed 0, stale 0, crowded 0, full 0, busy 0, capped 0
content: lost -- expired 0, swept 0, evicted 3, revoked 0, superseded 0   (the last two destroyed bytes)
```

### (d) Clarified, not changed: reception deliberately does not screen the `encoding`

`encoding` ([type:4][compression:4]) is a wire field, stored and re-emitted verbatim, and nothing
asks whether this node could decode it. Next to the RECEIVE mask -- where a node states what it
accepts -- that reads as a hole. It is not one: **a relay must hold what it cannot decode.** Keeping
a description so the sensors behind it can discover an object is its entire job, and it may have no
inflate at all. Screening arrivals by local decodability would make a relay silently useless for
exactly the content that most needs relaying.

So the decodability question belongs to **whoever decides to FETCH**, not to reception: holding a row
costs one slot, while fetching costs airtime, battery and flash. Written into the file at the point
where it looks missing, because the transfer work is where getting this wrong in either direction
becomes expensive.

### Still open, and NOT built -- the two that need Matt

**(i) WITHDRAWN -- I proposed a fix that is not implementable and would be wrong if it were.** The
suggestion was to plumb "the envelope's source station" through `node_content_attach`'s callback so
the module could ask whether the station re-stating an id actually owns it. Two things wrong with it:

* **A down frame carries no sender.** This file says so already, in the §8 note above and in the
  supersede test's own comment -- which I had quoted earlier the same day. There is nothing in the
  envelope to plumb; the gap is not in the callback signature.
* **And the last hop is the wrong thing to test anyway.** An advertisement FLOODS: it arrives off
  whichever relay heard it, not from its author. A rule keyed on the last hop would reject every
  legitimately relayed offer, which is most of them. In a flooding broadcast network "who handed me
  this frame" is simply not the question.

**AND `sig_id` IS NOT THE ANSWER EITHER -- a second wrong guess, from reading a field's NAME.** I
then pointed at `sig_id` as "a signature over the manifest" and "where authenticity goes when it is
built". It is neither. §7 defines the signature stream as *another content-id whose bytes are 8-byte
hashes of fixed 2 KiB blocks of the target object* -- a block-hash list, so a node can find WHICH
2 KiB block is corrupt and re-fetch ten frames instead of 512 KiB. The spec pre-empts exactly this
misreading: *"Eight bytes is chosen for integrity, not authenticity -- and should not be 'upgraded'
to 32."* It is mandatory to PROVIDE and optional to USE, with `sig-id = 0` as the base case so the
recursion terminates. **There is no signature over a manifest at all, and none is wanted.**

**THE WHOLE CONCERN DISSOLVES, AND §8 HAD ALREADY SAID SO** -- "the security model, stated as a
decision", which is the section I should have read before writing any of this:

> - Integrity on the air: the gross hash, and optionally the block-hash stream.
> - **Authenticity inside the payload**: an OTA's own firmware signature lives *within* the package
>   and is checked by the OTA code before anything is flashed.
> - **Therefore the protocol needs no cryptography at all.**

A forged manifest cannot make a node run untrusted firmware -- the payload's own signature stops that
at apply time -- and cannot deliver different bytes under a stated hash. What it CAN do is waste
airtime, revoke something, or rewrite a name. That is an **availability** exposure and not an
authenticity one, and availability is precisely what the per-origin share, the expiry ceilings, the
re-origination floor and the table caps are for. **The module already aims the right defences at the
right threat.** `sig_id` being stored and never used is §7's block verification unbuilt -- explicitly
"optional to use", and the FETCHER's decision because it pays the airtime -- which is transfer work,
correctly parked, and not a defect.

**TWICE WRONG ON ONE QUESTION, BOTH TIMES BY REASONING INSTEAD OF READING** -- first inventing a
sender field the architecture does not have, then inferring a mechanism from the word "signature".
What was actually broken in that area was found the other way, by following `t->station` to see who
writes it: **I.41**.

**(ii) Nothing ever reclaims bytes that no description covers.** `iotdata_node_content_begin` reaps
*scratch* (incomplete staging) and that is all. When a heard offer expires, is swept, is evicted or
is revoked, the ROW goes and the bytes stay -- the tick forgets a sidecar only for `local` rows. The
store refuses an insert with `ERR_SIZE` once `space()` is short, and nothing reclaims, so a node that
hears and fetches offers eventually stops being able to receive anything, with `stat_insert_failed`
rising and no statement of why.

Three candidate answers, and the choice is a policy question rather than a bug: do nothing and let
the operator delete; delete on expiry when nothing owns the bytes and no insert is live (cheap,
self-maintaining, and it throws away an object a consumer had not got round to claiming); or count
and report undescribed bytes and give the operator a fifth config row. **The transfer work is what
makes this bite**, because until now almost nothing arrived to orphan.

## I.41 §8's only protection for our own content was checked against a station the node had stopped being -- **DEFECT FIXED 2026-12-11**

**WHAT IT WAS.** `iotdata_node_content_manifests_t` holds `uint16_t station` -- who we are, for §4's
allocation -- and it was written **once**, by `init()`, and never again. The station is not constant:

* `iotdata_node_station_restore()` sets it from settings at boot. That one is harmless: the restore
  runs before `content_begin` in both applications, so the table is initialised with the right value.
* `iotdata_node_station_adopt()` sets it **at runtime, from a SETTINGS frame off the air.** The
  relay does it in `relay_node.h` and the gateway in `iotdata_gateway_node.h`, where the comment says
  the point out loud: *"a written station takes effect NOW, so the reply goes out as who we have
  become rather than as who we were"*. It also resets the node's sequence -- adoption is treated as
  becoming a new node.

Nothing told the offers table. So from the moment a node was adopted until the next reboot, the table
compared against the station it used to be -- and every consequence runs the dangerous way:

* **OUR OWN IDS UNDER THE NEW STATION STOP BEING PROTECTED.** §8 gives a manifest no authenticity, so
  `_is_ours()` is the only thing standing between a 38-byte revocation off the air and a gateway's
  image. With a stale station it answers false for every id we actually own. **The node running with
  that guard pointed somewhere else is precisely the node that was just commissioned into a fleet.**
* **AND FOREIGN OFFERS IN THE OLD RANGE ARE REFUSED** with `ERR_STATION` and counted as
  `stat_foreign` -- which, now that counter is visible (I.40c), reads as somebody claiming our content
  when it is us holding the wrong idea of who we are.
* **`author()` REFUSES OUR OWN NEW IDS** for the same reason, and would permit authoring ids that now
  belong to somebody else.

**THE SHAPE OF IT:** a module holding a COPY of a value that lives somewhere else and changes. The
same class as the config defaults duplicated across two headers earlier the same day (I.39), and the
same class as the control tool's name table (I.38). The copy is not the mistake -- this module
deliberately includes nothing and takes what it needs by value -- *never re-asserting it* is.

**FIXED by re-asserting on the tick, not by a setter at each adoption site.** Same reasoning as
I.39's policy: a value re-stated every pass cannot go stale, and cannot be forgotten by the third
application to wire this up. `iotdata_node_content_manifests_station_set(t, c, station)` is a no-op
when nothing changed, and the gateway takes the station as a TICK PARAMETER exactly as it already
does on `begin()` -- that module sits below the node in the gateway's include DAG and asks for what
it needs rather than reaching up for `s_inode`.

**AND A CHANGE DISOWNS OUR OWN ROWS THAT ARE NO LONGER OURS.** After re-stationing, a `local` row
under the old station's range describes content we are not entitled to advertise -- advertising it
would be this node claiming another station's ids, the exact thing `author()` refuses. The row goes
and is counted (`stat_disowned`). **The BYTES STAY**: they are still on the disk and still ours to
hand over by cable, and destroying content because a node was renumbered would be a far worse trade
than leaving it undescribed. (It does leave them undescribed, which is open item (ii) of I.40.)

**0 STILL MEANS "NOT TOLD"** and is not a re-stationing: a node that does not yet know who it is has
not become somebody else, so it disowns nothing. Asserted, because the tick calls this every pass and
a node whose station reads 0 for one pass must not have its table emptied.

**Three mutations, each caught**: never updating the station fails *"§8 protects the ids we own NOW"*;
deleting the bytes on a change fails *"a renumbering is not a reason to destroy content"*; treating 0
as a re-stationing fails *"being un-told disowns nothing"*. Host item
`test_the_station_is_re_asserted_and_a_change_disowns_our_rows`.

## I.42 A manifest off the air could state eight times the protocol's own maximum size, and be recorded -- **DEFECT FIXED 2026-12-11**

`iotdata_content_manifest_encode()` refuses a `size` above `IOTDATA_CONTENT_SIZE_MAX` (0x200000, 2
MiB). `iotdata_content_manifest_decode()` enforced nothing: `size` is a `u24`, so any value up to
0xFFFFFF -- **16 MiB, eight times the ceiling** -- parsed, and the node layer above it only ever
refused a size of **0**. So the one frame that nobody can cross-check could state a quantity the
protocol does not admit, and a node would write it into an offers row and act on it.

**WHAT IT IS WORTH, and it is not table space.** A size is what a fetcher paces, budgets and sizes
itself against: §4's chunk index, the ranges it asks for, the flash it expects to need, the time it
expects to spend. Matt's own framing of why the field matters at all -- *"say it has a corrupt size,
then it causes a node to do some really weird download stuff"* -- is exactly this, and the
amplification is the point: one bad frame is not one bad frame, it is a node committed to an object
that cannot exist. §3 chose `u24` knowing the field *"has headroom it will never use"*; what was
missing was anybody refusing the headroom.

**FIXED IN `decode`, FOR SYMMETRY RATHER THAN BY ADDING A CHECK SOMEWHERE CONVENIENT.** A value this
encoder refuses to WRITE is not a manifest, so it is not one when READ either -- and both ends now
name the same constant, so a future ceiling moves them together. The alternative, screening it in
`apply()`, would have left the library handing out a value the library itself calls impossible, and
every other caller of `decode` to remember the check.

**THE GENERAL LESSON, AND IT IS THE REUSABLE PART:** the test had to HAND-BUILD the frame, because
our own encoder cannot produce the value under test. **The values worth rejecting on receipt are
precisely the ones our own encoder cannot emit** -- so a decoder exercised only through its encoder
can never find them, however thorough the round-trip. Every codec in this protocol has that blind
spot and this is the first one looked at deliberately.

Mutation: removing the ceiling from the condition fails three assertions -- *"and the decoder does
not call it a manifest"*, *"so nothing off the air can state eight times the protocol's maximum"*,
*"and no row is left describing an object that cannot exist"*. Host item
`test_a_size_past_the_protocols_own_ceiling_is_not_a_manifest`.

## I.43 One object offered in five packings cost five offer rows, because nothing ever chose between them -- **GAP CLOSED 2026-12-11**

§3 makes `encoding` **one type and one compression per manifest**. That is the right answer on the
wire -- xz and gzip of the same payload are *wholly different bytes over the air*, so they are two
content-ids, two manifests and two signature streams -- and Matt settled what it implies at the far
end: *"the gateway receives an ota and packs it in 5 different ways. it sends 5 manifests. the sensor
receives one of them, identifies the ota is for it, and stores it. then it receives another, and
identifies that it's the same filename, but the encodings differ: so it chooses to keep or remove
one. There should only ever be a manifest for one file, but it is the case that multiple may be
received and some will be discarded."*

**IT LOOKED LIKE A SIZING PROBLEM AND IT WAS A MISSING CHOICE.** The arithmetic that surfaced it:
one object in two encodings is four rows if signature streams are advertised too, against I.39's
per-origin share of six of eight. The answer is not a bigger table -- it is that an endpoint has no
business holding five descriptions of one file.

**THE KEY IS (ORIGINATING STATION, NAME) AND NEVER THE NAME ALONE.** The file is the NAME: §3's own
field, and the one an application already reads to decide what an object IS (I.40 -- there is no
`kind`, by design). The packings are the ids. But §8 has no authenticity, so a rule keyed on the
name alone would let anybody take the gateway's offer off a node **by guessing what it is called** --
reopening, as a convenience, the door "nothing off the air may touch an offer of ours" was closed
against. §4 puts the originator in the id's top twelve bits, so keying on both costs nothing.

**A RELAY MUST NOT HAVE THIS TURNED ON, which is why the default is KEEP_ALL.** A relay's whole job
is to hold descriptions it cannot itself decode, so an intermediary that discarded four of five
packings would be deciding, on behalf of every sensor behind it, which one they are allowed to have.
The node that chooses is the one that **pays** for the choice -- the endpoint spending the airtime --
which is the same split §7 makes for the signature stream: mandatory to provide, optional to use.
`CONTENT_OFFERS_DUP` (0x70, u16): `0` all, `1` smallest, `2` largest, `3` first heard, `4` last heard.

**LARGEST IS NOT A JOKE SETTING.** The fewest bytes to UNPACK is a real thing to prefer: a plain
image needs no inflate, no scratch and no second buffer. Which of airtime and heap a node is short
of is a site question, which is why it is a row.

**AN UNRECOGNISED RULE READS AS KEEP_ALL -- THE OPPOSITE OF WHAT I.39's FULL POLICY DOES.** For FULL
the only destructive outcome is EVICTING, so the conservative answer to a value we cannot obey is
REFUSE: keep what we have. Here **both** outcomes destroy something -- a row we hold, or an offer
just made to us -- so conservative is the one that destroys neither, which is the feature being off.
*Conservative means "change nothing", and only sometimes does that mean "say no to the newcomer".*

**A ROW WITH ANYTHING INVESTED IN IT IS NOT DISPLACED, AND THAT IS A VETO RATHER THAN A PREFERENCE.**
The rule exists to save airtime; giving up a row for an object this node has already spent airtime
fetching would spend more to save less. Unlike FULL's two-pass protections this cannot deadlock what
it guards -- no room is being made, so refusing to displace costs one row and never the ability to
admit anything ever again. **When the loser cannot be dropped, BOTH are kept**: the pair degrades to
KEEP_ALL and a later tick collapses it, once whatever was invested has been finished with. Refusing
the arrival instead was one line shorter and loses the choice for good.

**A CONSEQUENCE THAT FELL OUT, AND IT IS THE TIDY PART:** a displaced row never has bytes behind it,
so displacement touches the store **not at all**. No delete to have been refused, nothing orphaned,
and nothing for I.40's ordering rule to be careful about. `stat_displaced` is the only loss on the
listing that cost nothing.

**AND IT RUNS ABOVE BOTH CAPS**, which is I.40's ordering for I.40's reason: a redundant arrival
refused *after* the cap block would have evicted an innocent row to make space for a statement this
module then threw away. A displacement also makes room exactly where the arrival needs it -- the
freed row belonged to the same originator -- so neither cap has to run after one, and a better
packing is admitted where a new file would be crowded out.

**THE TICK RECONCILES, for the same reason I.39's trim exists**: a rule that bit only on offers that
have not arrived yet would read as having done nothing on the node whose five rows the operator was
looking at when they set it. One pass collapses any number of packings of one file.

**STILL OPEN, AND IT CHANGES WHAT THE SHARE BUYS:** it is not established whether **signature
streams are themselves advertised** (consuming rows on every node that hears them) or only answered
on request. If they are advertised, one object in two encodings is four rows and not two.

Host items `test_one_file_in_several_packings_keeps_the_one_we_want` (eight numbered blocks: the
default, both arrival orders, the key in both halves, the empty name, our own packings, the veto and
its deferral, the three rules, and the reconcile) and
`test_a_better_packing_gets_in_past_a_full_share`.

## I.44 There was no way to remove an offer a node had been told about -- **GAP CLOSED 2026-12-11, two ways**

An offer this node HEARD could only be got rid of by **waiting**: for its own expiry, the operator's
age broom, an eviction, or (since I.43) a better packing. `revoke` destroys the bytes and is the
advertiser's to use; `delete` takes the bytes and leaves the row. So the node holding a bad or
unwanted offer from a neighbour had no answer at all -- and that is exactly the node an operator is
standing in front of when they want one. Matt, 2026-12-11, naming both routes.

### (a) `content-forget` -- the operator's route, 0x0A

**THE THIRD WAY AN OFFER GOES, and the three differ only in what they take with them:**

| | description | bytes | the fleet |
|---|---|---|---|
| `forget` | dropped | **KEPT** | told nothing |
| `expire` | dropped | **KEPT** | told nothing (§13, on a clock) |
| `revoke` | dropped | **DESTROYED** | announced (§3, ours only) |

**IT IS EXACTLY WHAT AN EXPIRY DOES**, which is the reason to trust it rather than a fourth path:
the row goes, our own sidecar goes with it -- or the next boot restores the very offer just dropped,
which is the bug that once made an offer's life depend on whether anybody power-cycled the node --
and the bytes are left alone. Wanting those gone too is a second command, because "what this node
CARRIES" and "what it HOLDS" are two decisions.

**NOTHING IS PUT ON THE AIR, and that is the whole difference from revoke.** A revocation is a
statement ABOUT THE OBJECT and the fleet needs it. This is a statement about THIS NODE'S TABLE --
"I am no longer carrying that description" -- which is nobody else's business, and which this node
has no standing to make on the advertiser's behalf anyway. An operator who wants the fleet told is
asking the advertiser for a revocation, not us.

**NO STATION CHECK, DELIBERATELY.** §8's rule is about what a FRAME off the air may do to our rows;
this is an operator at the node's own console saying what the node will carry, and a HEARD offer is
the case it exists for -- the exact reverse of revoke, which is ours only. Nothing in it can reach
another station's content, so there is nothing there for that rule to protect.

**AND IT NEEDED NO CONSOLE CODE.** `iotdata_node_content_console()` answers false for every word
that has a wire equivalent and falls through to the CONTROL vocabulary, so adding the word gave
`cont forget <id>` on the console and `content-forget <id>` over MQTT in one place. Worth noting as
the pattern that made this a small change rather than a five-file one.

### (b) A manifest superseding itself -- the advertiser's route, at a distance

**ONE MANIFEST PER CONTENT ID**, which the table gives structurally: every write goes through
`_slot(t, in->id)`, so an id has one row or none and a second description REPLACES the first. That
is what makes allowing self-supersession safe, and allowing it is what gives an advertiser a way to
change a live offer -- the expiry included -- with no second mechanism: re-state it with a shorter
one and it lapses; re-state it with 0 and it is revoked outright.

**BUT WHAT MAY CHANGE IS WHAT THE OFFER SAYS, NOT WHAT THE BYTES ARE** (Matt: *"the content
properties must remain the same ... it's the properties not strictly about the content itself"*):

- `size`, `hash` -- what the bytes ARE. A disagreement is **not a correction**, it is a different
  object under a **recycled id** (§4's allocation wraps after 4096), handled as §3 says by
  destroying what we hold. **Refusing it would be the worse bug**: a node would sit on stale bytes
  for ever and refuse every description of what actually replaced them.
- `encoding` -- **HOW** they are packed, and fixed by the bytes just as firmly, because the hash is
  of the ON-AIR object. The same bytes cannot be both xz and gzip, so a re-statement that keeps the
  size and hash and changes the encoding **cannot be true** -- one label is wrong and nothing on the
  air can say which (§8). **Refused** (`stat_contradicted`), with the row and the bytes both intact;
  §3 already prescribes a second content id for a second encoding. *This is the check the rule
  needed and did not have.*
- the expiry, the name, the generation, and the **signature stream id** are the advertiser's to
  re-state. That last is the only judgement call: the stream's CONTENTS are fixed by the content,
  but which id carries them is an allocation choice, so republishing it elsewhere is saying
  something true, and a fetcher holding the old id still holds valid bytes either way.

**THE TWO DISAGREEMENTS HAVE OPPOSITE ANSWERS**, which is the part that would be easy to get
backwards -- a different size must DESTROY, a different encoding must REFUSE -- and the test asserts
both so that swapping them fails.

**ONE GAP NAMED AND NOT FILLED:** the wire has no "expire now that keeps the bytes". `expiry_m = 0`
is REVOKED and destroys them, so one minute is the shortest an advertiser can say while leaving what
we fetched alone. Whether that wants a sentinel is a protocol question, not a bug.

**Mutations (4 of 5 caught; the fifth taught something).** Removing the encoding comparison fails
*"the same bytes relabelled is refused"*; inverting the guard so it swallows a recycled id fails 38
assertions across five suites; the guard's `!in->local` term **changed nothing** -- `author()` CLEARS
a local slot before applying, so `was_row` is already NULL on the authoring path and the operator's
freedom to re-label comes from that clear, not from the term. Kept as belt-and-braces, with the real
mechanism now written down. Same finding, same day, as the `local` guard in `_dup_same` (I.43): **a
mutation nothing catches means either a missing test or an overstated claim, and twice it was the
claim.**

Host items `test_an_operator_forgets_an_offer_and_keeps_the_bytes` and
`test_a_manifest_supersedes_itself_without_restating_the_bytes`; bench item
`node.content_manifest_revoke_and_destroy/forget_drops_the_offer_and_keeps_the_bytes`.

## I.45 The transfer timings were build constants, and the re-ask decision belonged to the application -- **FIRST SLICE OF THE TRANSFER POLICY, 2026-12-11**

Rung-ng-1 of Matt's transfer ladder: *"test and exercise the transfer policy (and implement it if it
isn't) so we're confident that part works -- we have already tested the manifest policy."*

**TWO THINGS WERE WRONG AND ONLY ONE WAS OBVIOUS.**

The obvious one: `REASK_S` 25, `ROUNDTRIP_S` 20 and `STALL_S` 90 were build constants, which is the
shape the OFFERS caps were in until I.39 and fails the same way -- the node that needs them changed
is the one in the field that cannot be reflashed, and the right values depend on the SITE. A bench
carrying four nodes' traffic answers in twenty seconds where a quiet link answers in two.

The one worth finding: **the re-ask DECISION was the relay's.** `relay_content_transfer_tick`
compared `quiet_ms()` against `RELAY_CONTENT_REASK_S`, a local alias for the module constant. The
module owned the three numbers and the application owned the comparison -- so the second application
to fetch would have had to know that the comparison existed, that it was its own to make, and which
of three numbers to make it with; and a policy row changed at runtime would have reached the module
while the deciding happened out in the app. Nothing noticed because the relay was the only node that
could fetch at all. `iotdata_node_content_transfer_due()` is that predicate now. **That is what makes
the policy "in the node platform so each user gets it built-in" rather than advice each app
reimplements** -- and the application keeps the ACT, building the frame and spending the airtime,
because only it knows what window is open.

**THE I.37 INEQUALITY NOW HOLDS AGAINST OPERATOR INPUT AND NOT ONLY AGAINST THE BUILD.** The
`_Static_assert` -- a quiet tolerance that admits two re-asks AND the round trip each one needs --
says nothing about a config row, and the failure it exists for is exactly what three rows can
reproduce: at a re-ask of 25s against a store that gives up at 30s, the retry fires five seconds
before the insert is abandoned and can never be answered in time. The symptom is four healthy
counters and no object (`asked=2 skipped=0 stale=0 broken=0`). So the seam clamps.

**AND IT IS `stall_s` THAT GIVES WAY, NEVER THE OTHER TWO.** Both would restore the inequality, so
the choice is which instruction to honour. An operator who sets a long re-ask period is asking to
spend LESS AIRTIME; shortening it to fit would spend more than they asked for, silently, on a shared
medium. Raising the quiet tolerance costs only PATIENCE, and keeps the retry path alive, which is the
whole point of the inequality. Counted as `stat_widened`, so a figure that was widened is visible
rather than quietly obeyed.

**A BAD CONFIG DEFAULT IS A BUILD FAILURE, which is the one case the clamp must not cover.** The seam
corrects what an operator types -- containing a mistake. A shipped DEFAULT that violated the
inequality would be corrected on every node at startup instead, hiding the mistake fleet-wide, so the
config defaults are `_Static_assert`ed against it too.

**0 MEANS "THE BUILD'S VALUE", PER FIELD -- the opposite convention from `OFFERS_MAX`**, where 0 is a
real and restrictive answer. The difference is whether 0 is a thing an operator could want: a re-ask
period of zero re-asks every tick, a round trip of zero claims an answer is instant, a tolerance of
zero abandons a transfer before it starts. None has a useful zero, so the value is free to mean "I am
not stating this one" -- which is also what an application that never mentions the policy gets, so
adding all of this changed no behaviour anywhere until a row was set.

**THE POLICY OUTLIVES A TRANSFER**, carried across `begin()`'s wipe exactly as the offers table
carries `advertised_ms` across a re-description. It is the NODE's and not the job's: `begin()` needs
`stall_s` before there is a transfer to hang it on, this module keeps no statics, and when the policy
becomes settable per transfer -- including on a running one, which the 2026-12-10 design calls for --
this is already where it has to live.

Rows `CONTENT_TRANSFER_REASK_S` 0x71, `_ROUNDTRIP_S` 0x72, `_STALL_S` 0x73.

### What this slice deliberately does NOT carry

The policy agreed 2026-12-10 is five fields in 60 bits. The other two are the ones with real
mechanism: `rate_chunks_per_hour`:16 and `burst_hours`:4 (a token bucket -- the budget a solar sensor
is protected by, and the headline purpose of the whole policy), and `deadline_hours`:12 /
`stall_hours`:12 (the outer bounds on a WHOLE transfer, as against the three second-scale numbers
here, which bound one exchange).

**AND THE REASON THEY ARE NOT HERE IS A CLOCK, not appetite.** Hour-scale bounds have to run on
`sched_clock_ms` -- RTC-held, fed the deep-sleep span by `iotdata_node_schedule_elapsed()` -- because
`hw_time_ms()` reads esp_timer and **restarts at zero on every wake**. On the sleepy node these
bounds exist to protect, a deadline measured on the tick count this module is currently handed would
be wrong by the whole of the sleep. Building them on the wrong clock would be building something
subtly wrong, so they wait for the slice that brings the right clock in.

Host item `test_the_transfer_policy_is_configurable_and_cannot_break_the_retry` (six blocks: the
build default, 0-per-field, the clamp and which field yields, a policy already satisfying it, the
`due()` predicate at the configured period, and the policy surviving a transfer).

## I.46 Loss could be waited for but not CAUSED, so no recovery path had ever been tested on purpose -- **`diag drop`, 2026-12-11**

Rung-ng-2 needed an instrument before it could need a test. Matt: *"we should probably simulate or
force some loss ... something like diag drop with some parameters that allow us to forcibly drop a
packet based on its content."*

**WHAT WAS WRONG WITH WAITING.** The bench loses around 8% of frames, which is plenty to make a
suite flaky and nowhere near enough to make one deliberate: a test that wants the SECOND of four
answer frames lost cannot get there by trying until it happens. And the deeper problem is not
slowness. **A suite that waits for natural loss and then passes has proved nothing about recovery --
it has proved that no loss occurred**, and the two are indistinguishable from the outside. Every
green transfer run to date was either a run where nothing was lost, or a run where something was and
nobody asserted that the recovery had happened rather than been unnecessary.

**SO THE LOSS IS CAUSED, AIMED, AND COUNTED.** The counting is not bookkeeping: `dropped` beside
`seen` on every rule is what separates "the transfer survived loss" from "there was no loss", and
without it each item in test_45@ would silently become a second copy of test_40@ wearing a different
name. This is P.11 -- validate the instrument against a known input -- in the form it is most likely
to take on this system.

### What it drops, which is less than its name says

**A CONTENT TLV'S VALUE, NOT A FRAME.** The hook sits where `iotdata_content_header_decode()` has
already handed the application the sub-kind, the attempt tag and the content id, so a rule is aimed
in protocol terms with no byte offsets and no second copy of the decoder. A real lost frame takes
everything in it; this takes the content conversation and leaves the rest of the frame alone.

For the transfer suites the difference is nil, because a CHUNKS answer is a content-only frame. For a
piggybacked RANGES ask it is the MORE precise instrument, separating the loss of the ask from the
loss of the cycle frame carrying it. Where the difference would matter is a test about the frame
layer, and such a test should not use this.

### The aim, and why a chunk and not a frame

`diag drop <rx|tx|txrx> <manifest|ranges|chunks|inventory|any> [<id>] [chunk <n>] [first|nth|every <n>]`

**`chunk <n>` IS THE ONE THAT MAKES A TEST SAY WHAT IT MEANS.** Matt's goal was *"to test that a
specific chunk did not get received and there was a certain type of recovery"*, and that cannot be
written as "drop the 2nd frame": which chunks ride in which frame depends on the window the holder
had and on how much room was left after the header, so the same rule would describe a different
scenario on a different run. The rule matches when a value's runs (or an ask's ranges) COVER chunk n,
which is stable across both. A manifest names no chunks, so a chunk-aimed rule never takes one --
correct rather than a gap, since such a rule is asking about the byte conversation.

**`nth n` IS THE ONE THAT MATTERS MOST**, because losing the second frame of a burst is what exposes
**loss amplification**: assembly is sequential, so frames three and four then arrive perfectly and
are discarded for not landing on the high-water mark. One lost frame costs the rest of its burst,
which makes a bigger burst RISKIER and not merely slower -- a claim about the design, not the radio,
and the strongest argument for the sparse receive that does not exist yet.

**AND `tx` LOSES OUR OWN ASK**, a genuinely different mode: when an answer is lost the holder at
least knows a question was asked, but a lost ask means no answer is ever coming and recovery rests
entirely on the quiet clock noticing. The counters make it look like the holder ignored us. Nothing
had tested that.

### RAM only, and gone on restart

Matt's call, and a safety property rather than a simplification: **a node left silently discarding
content after a suite was killed by an outer timeout is exactly the P.16 poisoning that has cost
whole runs**, and this is the one state a reboot must not preserve. The suite clears the rules in
setup as well as teardown, so a run poisoned by the previous one heals itself instead of spreading
it.

Unrecognised input is refused rather than interpreted: a count of zero would be a rule that cannot
fire (`first 0` is nothing, `nth 0` is no frame, `every 0` is a division), and `any` must be TYPED
because the widest rule there is should not be what a half-finished command arms.

Host suite `test_node_drop.c` and bench suite `node.content_transfer_loss`.

### The gateway's half, 2026-12-12 -- and what a second door cost

The hooks were the relay's, both ways. **The gateway serves every byte on this bench**, so half of
each failure mode was unreachable: an answer never sent, a burst that stops in the middle, an
advertisement that never goes out, a request never heard. A requester can only lose an answer it
RECEIVED -- which looks identical to the requester and nothing like it to the holder, whose own
`served` accounting then claims frames it never put on the air. Matt: *"i would add the gateway drop
hook first .. we added it elsewhere, so make it consistent and have it unit/system tested."*

**FOUR HOOKS, NOT ONE.** `gateway_content_on_tlv` (an offer heard), `gateway_content_request` twice
-- the ask on the way in, and each answer frame on the way out -- and `gateway_content_originate`
(our own advertisement). The answer hook `break`s rather than `continue`s: chunks assemble on a
high-water mark, so a frame served after a dropped one would be discarded by the requester anyway.
Stopping is both the honest simulation of a holder whose radio died and the cheaper one.

**THE DOOR IS MQTT AND NOT A CONSOLE, which is a fact about the gateway.** Its console is STDIN
(`d_console_linux.h`); under a service manager nobody is typing at it and `console_line_read` never
has a byte. So `diag-drop` is a gateway-local control command beside `survey` and `trace`, carrying
the operator's WORDS as a list (or a string, for a person with `mosquitto_pub`). It is not addressed
to a station and never becomes a DOWN frame, which the gateway's own suite asserts: a drop rule is
state inside one process, and a staged frame here would mean the fleet had been sent a command
nobody can execute.

**AND THE VOCABULARY HAD TO MOVE DOWN, which is the part worth recording.** The parse lived in
`iotdata_node_console_diagnostics.h`, which was right while exactly one kind of node could be armed.
Two doors is the moment that stops being right: the alternative was a second parser on the gateway's
control channel, and a second parser is not a copy of a parser -- it is a copy that DRIFTS, so `nth`
means one thing at a relay's console and another over MQTT, and the suite that tells them apart is
the one nobody writes. The grammar is now `iotdata_node_drop_command(argc, argv, say)` in the module
itself, taking an emitter rather than returning text because the caller owns the medium; the console
is `argv + 2` and one line, and the gateway splits JSON and hands the words over. **It also unpicked
an accident**: the verb was guarded on `IOTDATA_NODE_DIAGNOSTICS`, so a build with the RECORDER
compiled out had the module, the hooks, and no way to arm anything. It never needed the recorder --
it was living in its file.

Covered three ways, because the three claims are different: `test_node_drop.c` holds the GRAMMAR
(every selector, every refusal, the table filling, and each rule DRIVEN afterwards so that a parse
which reports one rule and arms another cannot pass); `test_node_diagnostics.c` holds the console
DOOR and the include order the verb depends on; the gateway's own suite holds the JSON door and the
no-frame-staged property. On the bench, `node.diagnostics` arms the longest rule the grammar has at
BOTH doors and reads it back -- the instrument's acceptance check, before any suite trusts it -- and
`node.content_transfer_loss` gained the two holder-side scenarios.

### The suite's own bug, which is the one worth recording

The first CHUNKS fixture returned `iotdata_content_chunks_run_put()`'s result as the value's length.
That call returns **the run's own size, not the total**, so every fixture was four bytes short, the
walk fell off the end, and **nothing matched at all**. The symptom: every positive case failed and
every negative case PASSED. A suite with fewer positive cases would have gone green, and a lossiness
sweep would then have been built on a matcher that never fires. The fixture now validates itself with
`iotdata_content_chunks_valid()` before returning, so a broken one fails loudly everywhere instead
of quietly in half the cases.

## I.47 A replayed OLD advert destroys current bytes, and the generation cannot stop it -- **CLOSED 2026-12-13: leave it**

Matt, recalling the generation's purpose: *"isn't this also the purpose of the generation bits: to
clearly mark that a manifest is a new generation. this prevents older ones from 'coming back' to
haunt a newer one."* **That is not the recorded decision, and the hazard it describes is real.**

**WHAT THE GENERATION IS FOR.** NOTES_CONTENT §"The MANIFEST tag is a generation": without it the
periodic re-origination §3 requires *"cannot work at all"* -- a re-advert is byte-identical to the
one before, downstream identity is the hash of the whole frame, and the re-origination interval is
necessarily SHORTER than the broadcast slot expiry, so every refresh lands inside the dedup lifetime
by construction and is thrown by every relay that remembers it. The generation is a **wire
discriminator**, the same role the transfer's attempt tag plays. Its one secondary use, per the same
section, is *"a cheap way to tell a refresh from a changed offer without comparing size and hash"* --
adjacent to ordering, far weaker than it.

**AND THE CODE AGREES WITH THE SPEC**: there is no generation comparison anywhere in production code,
only test assertions against literals.

**RE-VERIFIED 2026-12-13, because this entry's whole case rests on two claims about the code.** Both
still hold. Every `generation` in `iotdata_node_content_manifest.h` is an assignment, an increment
(`(gen + 1) & TAG_MAX`), a wire write or a print -- there is no comparison. And the reset in claim 2
is real but narrower than the sentence suggests: `manifest_author` reads the old row BEFORE it clears
the slot, so a plain re-author (a new name, a longer expiry) CARRIES the generation over; it is the
withdraw-then-author path that the changed bytes take which finds no row and starts at 0. That
distinction matters to any ordering rule, because it means the legitimately-newer offer looks older
only in exactly the case that matters. I.44b and NOTES_ISSUES both list the generation among the
fields that are **the advertiser's to re-state** -- explicitly NOT validated by a recipient.

### The hazard

A long-retained or replayed advert for the same id carries the OLD hash. I.44b reads *same id,
different hash* as a recycled id, which means **destroy what we hold and re-fetch**. So a stale frame
arriving late does not merely get ignored -- it costs a node its bytes and a whole transfer. Not an
authenticity hole (§8 has none by design, and a lying advertiser reaches the same outcome with no
replay at all) but real churn, and the one thing a monotonic marker would prevent.

### Why the obvious fix does not work

1. **Four bits that wrap.** Sixteen is "ample when generations are days apart" for DISTINCTNESS; for
   ordering, wraparound means two generations cannot be compared without extra state, and sixteen is
   small enough to come round in earnest.
2. **The re-author resets it to zero.** Measured 2026-12-11: when the bytes under an id change, the
   local offer is withdrawn and a fresh one authored from the new bytes at **generation 0**. Under
   any ordering rule that legitimately-newer offer looks OLDER than a remembered generation 2, so
   ordering would not merely be unimplemented -- **it would break the self-heal that exists today.**
3. **It would contradict a settled rule.** The generation being the advertiser's to re-state is what
   lets an advertiser correct a description at all; a recipient that enforced ordering on it would be
   refusing corrections.

### What would actually address it

Not the generation. The candidates are an advertiser-scoped monotonic that does NOT reset (which the
re-author would have to carry across a withdraw, and which needs more than four bits), or leaving it
alone on the grounds that the churn is bounded -- the corrected description supersedes the replayed
one on its next origination, so the cost is one wasted transfer and not a stuck node.

**DECIDED 2026-12-13 (Matt): LEAVE IT -- option two, and this entry closes.** The churn is bounded
exactly as described: the corrected description supersedes the replayed one at its next origination,
so the cost is one wasted transfer and not a stuck node. Option one wants an advertiser-scoped
monotonic that does not reset, more than four bits of wire, and -- re-verified 2026-12-13 --
persistence OUTSIDE the manifest row, because a withdraw deletes the row the generation lives in.
New per-id persistent state on every advertiser, spent on a failure whose frequency nobody has
measured.

**AND THE PREMISE SURVIVES THE RELAY CACHE, which is the opposite of what I claimed when the cache
work was being scoped.** I had put this entry on the "read before building the cache" list on the
reasoning that a caching relay re-advertising what it holds would be a replay engine. The code
refuses twice over: `manifest_due()` is gated on `m->id != 0u && m->local`, so a HEARD offer is never
re-originated, and I.41's foreign-station rule forbids describing content under another station's
id. **A caching relay serves but cannot describe.** So "the originator is the only advertiser" is not
a premise that expires -- it is enforced in two places.

**THE TRIGGER TO REVISIT** is therefore not the cache. It is a measurement: a count of adverts
arriving whose hash contradicts a row we hold and whose bytes we then destroy. Nothing counts that
today, and `stat_stale` is the nearest thing. If it is ever seen moving in the field, this reopens
with a number attached.

## I.48 A revocation arriving mid-transfer took the offer, left the bytes, and counted itself a success -- **FIXED 2026-12-11**

rung-ng-2's first real find, and the one cross-feature interaction nothing tested: revocation was
proved against a node that HOLDS an object (test_a_replaced_offer_destroys_what_was_pulled, and bench
test_32@), and a node MID-TRANSFER is a different state -- an insert OPEN, bytes in a scratch under no
id, and a transfer holding its own copy of the promised size and hash. Three pieces of state where
the revoke path knew about one.

**WHAT HAPPENED.** `iotdata_node_content_delete()` refuses while a writer is open --
`if (c->rx.active && c->rx.id == id) return ERR_STATE;` -- which is right on its own terms: bytes
being written must not be destroyed under the writer. **The revoke path discarded that refusal**
(`(void)iotdata_node_content_delete(...)`), dropped the row anyway, and incremented `stat_revoked`.
So one frame produced: the offer gone, **the revoked object's partial bytes still on disk**, the
store's single insert slot held until the insert timed out on its own, and a counter saying all of it
had worked. §3 defines a revocation as stopping the offer AND destroying the bytes; this managed the
first while reporting both.

**WHY REFUSING WAS NOT THE ANSWER**, which is what makes this different from the supersede path forty
lines below -- that one checks the same return, counts `stat_busy++` and declines the whole statement,
with a comment reading *"A description we cannot make true is not recorded: refuse, and let §3's
re-statement bring it back when the transfer has finished."* Correct there, because a supersession is
re-stated by the advertiser's cadence and comes round again. **A destroy order may never be
repeated**, so it has to take effect on the one frame that carries it.

**THE FIX IS AN ABORT, NOT A TEARDOWN.** The revoke now abandons an insert open for the id it is
revoking, so the store's ordinary teardown destroys the scratch and frees the slot at the NEXT TICK
-- seconds, against the stall tolerance it used to wait. Tearing the insert down from inside the
manifest module would mean reaching into the insert lifecycle, and that state machine has one owner.

**AND THE COUNTER NOW ASKS THE STORE RATHER THAN THE CALL**: `stat_revoked` is incremented when the
id holds nothing, `stat_busy` when it still does. The partial bytes live in a scratch under no id, so
there was never anything held under the id to fail to delete, and the honest answer is that the
revocation succeeded. **Exactly I.34's lesson** -- an advertisement the radio refused was counted as
an origination -- and the same remedy: a counter must not claim what did not happen.

### Severity, stated precisely because the first draft of it was wrong

The first reading looked like a one-frame denial of service: §8 lets anybody revoke, the store has
ONE insert slot, so a stranded slot would stop a node fetching for ever. **It would not** -- the
insert carries its own timeout, so the cost was bounded at one stall tolerance of not fetching, plus
partial bytes of a revoked object surviving that long. Worth fixing, not an emergency. The claim was
corrected before it left the bench, which is the only reason it is written down this way.

Host item `test_a_revoke_lands_while_the_bytes_are_still_coming` in test_node_content_lifecycle.c,
mutation-proved (removing the abort fails it in 5 places). **Host and not bench by choice**: landing a
revocation inside a live transfer's window needs timing a bench cannot hold still, while the host bus
makes the state exact. test_32@ already covers revoke-over-air for a completed holding.

## I.49 The console's argv was SHORTER than the longest command it had to carry, and the parser guessed at what was left -- **FIXED 2026-12-12**

Found on the bench by the first item that typed the longest command this grammar has -- the two-door
acceptance check added for `diag drop` (I.46). The gateway's MQTT door read the rule perfectly; the
relay's console door armed a **different rule** and reported it `ARMED`.

**THREE FAULTS IN A ROW, AND ONLY THE FIRST IS A LIMIT.**

1. `IOTDATA_NODE_CONSOLE_ARGC_MAX` was **8**. `diag drop txrx ranges ABCDEF chunk 7 every 3` is
   **nine** words. The tokeniser's loop condition was `argc < ARGC_MAX`, so the ninth word was
   dropped and nothing was said.
2. The drop parser's optional tail is order-free, so an unrecognised word falls through to "this is
   the content id". `every`, now orphaned from its count, took that branch.
3. **`strtoul("every", NULL, 16)` is 0xE** -- every character of the word is a hex digit -- and
   `strtoul` reports success for the part it could use. So the id became `0x00000E`, the selector
   stayed at its default `first 1`, and the node armed a rule aimed at an object nobody named.

The result was a healthy-looking node, an `ARMED` confirmation, and a rule that tested a different
scenario from the one written down. **No step of that chain fails; the command simply becomes a
different command.** And the words a grammar puts last are its OPTIONAL ones, which is precisely
where the parts most likely to be wrong live.

### What was wrong with the limit, which is not that it was 8

`first`, `chunk` and `nth` would have become `0xF`, `0xC` and `0`: wrong in a different way each
time, and never loudly. So the fix is not a bigger number -- it is two rules:

**A CONSOLE MAY REFUSE; IT MAY NOT QUIETLY REWRITE.** A line with more words than argv can hold is
now refused whole, naming the limit, and no handler is reached. The overlong LINE path had obeyed
that rule since it was written (swallowed to its newline and said out loud); the word count did not.
`ARGC_MAX` is 12 now, with a comment saying which command set the bound and that whoever adds a
longer one must move it -- four more pointers is thirty-two bytes on a node with a quarter of a
megabyte free, against an afternoon lost to a console that cannot accept its own grammar.

**A PARSER MAY NOT GUESS.** A bare word is a content id only if it is WHOLLY a hex number within
§4's 24 bits; a word that takes a number and has none is a refusal. Both say which word was the
problem and arm nothing.

### The enabler, which is the part worth carrying forward

`test_node_console.c` had an assertion group pinning the truncation, in these words: *"ARGC_MAX
ARGUMENTS, AND THE REST ARE SILENTLY LOST. Worth pinning rather than fixing: the cap is what keeps
argv on the stack, and no verb here takes eight arguments. But a caller that ever does will find
them missing with nothing said, so it is written down."*

Every clause of that was true and the conclusion was wrong. **A test that records current behaviour
is indistinguishable from one that requires correct behaviour** -- so when a verb taking eight
arguments did arrive, the suite went green on the defect and the comment's own warning sat two lines
above it. The group now tests the refusal and keeps the original text, so the reversal is on the
record rather than tidied away.

### Why the gateway door was right and the console wrong

They disagreed about their inputs. The gateway splits into twelve words, the console into eight, and
nothing made the two agree -- which is the second half of the same lesson: **two tests, or two
doors, do not agree about an input unless something makes them.** The test harness in
`test_node_diagnostics.c` had the identical limit (eight) and was raised in the same pass; see
friction.md P.34, which was written about the harness an hour before the product turned out to have
it too.

Fixed in `iotdata_node_console.h` (refusal + width) and `iotdata_node_drop.h` (strict words), with
regression sections in `test_node_console.c` (`too_many_words`, and the corrected boundary group)
and `test_node_drop.c` (`a_word_that_cannot_be_read_is_never_guessed_at`, nine cases). Both
mutation-proved: removing the refusal fails 4 assertions, removing the id check fails 4.

### And the guard is only reachable in the right ORDER -- 2026-12-12

I.37's clamp lives in `iotdata_node_content_transfer_policy_set()`: it widens `stall_s` to
`2*reask + roundtrip` and counts `stat_widened`, so no policy can reproduce the original defect.
That is sound, and it is also **not consulted by an insert that has already started.**

`begin()` hands `stall_s` to `insert_begin` -- the quiet tolerance is the STORE's patience with the
assembly, and the store has to be told it when the assembly opens. So an application that calls
`policy_set` AFTER `begin` gets the re-ask it asked for and the store's DEFAULT patience, with no
warning and a healthy-looking `stat_widened` recording a widening that reached nothing.

The sensor template did exactly that on the day it learned to fetch, and the symptom was I.37
inverted: a 90s re-ask against a 30s insert timeout, so the store abandoned an assembly that was
making perfect progress -- `asked 1, served 2, chunks 12, skipped 0, stale 0`, twelve chunks of
thirty-two and not a single one rejected -- a full minute before the transfer was due to ask again.
FOUR HEALTHY COUNTERS AND NO OBJECT, which is the same signature the original defect left, from the
opposite cause.

The struct's own note already said what was needed ("begin() needs stall_s before there is a
transfer to hang it on"), which is why this is recorded here rather than treated as a surprise: the
fix is to set the policy first, and the reason to write it down is that the guard's existence makes
the mistake LESS visible rather than more.

## I.50 The offers table was RAM, so a sleeping node forgot every offer about once a minute -- FIXED 2026-12-12

An offer a node has merely HEARD is the thing a fetch names. It lived in plain RAM, in a table
nothing ever wrote down -- and a sensor deep-sleeps, which reboots the chip. So a field sensor
forgot everything it had been told about on every cycle, and could never be told to fetch anything:
by the time a command arrived, the description it named was gone.

THE BENCH COULD NOT HAVE FOUND THIS. `NO_SLEEP_DEEP ?=` defaults to empty -- deep sleep is ON by
default -- and the bench deploys with `-DNO_SLEEP_DEEP=1`. The suites were not failing to test a
sleeping sensor; they were configured so that no sensor slept. A whole class of fault is invisible
to a bench that disables the thing that causes it.

AND A SECOND GAP UNDERNEATH IT: `iotdata_node_content_manifests_restore()` -- the sidecar restore,
fully built and heavily unit-tested -- was called by NO application. Only the unit tests, which
called it themselves and so always passed. On every class, no offer survived a restart at all.

WHY NOT THE SIDECAR. A sidecar sits beside the bytes, and a heard offer usually has no bytes yet:
hearing is what comes before fetching. The sidecar cannot structurally hold the case that matters,
which is why this is node state (`iotdata_node_state.h`) and not more sidecar.

WHAT IS STORED, AND THE CLOCK. The description as the MANIFEST TLV value the packer already builds
(one encoder for the air, the sidecar and this, so a stored row and an advertised one cannot
drift), plus `local` and `told`, which are ours and are not on the wire -- `local` because only a
local row may be advertised, and restoring an authored offer as a heard one would silence an
advertiser for ever.

NOT THE TICK STAMPS. `hw_time_ms()` reads esp_timer and restarts at zero on every wake, so a stored
tick is worse than useless: it reads as an instant in a different clock. Each row therefore carries
a stamp on `sched_clock_ms` -- RTC-held, monotonic, fed the deep-sleep span -- and the restore has
three cases: a usable stamp gives an EXACT age across a sleep; a stamp in the FUTURE means the RTC
was lost (the power went out) and the row is re-anchored to now and lives its stated expiry again;
no stamp means the owner never fed a clock in, treated the same way. Conservative in the one
direction that cannot lose data -- an offer kept slightly too long can still be fetched or swept,
where one expired early is simply gone.

A STAMP AND NOT AN AGE, which is the part that would have failed quietly. The image is packed when
the table CHANGES, so a stored age would be the age the row had when last written -- for ever. An
offer in a quiet node would never grow old.

PER CLASS, MATCHED TO HOW EACH WRITES. A sensor packs immediately before its write-through flush and
touches nothing, because that flush is unconditional every cycle and the only risk is a stale image.
A relay and a gateway use `persist_sync()` + `touch()`, because their state is written on a deferred
tick and touching every tick would rewrite flash every minute for a table that moves a few times a
week.

TWO ORDERING TRAPS, both silent. The state store forbids registering a block after its one-shot
load, and on both the sensor and the gateway the content store is set up on the wrong side of that
load -- so the registration had to be split out and hoisted, as the relay already did for its OTA
record. A block that misses the load keeps its defaults and forgets everything: the very bug this
fixes, reintroduced by ordering.

Proven on hardware 2026-12-12: an offer was heard, the advertiser was then told to FORGET it so
nothing could re-tell it, the sensor was reset, and it still answered for the offer over the air --
with `expiry_mins` 10077 rather than 10080, so the three minutes that had passed were carried
across the reset rather than lost. Corroborated by the node's own boot log (`state: persistence
restored, blocks=3/8 bytes=996/2048` and `content: 1 offer(s) remembered across the restart`).

`IOTDATA_NODE_STATE_BYTES_MAX` went 1024 -> 2048. Measured afterwards, that was HEADROOM and not a
requirement: a sensor holds 996 bytes and a gateway 630, so both would have fitted. 996 of 1024 is
97% full, which is close enough to be worth the raise, but the earlier claim that it would not fit
was wrong.

## I.51 Opportunism: a node takes the answer to somebody else's question -- **BUILT 2026-12-12**

Two nodes fetching the same object ask at different moments and listen at different moments. On a
shared medium the answer to one of them goes straight past the other, and until today the other
counted it and threw it away -- `stat_ignored++` on the relay, a bare `return false` in the platform
runtime. The bytes were free and were refused.

**THE MODULE HAD ALREADY WRITTEN THE FIX.** `on_chunks` rejects a foreign id with the comment
"somebody else's transfer, overheard", and the stale-tag arm says in as many words: "the cheap fix
is to accept a stale tag whose bytes still land on the mark: the offset check and the final checksum
are what actually keep us honest, not the tag". That is exactly what a snarf is, so it is one
function with an `overheard` flag and two doors -- not a second copy of the assembly rules, which
are the rules a checksum failure cannot localise.

**WHAT A SNARF MAY DO**, and the list is short because every item is a refusal:

| condition | answer |
|---|---|
| no transfer of ours running | refused, first test |
| CHUNKS for an id that is not the one we are fetching | refused on the id, no counter touched |
| a run that does not land on our high-water mark | skipped, exactly as our own would be |
| a foreign TAG, bytes on the mark | **TAKEN**, counted `stat_snarfed` |

`stat_snarfed` is counted APART from `stat_served` deliberately: served bytes cost us an ask and are
what the re-ask arithmetic is judged on, snarfed bytes cost nothing, and one counter for both would
make an opportunistic transfer look like an efficient one.

**THE SEAM IS NARROW ON PURPOSE, AND IS NOT THE OFFER DOOR.** A foreign frame is NOT routed to the
`content` callback, because that is where a MANIFEST arrives and "nothing off the air may touch an
offer of ours" is the rule the manifest audit called chief -- one frame could otherwise destroy a
gateway's image. So there is a second callback, `content_overheard`, wired only to the snarf. A node
that does not register it behaves precisely as it did before the hook existed.

**IT IS NOT A MESH AND NOT A CACHE.** We do not relay, do not answer, and do not remember an offer
we were not sent. A relay that could ANSWER is a separate, unbuilt thing -- see the proposal below.

**AND THE SEQUENCE DOES NOT SOFTEN FOR IT.** A snarfed run lands on the high-water mark or it is
skipped, so two requesters help each other only where their progress happens to meet. That is a real
limit of sequential assembly, not an oversight: the 5 K rung is where the VALUE of this gets
measured rather than assumed, and it may well turn out to be modest.

**PROVEN ON THE HOST, NOT YET ON THE AIR.** Two unit tests: one asserts the ordinary door refuses
the bytes (`ERR_STATE`, `stat_stale == 1`) and the snarf door then takes the very same bytes to a
complete, checksum-verified object -- the ordering is the proof that the snarf is what changed the
outcome. The other walks the three refusals. Mutation-checked: dropping `!overheard` fails exactly
the four assertions that matter.

## PROPOSAL (unbuilt): a relay that can ANSWER

Every transfer proven anywhere is served by the gateway, because `node_content_attach` on the relay
takes no request handler -- the gateway's takes four callbacks, the relay's three. So
sensor-to-relay transfer is not a gap in the suites, it is a gap in the product, and it is the one
line of `doc/content-coverage.md`'s class table that bounds the whole file.

**NOT BY COPYING THE GATEWAY'S RESPONDER.** That is ~60 lines of application code wrapping one
platform call (`iotdata_node_content_transfer_answer_from`), and a second copy would be a second
place for the serving rules -- the radio's room (I.21), the maxframes ceiling, the drop hooks, the
stop-on-refusal rule -- to drift. The shape that does not rot is a platform responder taking a send
callback, with the gateway moved onto it and the relay then getting it for nothing.

**WHY IT WAS NOT DONE ON 2026-12-12.** It touches the one node every content suite depends on, and
"small reviewable steps, because every one gets flashed" applies most exactly where a mistake takes
the whole suite with it. The snarf above was done instead: it is additive, inert unless registered,
and it is what the 5 K rung actually needs.

---

### SHARPENED 2026-12-12 night, so the decision is a yes/no and not a design session

Read `iotdata_gateway_node_content.h:155-233` (`gateway_content_request`) with this list beside it.
Of its ~60 lines, **four things are the application's and the rest is not**:

| in the gateway today | what it really is |
|---|---|
| `iotdata_node_drop_should(RX/TX, ...)` | platform already, on both nodes |
| `_gateway_content_node->room()` | "how many bytes will my radio take" -- a callback |
| `node_send_down(node, out, n, from, TLV_CONTENT, false)` | "put this frame on the air at that station" -- a callback |
| `PRINTF_INFO`/`PRINTF_WARN` | the caller's, per the node-header rule: *the facts and a formatter, and the caller picks the level* |

Everything else -- the RANGES check, I.21's radio-room sizing, the `maxframes` ceiling being a
ceiling and not an instruction, `skip` accumulating across frames, break-not-continue on a dropped
answer, stop-on-refusal because the requester's own quiet clock is better informed -- is serving
POLICY with no application content in it, and is exactly the set of rules that must not exist twice.

**THE SIGNATURE, so the seam is arguable before it is written.** In
`iotdata_node_content_transfer.h`, beside `answer_from`, which it wraps:

```c
typedef size_t (*iotdata_node_content_serve_room_fn)(void *ctx);
typedef bool   (*iotdata_node_content_serve_send_fn)(void *ctx, uint16_t to, const uint8_t *tlv, size_t len);

typedef struct {               /* what happened, for the caller to log in its own voice */
    uint32_t frames, chunks;
    size_t bytes;
    uint32_t id;
    uint8_t tag, maxframes;
    bool refused;              /* the radio or a drop rule stopped the burst early */
} iotdata_node_content_served_t;

/* Answer one RANGES request. Returns false when there was nothing to say. */
bool iotdata_node_content_serve(iotdata_node_content_t *c, uint16_t from,
                                const uint8_t *req, size_t reqlen,
                                iotdata_node_content_serve_room_fn room,
                                iotdata_node_content_serve_send_fn send, void *ctx,
                                iotdata_node_content_served_t *out);
```

Two callbacks and a context, which is the shape `iotdata_node_content_manifests_*` already uses for
origination -- so it is not a new pattern, it is the existing one applied to the other direction.

**THE FOUR CALL SITES.**
1. `iotdata_node_content_transfer.h` -- the new function. Pure; no node state, no clock (the
   gateway's comment on why `now_ms` is unused stays true and moves with it).
2. `iotdata_gateway_node_content.h` -- `gateway_content_request` becomes the drop hook, one call,
   and one `PRINTF_INFO` of the returned struct. This is the step that must regress nothing.
3. `relay_node.h` -- `node_content_attach` gains the request handler it does not have. A SETTER
   beside `node_content_overheard_attach` rather than a fifth argument, for the reason that setter
   already gives: the host suite calls `node_content_attach` and has no interest in serving.
4. `relay_node_content.h` -- `relay_content_request`, the mirror of the gateway's: the RX drop hook
   above it (I.46 ordering), `node_downstream_originate` as the send, and `ESP_LOGI` of the struct.

**THE ORDER THAT KEEPS IT REVIEWABLE, and it is three commits and not one.**
(i) add the platform function with host tests and NO caller -- inert, provable, nothing deployed
behaves differently; (ii) move the gateway onto it -- the risky step, and the one whose whole
success criterion is *every existing content suite still passes unchanged*; (iii) register it on the
relay, which is the only step that adds a capability.

**HOW IT IS PROVEN, and the host half comes first because it can.**
`test_node_content_lifecycle.c` already stands up four nodes and moves real frames between them, so
a relay-serves-a-sensor exchange is a host test and not a bench test. The bench then needs the thing
the matrix has never had: a transfer whose holder is the RELAY. Two new items, one object each,
sensor as requester -- and crucially `node.content_transfer_one_frame` and `..._one_at_a_time`
become *parameterised by holder* rather than copied, since both already take their requester as an
argument.

**WHAT TO WEIGH.** It is the only thing standing between the suites and
`doc/content-coverage.md`'s whole class table, and it deletes 60 lines of application code while
adding a capability. Against: step (ii) is a change to the serving path of the one node that every
content suite depends on, so a mistake there reads as "content is broken" everywhere at once. The
mitigation is that (ii) is separable, individually revertible, and has an exact success criterion
that costs one suite run to check.

## I.52 A withdrawn offer can come back, and a revoked one comes back describing nothing -- **FOUND 2026-12-12, FIXED 2026-12-12**

Found while working out why the test harness needed two passes to clear an offers table. The harness
workaround is in place; the product issue is not, and it is the more interesting half.

**THE WINDOW.** On a relay and on a gateway the offers image is written by
`iotdata_node_content_manifests_persist_sync()` + `iotdata_node_state_touch()` on the MANIFESTS
tick, and `iotdata_node_state_tick()` then writes at most once per
`IOTDATA_NODE_STATE_SAVE_MS` -- **60 seconds**. So from the moment an operator's `forget` or
`revoke` takes effect in RAM, there is up to a minute in which the stored image still describes the
old table. A restart in that minute restores the row.

(A sensor does not have this: its flush is write-through and unconditional at the end of every
cycle, which is why the log-only path needed no workaround.)

**WHY REVOKE IS WORSE THAN FORGET.** The two halves of a revocation do not share the window:

| half | when it becomes durable |
|---|---|
| the bytes are destroyed | **immediately** -- the store writes through to the filesystem |
| the row is cleared | up to 60s later, on the state tick |

So a node restarted inside that minute comes back **offering content it does not have**, and the
§3 re-origination cadence will then advertise it. A requester hears a manifest, asks, and is told
"we have none of it" -- by the node that just offered it. That is a worse state than either half
alone, and it cannot happen on a sensor.

**TWO FIXES, AND THEY ARE COMPLEMENTARY RATHER THAN ALTERNATIVES.**

1. **Flush on an operator mutation.** A forget or a revoke is rare and deliberate; spending one
   flash write to make it durable before the node says it is done is the honest cost. This fixes the
   operator-intent case exactly, and is where I would start.
2. **Refuse an incoherent row at RESTORE.** A row marked `local` whose bytes the store does not hold
   cannot be served, so advertising it is a lie whatever caused the divergence. Dropping it at
   restore is an invariant rather than a patch for one race -- and it catches any OTHER way the two
   can diverge, which is the better property. NB it applies to `local` rows ONLY: a `heard` row
   legitimately has no bytes, because hearing precedes fetching.

(2) needs the store at restore time, which `..._persist_restore()` is not currently given -- three
call sites and the unit tests. (1) is app-level, because persistence is wired per application.

**NOT FIXED TONIGHT, deliberately.** It is a narrow race, the harness is no longer fooled by it, and
both fixes touch the module and the three applications that this session has already changed a great
deal. Reviewing I.50/I.51 against a diff that also re-shapes the restore signature is worse value
than reading this paragraph. Measured from the code, not reproduced on hardware -- reproducing it
means a restart inside a 60s window, which is the kind of test that wants the fix to exist first.

---

### ADDENDUM, two hours later: the bench reproduced it, by a path this entry does not list

`node.content_manifest_expire/expiry_withdraws_durably` failed on the relay with the lapsed row
intact across the restart:

```
FAIL  AND IT STAYS WITHDRAWN across a restart
      still present: f1b006 96 bytes, 3 chunks, crc64 0x9EDEC827..., gen 2, 1m, ours, lapsing-0.1
```

**THE PATH I DID NOT NAME WAS THE COMMONEST ONE.** Everything above is about an operator's `forget`
or `revoke`. The withdrawal that actually failed is the one the MANIFESTS TICK does by itself -- an
offer reaching the end of its stated life -- and it goes through the same `touch()` and therefore
the same 60s window. So does the operator's age broom, and so does a narrowed cap trimming the
table. I enumerated the two withdrawals a person asks for and missed the three the node does on its
own, which between them are every withdrawal that will ever happen in a field.

**AND IT NEEDED NO CONTRIVED TIMING.** The entry says reproducing it "means a restart inside a 60s
window". It means nothing of the kind: the suite lapses an offer and restarts the node on the next
line, because that is the natural way to ask whether a withdrawal is durable. Any test of
durability lands inside the window by construction. The race is only narrow in the sense that a
person would have to be quick; a test is quick by nature, and so is a power cut.

**WHY IT HAD BEEN PASSING.** Before I.50 the offers table was RAM, so the restart cleared it
whatever had been written, and the assertion passed for a reason that had nothing to do with what it
claimed. I.50 made the claim real and the claim was false. (The same item passes on the GATEWAY,
whose durable record for an offer of its own is the sidecar beside the bytes, written on the spot --
which is exactly why the asymmetry went unnoticed: one class had a second, synchronous record.)

**THE FIX, AND IT IS NEITHER OF THE TWO ABOVE.** The state module already draws the distinction this
needs, in its own words: `touch()` is for "coming back a little stale is merely lossy", `flush()`
for "coming back BEHIND is unsafe". A GAIN is the first kind -- the advertiser re-states its offers
on a cadence, so a lost row comes back by itself. A WITHDRAWAL is the second kind. So:

> **A withdrawal is write-through; a gain is write-behind.**

In `relay_node_content.h` and `iotdata_gateway_node_content.h`, where the owner already calls
`persist_sync`: flush when the manifests tick reports released rows (`gone > 0`, which is exact for
the three the tick does) or when the row count has SHRUNK since the last write (which catches the
operator's forget and revoke, arriving between ticks with no `gone` behind them). Otherwise touch,
as before.

The cost lands where it is rare: `persist_sync`'s own note is that a table changing a few times a
week must not rewrite flash every minute, and this adds a write only when a row LEAVES. Nothing
about the gain path changes, so the battery argument is untouched.

**THE RESIDUE, NAMED.** A withdrawal and a gain inside one tick window leave the count unmoved and
are written behind. On these nodes the manifests tick runs every few seconds, so the window is
small -- but it is not zero, and fix (2) above (refuse an incoherent `local` row at restore) remains
the invariant that would close it along with every other way the two records can diverge. It is
still worth doing; it is no longer the difference between a durable withdrawal and an imaginary one.

## I.53 "Nobody has stated this one" is a question the CONFIG framework cannot answer, and a fix that asked it stopped working -- **FOUND and WORKED AROUND 2026-12-12**

A one-line change undid a fix that had been measured working the day before, and the reason is a
property of the config store that is documented, deliberate, and easy to forget.

**THE SHAPE OF THE MISTAKE.** A windowed node has to pace its content re-asks on its own cycle: an
answer that misses a receive window cannot arrive until the next one, so one exchange is worth the
holder's drain PLUS a whole cycle. The sensor template derives that (`roundtrip = cycle_s +
ROUNDTRIP_S`, `reask = roundtrip + 10`) and it worked -- a kilobyte went `asked 3, served 6, chunks
32, skipped 5` and the checksums matched.

Then the same block was made config-aware, so that an operator could override it, using what looked
like the module's own precedence:

```c
if (pol.reask_s == 0u) pol.reask_s = derived;   /* 0 means "I am not stating this one" */
```

**AND THAT TEST IS ALWAYS FALSE.** The config store is DENSE -- `save()` writes every row and
`load()` applies defaults and then overwrites them -- and the config default for each of these rows
*is* the build default. There is a `_Static_assert` in `iotdata_node_content_transfer.h` pinning
them together as "one number in two places", which is a good property for a different reason and
this one's undoing. So `iotdata_node_config_u16(CONTENT_TRANSFER_REASK_S)` returns **25** on a node
nobody has ever configured, the derivation never ran, and the sensor went back to always-on timings:

```
content: pacing -- re-ask 25s, round trip 20s, store patience 90s (cycle 60s, configured)
content: transfer of 001013 ended (asked 3, served 2, chunks 12, skipped 5, stale 0)
content: 001013 no such content id
```

A 25s re-ask on a 60s cycle asks again twice before any answer can physically land, and a 90s
patience ends the insert inside two cycles. **It is I.37 in its third costume**: four healthy-looking
counters and no object. (The first costume was the build defaults themselves; the second was setting
the policy AFTER `transfer_begin`, so the widened tolerance never reached the store.)

**THE FRAMEWORK ALREADY SAYS SO, AND NAMES THE FIX.** `iotdata_node_config.h`, beside
`_iotdata_node_config_written`:

> *A per-row CHOSEN flag ... is the right answer: it records the DECISION, survives a reboot and
> survives a firmware change. It is sequenced with the SETTINGS lift because that already needs an
> image format change ... AND NOT differs-from-default, WHICH IS THE TRAP.*

So the question "has anybody told this node otherwise" is not answerable today by design, and the
thing that would answer it is deliberately deferred (see I.25). A `!= default` comparison is not a
substitute: change a default and every untouched row starts reporting as deliberately chosen.

**THE WORKAROUND IS TO STOP ASKING.** The derivation is applied as a **FLOOR** over whatever the rows
say, in the same direction and for the same reason `policy_set` raises `stall_s` and never shortens
the re-ask:

> Raising a re-ask period spends LESS airtime on a shared medium, so it is the safe way to be wrong;
> and a period below one cycle guarantees asking again before an answer can arrive.

An operator who states 300s keeps 300s. One who states 25s on a 60s cycle gets 90s, because 25s is
not a figure the hardware can honour -- the same judgement as a store refusing to be more patient
than its own writer. `stall_s` is not computed at all: `policy_set`'s clamp derives the only value
that can be right from the other two, and it is the one of the three an operator cannot get wrong by
stating it too small.

**WHAT TO TAKE FROM IT, beyond the arithmetic.** The precedence rule "0 means unstated" is sound
*inside a module*, where a caller fills a struct and a zero really is a caller's silence. It does
not survive being read out of a dense persistent store, where every field always has a value. A
seam that carries intent needs somewhere to record intent, and until the CHOSEN flag exists the only
honest options are a floor (take the operator's figure unless it is impossible) or a separate row
that means "derive" explicitly. A floor costs nothing and cannot be forgotten.

**AND THE LOG LINE WAS LYING TOO**, which is why this took a run to find rather than a reading. It
ended `, configured` or `, derived` on exactly the test that is always false, so it said "configured"
on a node carrying no configuration. It now reports whether the WINDOW raised anything -- `, raised
to what a window allows` against `, as configured` -- which is the one thing a reader cannot work out
from the three numbers, and was the difference between a transfer that completed and one that did
not.

## I.54 A duty-cycled requester asks without checking it will still be listening; and on a deep-sleep build the hold that was meant to help it is a hang -- **FOUND 2026-12-12, (a) FIXED, (b) DECIDED 2026-12-13: option (B)**

Two faults on one path, found an hour apart: the first on the bench, the second by reading the code
the first one led to. They are the same mistake at two levels -- **being awake is not the same as
listening** -- which is the third time this tree has paid for that distinction (the console lock's
notes record the other two).

### (a) THE ASK WENT OUT WITH 20 MILLISECONDS OF WINDOW LEFT -- fixed

`node.content_transfer_one_frame`'s 128-byte object to a sensor:

```
sensor:   content: transfer of 00101a ended (asked 3, served 0, chunks 0, skipped 0, stale 0)
gateway:  057D asked for 00101a attempt 1 -- 1 of 4 frame(s), 4 chunk(s), 135 byte(s)
          057D asked for 00101a attempt 2 -- 1 of 4 frame(s), 4 chunk(s), 135 byte(s)
          057D asked for 00101a attempt 3 -- 1 of 4 frame(s), 4 chunk(s), 135 byte(s)
```

The holder answered **every ask, in full**. The requester received **none of them**, and all four of
its counters are zero -- so the chunks never reached the transfer at all, which rules out the snarf
door, a stale tag and a skipped run alike. (That the summary line could not rule out the snarf door
without a journal and two logs is why it now prints `snarfed` as well.)

**THE CAUSE IS A TIMESTAMP.** The sensor's own log:

```
I (576186) content: fetching 00101a, 128 byte(s), 4 chunk(s)
I (576246) receive: window closed (13 frame(s) heard, 7 for us)
```

The `content-fetch` command arrived **60ms before the window shut**, so the first ask went out into
a window that was already over. An answer is not instant -- the holder reads the ask on its own
tick, builds a burst and airs it, measured at 5-10s here -- so it arrived during the sleep. Then the
90s re-ask against a 60s cycle kept missing. The same run's KILOBYTE, to the same node from the same
holder, asked 4s after a window opened, had its first chunks 5.2s later and completed clean. The
entire difference between the two was where in the window the ask fell.

**AND THE ASK IS THE EXPENSIVE THING TO WASTE**, which is what makes this worse than slow:
`transfer_ask()` counts the attempt and stamps the quiet clock, so an ask that cannot be answered
also buys a whole re-ask period of silence. Three such asks exhausted a 260s tolerance having
achieved nothing.

**FIXED, in three parts, all in the sensor template:**

1. `iotdata_node_window_left_ms()` (new, in the runtime) and a guard in `_iapp_content_ask` placed
   **before** `transfer_ask()`: no ask leaves unless the window has a round trip left in it. The
   margin is the BUILD's `ROUNDTRIP_S` (20s) and not the derived figure (80s) -- the derived one
   measures ask-to-answer *across a sleep* and would exceed the window, refusing every ask ever.
2. `stat_asked == 0` is itself a reason to ask, so a first ask the guard refused goes out at the
   next window with room rather than waiting a full re-ask period for `due` to come true.
3. **The re-ask period is rounded up to a whole cycle** (90 -> 120 on a 60s cycle). With (1) in
   place every ask leaves near a window's start, so the real interval between asks is always a
   multiple of the cycle whatever the policy says -- and `policy_set` derives the store's patience
   from that number, so an understated period understates the tolerance and the insert can be
   abandoned between two asks that were always going to be that far apart.

### (b) ON A DEEP-SLEEP BUILD, A TRANSFER IN FLIGHT HANGS THE NODE -- mitigated, not fixed

Found by reading `iapp_sleep()` after (a). This one **cannot be reproduced on this bench**, which
builds `NO_SLEEP_DEEP=1` -- the same blind spot that hid the offers-persistence bug, and the second
time it has mattered.

The light path (`deep == false`) delays and **never consults the inhibitor registry at all**. The
deep path does, and this is the shape of it:

```
lora_stop();                                     /* the cycle's exec ends here */
...
while (iotdata_node_sleep_inhibited(now, &why)) {   /* "sleep: NOT ALLOWED -- deferring" */
    diagnostics_tick(); console_tick(); content_tick();   /* the STORE, not the transfer */
    delay(10);
}
esp_deep_sleep(...);
```

- a transfer in flight **is** an inhibitor (`_iapp_content_inhibits_sleep`), so it is one of the
  things that puts the node in this loop;
- `iotdata_node_content_transfer_active()` is a plain flag that **only
  `iotdata_node_content_transfer_tick()` ever clears**;
- that tick was **not called in this loop**.

So a transfer still live when the cycle ended held the node here with no path out: awake, powered,
radio already stopped, and nothing able to time the transfer out. On a battery node that is a hang,
not a delay. `_iapp_transfer` is a plain static rather than RTC-held, so the transfer could not have
survived the sleep anyway -- which is *why* it inhibits sleep, and is the knot at the centre of this.

**MITIGATED** by ticking the transfer in that loop, so its own stall tolerance expires and the loop
exits. It is safe to call there only because of (a): `_iapp_content_ask` now refuses while the window
is shut, so the tick cannot try to air a re-ask into a stopped radio -- which is precisely the fault
the console lock's note records as `uart driver error` from a locked sensor writing to a UART that
did not exist yet.

**THE MITIGATION DOES NOT MAKE IT WORK.** A node held in that loop is deaf, so the transfer can only
ever stall. With a 60s cycle and a 120s re-ask, every transfer of more than one burst straddles a
cycle boundary -- so on a deep-sleep build transfers would reliably *fail* rather than hang. The
real answer is a design choice, and it is Matt's:

**(A) HOLD THE NODE AWAKE WITH THE RADIO UP.** The receive-window loop is already the one place that
holds the node while listening; what breaks the hold is the `cycle_due_ms` yield, which drops out to
the cycle and thence to the sleep decision. Re-enter the receive loop while a radio-needing inhibitor
is held, instead of sleeping. Simple and local; costs battery for the duration of a transfer, bounded
by `stall_s`.

**(B) LET A TRANSFER SURVIVE A DEEP SLEEP.** Make the transfer state RTC-held and the store's insert
resumable (both backends are append-only with a `wr_held` mark, so resuming is reopening and
appending), then **drop the sleep inhibition for transfers entirely**. The node sleeps normally,
wakes, opens its window, and the cycle-quantised re-ask goes out at the opening: one burst per cycle,
no extra awake time at all.

**(B) is the one that fits what (a) just built** -- a re-ask that is a whole number of cycles is
already a description of "one exchange per cycle" -- and it is the only one of the two that suits a
node expected to run for years on a battery. It is also the larger change, and it touches the store.
(A) is a day's smaller and would unblock a field OTA sooner.

**DECIDED 2026-12-13 (Matt): (B).** Three things settled it, and the first is decisive:

- **(A) does not scale to the work that is coming.** It holds the radio up for the life of a
  transfer, bounded by `stall_s`. Tolerable at 5 KB; at the 100-250 KB rungs (I.61) it is hours of
  radio-up time on a battery node. So (A) is work that would be thrown away -- and the argument for
  doing it first, unblocking a field OTA sooner, does not apply while OTA distribution is parked.
- **(B)'s bad case is already handled.** A transfer lost to a cold boot or a brownout leaves an
  orphan scratch, and `iotdata_node_content_begin`'s startup sweep already reaps exactly that
  (*"scratch nobody took, reaped"*). RTC memory survives a panic and not a brownout (I.12, on
  silicon), so the uncovered path is the one with a sweep behind it.
- **AND IT IS ADJACENT TO I.7's OPTION 1 RATHER THAN THE SAME WORK, which is a correction to what I
  said when these were being decided.** I called them one mechanism; building (B) showed they are
  not. (B) needs the transfer to SURVIVE a sleep, and it then runs on the ordinary transmit cadence:
  sleep, wake, open the window, and the cycle-quantised re-ask goes out at the opening -- which is
  what this entry's own description of (B) says. I.7's option 1 is a different claim: that the sleep
  should WAKE for a window, so the delay a node states is accurate by construction. (B) is useful
  without it and was built without it.

**ONE SUB-REQUIREMENT NEITHER OPTION NAMED**, and the answer turned out simpler than the one this
entry first proposed. A resumed insert's patience must not be measured from before the sleep:
`hw_time_ms()` restarts at zero on every wake, so carried-forward stamps make `now - last_ms`
underflow to about four billion and every patience in the module expires on the first wake -- the
fault this decision exists to remove, wearing a new hat. I first wrote that this needed a
sleep-surviving clock on the model of I.50's offers table. **It does not: it needs a RESTAMP.**
`stall_s` and `reask_s` ask *how long since something happened*, and the honest answer across a
sleep is "since I was last awake" -- a sleeping node was not listening, so the holder's silence
during it is not evidence about the holder. One line in each resume, and no second clock to keep in
step.

### BUILT 2026-12-13 -- the store, the transfer and the sensor; NOT the window wake (I.7's option 1)

**THE STORE CAN PICK UP AN INSERT ITS WRITER DID NOT SURVIVE.** `d_filestore_t` gains an OPTIONAL
`resume(ctx, id, total, held)` -- reopen for append, report the length that is actually on the
partition. Implemented on esp32 ("ab", and the length from `stat`), on the RAM test store, and
deliberately left NULL on linux with the reason written at the vtable: nothing on a Linux host deep
sleeps, and the gateway is a holder rather than a requester.

**AND `iotdata_node_content_insert_resume()` RE-SUMS RATHER THAN TRUSTING A RETAINED CRC.** The
caller hands back the insert's IDENTITY (real id, scratch id, size, promised hash) -- the part only
it can have kept -- and the module establishes everything derived: the offset from the store, and
the running checksum by reading what is there. Carrying `crc_have` across in RTC memory would have
been one read pass cheaper and is REFUSED, because I.12 measured on silicon that RTC survives a
panic and not a brownout: a resume that trusted a stale running sum would manufacture, at exactly
the moment a battery node's supply dipped, an object that assembles to full length and fails its
checksum at commit. **That is I.59, built on purpose.** Re-summing makes every retained value
advisory -- wrong or missing, and the transfer simply starts again.

**A REAL DEFECT FELL OUT OF BUILDING IT, and it is I.60's rule in the second of the two places that
needed telling.** `content_begin()`'s startup sweep reaps every scratch nobody has claimed -- so on
a duty-cycled node it would have reaped, on every wake, the very bytes just reopened, and the
symptom would have been a transfer that restarts for ever with every counter reading healthy. The
sweep now excludes the LIVE scratch, and the ORDER is load-bearing: resume first, then begin. Both
halves mutation-proved (remove the exclusion and the unit test fails at the reap, the append and the
commit).

**THE SENSOR KEEPS THE TWO THINGS A RESUME NEEDS.** `_iapp_transfer` is RTC-held, and a small
RTC-held `_iapp_insert_keep` carries the identity with its own magic -- RTC_NOINIT is GARBAGE on a
cold boot, not zeroes, so "is there a transfer to resume" cannot be answered by looking for a
non-zero id. Written at the one site that starts an insert (the scratch id is only knowable after
`begin`), checked against `cold_boot` as well as the magic, and both halves are cleared together
because half a state is worse than none.

**THE SLEEP INHIBITOR WAS RETIRED AND PUT BACK THE SAME DAY. I GOT THIS WRONG.**

I read "(B) lets a transfer survive a deep sleep" as "so nothing needs to stay awake for a transfer"
and retired `_iapp_content_inhibits_sleep`. The bench refused it inside the hour: every SENSOR item
in node.content_transfer_one_frame came back `asked 3, served 0, snarfed 0, chunks 0, skipped 10,
stale 0` and timed out at `stall_s`, while both RELAY items passed -- the relay never sleeps, which
is the shape of the clue.

**THE MEASUREMENT, which is the whole argument and is also the number the refinement needs.** A
sensor asks inside its 30s window; the gateway answers that ask about seven seconds later and the
down-frame leaves on its next drain tick. So the four-frame answer landed, three times running,
**13 to 15 seconds AFTER the window had closed**:

| gateway served (4 of 4 frames, 796 bytes) | sensor1's windows, in uptime |
|---|---|
| 11:42:12 | closed 1842096, next opened 1872356 |
| 11:44:13 | closed 1962666, next opened 1992926 |
| 11:46:14 | closed 2083206, next opened 2113476 |

**TWO TIMESCALES, CONFLATED.** (B) removes the need to stay awake ACROSS CYCLES, because a transfer
that sleeps can be picked up again. It says nothing whatever about the seconds between asking and
being answered WITHIN one exchange, and that gap -- not the sleep -- is what the predicate was
holding the radio open for. The 30s window was never the constraint; it is long enough twice over.

**RESTORED EXACTLY AS IT WAS, DELIBERATELY UNREFINED.** The bounded version is the right shape and
is strictly better than the original on a dead holder: hold the radio up only while an answer is
still plausible (`iotdata_node_content_transfer_quiet_ms(t) < roundtrip_s`, which extends through a
burst because every frame refreshes `moved_ms`), and let the node SLEEP between attempts instead of
waiting out the whole `stall_s` awake -- which is the hang this entry opened with, and which (B)'s
retention is exactly what makes safe. **It is not built, because the measured round trip above is
larger than the 20s `roundtrip_s` default it would be bounded by** (an ask early in a window plus a
13s post-close delivery is ~45s), so shipping it on today's figures would reproduce this same
failure in a narrower window and be harder to see. It wants `roundtrip_s` measured against the
gateway's real drain latency first. **That is now I.54's remaining work.**

**NEW COUNTER:** `stat_resumed`, apart from `stat_inserted`, because the two answer different
questions -- how many objects this node assembled, against how many sleeps it assembled them across.
It is the first thing to read if a duty-cycled node's transfers are mysteriously slow.

**WHAT IS NOT PROVEN:** this bench builds `NO_SLEEP_DEEP=1`, so the resume itself can never fire
here. The store and transfer halves are unit-proved; the RTC retention and the warm-boot resume are
read-and-reasoned only. That is the gap the "deep" test class is for.

**AND WHAT THE BENCH DID PROVE, which is the lesson worth more than the feature:** the one piece of
this change that `NO_SLEEP_DEEP=1` could still reach -- retiring the inhibitor -- was the one piece
that was wrong, and it took a system run to say so after a full green host suite and twelve green
gates. A unit test cannot hold a radio open. See friction P.54.

**A NOTE ON THE BENCH.** `NO_SLEEP_DEEP=1` has now hidden two defects in the content work. Neither
was subtle in the code; both were invisible in a run. A suite that exercises content on a node built
to deep-sleep is a gap, and the "deep" test class Matt has already specified is where it belongs.


## I.55 Every exchange of a transfer cost a whole re-ask period, so 5 KB to a sensor took nineteen minutes and did not finish -- **FOUND 2026-12-12, FIXED 2026-12-12**

**WHERE.** `iotdata_node_content_transfer_due()` in `iotdata_node_content_transfer.h`.

**THE MEASUREMENT, which is the whole of the case.** The 5 K rung's first ever run, one 5120-byte
object (160 chunks) to a sensor:

```
I (304766)  content: fetching 00101e, 5120 byte(s), 160 chunk(s)
I (310996)  content: 00101e 192 of 5120 bytes
I (434836)  content: 00101e 384 of 5120 bytes          <- 124s later
I (566316)  content: 00101e snarfed 6 chunk(s) from somebody else's answer -- 960 of 5120 bytes, free of charge
I (1457426) content: 00101e 4224 of 5120 bytes         <- nineteen minutes in, four fifths there
I (1777206) content: transfer of 00101e ended (asked 10, served 19, snarfed 3, chunks 132, skipped 35, stale 0)
```

Nineteen minutes for four fifths of 5 KB, and then abandoned. Nothing was broken: every burst that
was asked for arrived, the snarf door worked, the checksum would have matched. The transfer simply
spent most of its life **waiting with the medium idle**.

**THE CAUSE.** `_due()` paced on `quiet_ms()`, which is the later of the last ask and the last byte:

```c
return iotdata_node_content_transfer_quiet_ms(t, now_ms) >= reask_s * 1000u;
```

`moved_ms` is there for a good reason -- a multi-frame answer drains over several of the holder's
ticks, and re-asking in the middle of a burst bumps the tag and invalidates the rest of it -- but the
consequence was that a **successful** exchange restarted the same clock a **lost** one did. On a
sleepy node `reask_s` is quantised up to two whole receive cycles (120s: an answer that misses our
window cannot arrive until the next one, which is I.54's fix), and a burst is 24 chunks. So the
object advanced 768 bytes per 120s however well the air was behaving, and 160 chunks is seven
exchanges: fourteen minutes of floor, against a stall tolerance of 320s that only had to be unlucky
once.

**THE FIX: ONE CLOCK, TWO QUESTIONS.** `_due()` now says yes to either of

- **SILENCE** -- nothing for a whole `reask_s`. Unchanged, and deliberately so: a re-ask is a second
  request for bytes nobody sent, it spends airtime on a shared medium, and it may be answering a
  question the holder already answered (`stat_stale`).
- **PROGRESS** -- the last ask was answered **and** the answer has stopped arriving
  (`IOTDATA_NODE_CONTENT_TRANSFER_SETTLE_S`, 8s). This is a **continuation**, not a retry.

with a new `moved_since_ask` flag -- set when a run is written, cleared when an ask goes out -- as the
gate on the second arm.

**WHY THIS IS NOT "ASK MORE OFTEN".** The object's total ask count is set by its chunk count and the
burst size: seven asks for 160 chunks, before and after. What changes is *when* they are placed. So
the airtime per object is identical and the transfer stops leaving the medium idle while a job the
operator asked for sits half-written. And the fast arm is spent by the ask it buys: lose the answer
and the flag stays clear, so **the cost of silence is exactly what it was**. A holder that stops
talking cannot be hammered.

**WHAT IT IS WORTH, by class.** On an always-on node an exchange costs the settle delay instead of
`reask_s` (8s against 25s). On a sleepy node the app's own window gate -- no ask unless a round trip
of window remains -- means the continuation mostly fires at the **next window opening** rather than
eight seconds later: one exchange per cycle instead of one per two. 5 KB goes from ~14 minutes of
floor to ~7; 32 KB from ~86 to ~43; and the ~250 KB deep test from eleven hours to under six.

**IT DOES NOT DISTURB I.54(B).** That design shape -- a transfer that survives a deep sleep, with
one exchange per cycle at the window opening -- is exactly what this produces on a sleepy node. The
two agree; this one just stops the *other* cycle being spent on nothing.

**THE SETTLE DELAY IS SIZED ON THE INTER-FRAME GAP AND NOTHING ELSE**, because the one thing it must
not do is fire inside a burst. Measured on the same run, consecutive frames of one answer were 1.12s
apart, consistently; 8s is seven frame times. If `stat_stale` ever reads high, that is the number to
raise -- it would mean bursts arriving more widely spaced than this, which is a holder-side drain
rather than loss.

**COVERED** by `test_a_continuation_is_due_sooner_than_a_re_ask()` in
`iotdata-platform/tests/unit/test_node_content_transfer.c`: silence still costs the full period, the
continuation is not due inside the settle and is due on it, the flag is spent by the ask it buys, and
a duplicate run buys nothing.


## I.56 A blind downlink is sent twice, and the second copy ACTS -- minutes later, on an item that has moved on -- **FOUND 2026-12-12, HARNESS FIXED; the protocol question DECIDED 2026-12-13 (an empty CHUNKS answer, as a budgeted NAK)**

**WHAT HAPPENED.** `node.content_manifest_revoke_and_destroy`'s mid-transfer revocation item failed
two assertions on a node where the feature under test (I.48) was working perfectly:

```
I (429226) content: fetching 00101c, 1024 byte(s), 32 chunk(s)   <- the item's fetch
I (442116) content: offer heard -- no offer                       <- the revocation arrives
I (442146) content: transfer of 00101c ended (asked 1, ...)       <- abandoned within 30ms: I.48 works
I (444236) content: offer heard -- 00101c ... revmid-...-doomed    <- a QUEUED advertisement, after
I (486736) content: fetching 00101c, 1024 byte(s), 32 chunk(s)   <- A DUPLICATE FETCH, acting
I (799616) content: fetch 00101D refused -- wrong state           <- the next assertion, blocked
I (806616) content: transfer of 00101c ended (asked 3, served 0, chunks 0, skipped 0, stale 0)
```

Three mechanisms, each correct alone, composing into a failure:

1. **A command to a sleepy node is blind, so the harness sends it more than once** -- and the repeat
   is deliberately *discriminated* (`--again`) so that nothing dedupes it (see
   down-retry-needs-discriminator). The wait before the repeat was 35s, which is **shorter than the
   60s receive cycle the node can first act on it in**, so essentially every command to a sensor was
   sent at least twice. The second copy is queued and delivered whenever the down path next can.
2. **A revocation keeps no tombstone, on purpose** (§3, and I.52's note: a stored "this was revoked"
   is the live flag §3 warns against). So an advertisement of the same id built before the revocation
   and delivered after it legitimately **re-creates the row**.
3. **A fetch against a live row is accepted**, as it must be -- and the holder has destroyed the
   bytes, so nothing can ever arrive. The transfer then holds the node's one insert slot for the
   whole `stall_s` (320s on this class) and every other content job is refused `wrong state`.

**FIXED IN THE HARNESS**, at (1), which is the only one of the three that was actually wrong:
`_air_tell`'s wait between attempts is now a whole receive cycle plus the holder's drain (90s), and
four attempts rather than six so the outer bound barely moves. A retry is for a **lost** command; a
wait shorter than the cycle made it a retry for a **sleeping** one, which is the normal case rather
than the failure. The same reasoning applied to `_control_read`'s watch window, which was 25s against
a 60s cycle and therefore caught about one answer in three.

**THE OPEN QUESTION, AND IT IS A PROTOCOL ONE.** A requester asking for an object the holder no
longer has gets **silence** -- there is no "I don't have that" on the wire, so a destroyed object and
a lost frame are indistinguishable to the asker, and the only thing that ends the transfer is the
stall tolerance. Options, none taken:

- **(A) A REFUSAL TLV.** The holder answers an unanswerable RANGES with a short refusal naming the
  id. The requester can then abandon at once instead of waiting out `stall_s`. Costs a wire addition
  and one more thing a malicious station can say about an object it does not own -- which is exactly
  the ground I.52 and the foreign-manifest rule had to fight over, so it needs the same care: a
  refusal must only be believed from the station the manifest named.
- **(B) NOTHING.** `stall_s` already bounds it, the case is rare in the field, and silence is the
  one answer that cannot be forged. The cost is that one dead transfer blocks the node's only insert
  slot for five minutes.

My own reading was (B) for now and (A) when the relay becomes a responder. **Both were wrong, because
neither noticed what the wire already allows.**

### DECIDED 2026-12-13 (Matt): an EMPTY CHUNKS answer, and it is a NAK with a budget

**(C) THE ANSWER ALREADY EXISTS AND IS FOUR BYTES.** No new TLV is needed, and this is not a
work-around -- the protocol defines it outright. `IOTDATA_CONTENT_CHUNKS_SIZE` is *"the smallest
legal CHUNKS value: the header alone"*; `iotdata_content_chunks_valid()` returns true for it; and the
requester's `transfer_take` already decodes it, checks the tag, walks no runs and does nothing. The
holder, meanwhile, already DETECTS the case and deliberately declines to send:

```c
if (sent == 0u)
    return 0u; /* a header with no runs is a legal value, but it is not worth a transmission */
```

and the gateway's loop above it logs `and we have none of it -- saying nothing`. So the change is to
reverse that one judgement at that one site. **No new wire kind, no new authenticity surface, and
every receiver in the fleet already handles it correctly.**

**IT IS A NAK, AND THAT IS THE POINT (Matt).** *"without it, a node could just keep asking because it
gets silence."* Silence is indistinguishable from loss, so the only thing that ends a futile transfer
today is `stall_s` -- five minutes during which the node's one insert slot is held for an object
nobody has.

**AND A NAK MUST NOT BE FINAL, which is the refinement that makes this safe.** Matt: *"contemplate a
gateway that gets asked for something that it has a temporary loading failure or something. it would
nak, and the node will retry again in some period for a couple of times, before entirely giving
up."* A holder's "no" can be transient -- a store that failed to open, a file being replaced
underneath it (I.35 is exactly that), a cache that has evicted but could re-acquire. So:

- **the NAK ends the WAIT, not the TRANSFER.** The requester stops waiting out `stall_s` for *this*
  ask and asks again, rather than destroying the object's prospects.
- **the requester counts NAKs and gives up after a budget**, ending the transfer with
  `ERR_ABSENT` -- *no such content id*, which is what it was told. **That needs no new status**, and
  it separates two outcomes that both read as `timed out` today: a holder that says it has nothing,
  and a radio that says nothing at all.
- **progress clears the count**, on the same reasoning as `moved_since_ask` (I.55): two NAKs then a
  burst is a holder that recovered, not a holder on its last chance.

**THE HOLDER STAYS STATELESS, and this is a deliberate split.** It NAKs every ask it cannot answer;
it does not remember whom it has already told. `answer_from` is *"a function and not a state
machine"* by its own header, and giving it a per-(station, id) memory to suppress repeat NAKs would
be the first state it has ever had. **The requester counts, because the requester is the one that has
to decide to stop.**

**BUILT 2026-12-13, host-side and unit-proved; NOT yet deployed or system-tested.** What landed:

- `iotdata_node_content_transfer_nak()` in the platform, so the relay inherits it the day it serves;
- the gateway sends one at the single site that already detected the case and declined to speak
  (`and we have none of it -- saying nothing` becomes `-- refused, in 4 byte(s)`);
- the requester counts in `_take()` (consecutive `naks`, monotonic `stat_naks`), ignores an
  OVERHEARD empty answer -- somebody else's no, and four-bit tags make a coincidence not evidence --
  and clears the count on any progress;
- `_due()` gains a third arm so a NAK costs ONE ROUND TRIP instead of a whole re-ask period, and
  stops asking once the budget is spent;
- `_refused()` answers the budget question, and both requester classes act on it by aborting the
  insert with `ERR_ABSENT`.

**ONE THING THE BUILD SETTLED THAT THE DESIGN HAD NOT:** the round trip is measured from the ASK, not
from the NAK. The first draft of the unit test asserted otherwise and failed, which is the right way
to find out. A third timestamp for the NAK would be a second clock to keep in step -- the drift §9
forbids, and the reason `quiet_ms` is a function rather than a field -- and a NAK arrives a frame
time after the ask it answers, so the two differ by less than the jitter either way. The test now
says so in place.

**COVERED** by `test_node_content_transfer`'s *a NAK ends the wait, three end the transfer, and
progress forgives*, with both halves mutation-proved: disabling the `_due()` arm fails the round-trip
assertion; stopping progress from clearing the count fails both the forgiveness assertion and the
budget one.

**WHAT THE NUMBERS ARE (built as proposed):**

- **budget: 3 NAKs.** Three chances at a transient fault, and at one round trip apart it gives up in
  about a minute against today's five.
- **delay after a NAK: one `roundtrip_s`** (the policy's existing figure, default 20s) rather than a
  new one. A NAK is the opposite of progress, so `SETTLE_S` (8s, the continuation delay) is too
  eager, and a full `reask_s` would be back to waiting. "Ask again in one round trip" is what a
  transient fault wants, and on a duty-cycled node the policy floor quantises it to a receive window
  anyway -- which is the behaviour I.45's floor exists to produce.
- **a build constant now, a config row when something needs one.** I.45's three figures became rows
  because a test wanted to move them; adding a fourth on spec is the thing this project's own notes
  argue against. The constant lives beside `SETTLE_S` with this reasoning.

**AND THE CACHE'S TRANSPARENCY SAYS WHO MAY NAK -- Matt, 2026-12-13.** *"the relay cache will
effectively be transparent to the node. if the relay can't give a short-circuit response from the
cache, it just forwards on. so as with the mesh architecture principle, a node is not mesh aware. it
doesn't know that the chunk came back from the relay or from the gateway or whatever. it just asks
for ranges, and then collects them (as directed or opportunistically snarfed) from received
frames."*

That is the existing principle (ONE STATION ONE SEQUENCE; a node is not mesh aware) applied to
content, and it has a consequence the NAK design has to obey:

> **A NODE MAY NAK ONLY WHEN IT IS THE END OF THE CHAIN FOR THAT ASK.**

A relay that forwards has not declined -- it has **deferred**, and those are different statements.
If a forwarding relay also NAKed, the requester would spend budget on a node that never had the
authority to answer, and could give up while the real holder's answer was still in the air. The
budget only means anything if every NAK in it came from somebody who would have served if it could.

- **the gateway** is always the end of the chain (it has nowhere to forward to), so it NAKs whenever
  it cannot answer -- which is what is being built now;
- **a caching relay** NAKs only on an ask it does NOT forward. If it forwards, it says nothing and
  lets the answer or the NAK come back through it;
- **the requester cannot tell the difference and must not need to**, which is the principle holding.
  One NAK per ask reaches it, from whoever was last in line.

This is also why the holder stays stateless: "am I the end of the chain" is a fact about the node's
own configuration at that instant, not about the station that asked.

**TWO THINGS LEFT OPEN, both for the relay-cache exercise:**

1. **"I hold none of this object" vs "I hold none of the part you asked for"** are the same empty
   answer today, and the second becomes the common case once a relay serves from a partial cache: a
   requester should give up on the first and keep waiting through the second. The holder can tell
   them apart cheaply (it has already called `stat`), so this is a question of whether to spend a
   byte on a reason -- deliberately NOT spent now, because the requester's budget already bounds the
   futility.
2. **An overheard NAK could inform a second requester** that a holder has nothing, saving it its own
   `stall_s`. Attractive and speculative; it couples requesters, which is the opposite of what makes
   snarfing cheap (I.51). Noted, not proposed.


## I.57 "I am busy" and "you already have it" were the same refusal, so neither could be tested -- **FOUND and FIXED 2026-12-13**

**WHERE.** `_iapp_content_fetch` in the sensor template and `relay_content_fetch` in the relay, both
returning `IOTDATA_NODE_CONTENT_ERR_STATE` for an object the node already holds whole.

**WHY IT MATTERS, and it is not the wording.** `ERR_STATE` means *"something else is in progress, or
nothing is"* -- its own comment says so -- and it reaches an operator as `content: fetch <id> refused
-- wrong state`. The two situations behind that one word are opposites:

- **busy**: ask me again in a few minutes, and the thing you asked for will happen.
- **already held**: never ask again, there is nothing to do.

An operator told the first when the second is true goes looking for a transfer that does not exist.
And a suite could not assert either one: an item claiming *"a fetch of an object we already hold is
refused"* would have passed just as well against a node that happened to be busy with another
transfer -- the same shape as the three instrument faults of 2026-12-12 (friction P.42, P.43, P.45),
where the output a working feature produces is also the output a broken one produces.

**FIXED** by appending `IOTDATA_NODE_CONTENT_ERR_HELD` ("already held, whole") to the status enum --
appended, per that enum's own rule, because a value reaches a log and will reach a record -- and
returning it from both fetch paths.

**THE ORDER OF THE TWO TESTS IS PART OF THE CONTRACT, and the suite asserts it.** The manifest is
checked FIRST on both classes, so an object a node holds but nobody has described is `no such content
id` and not `already held`: a transfer verifies against what it was promised, and nothing promised
this. `node.content_store_inspect`'s last item walks all three cases in order.

**COVERED** by `node.content_store_inspect/the_two_refusals_a_fetch_can_give` (relay, at its
console) and by the over-air half of that file's sensor item.


## I.58 Three answers put on the air, not one chunk received -- **OPEN, and the experiment that would settle it is named below**

**WHAT WAS MEASURED (2026-12-13, node.content_store_inspect's sensor item).** A 128-byte object,
one burst, to a sensor 20cm from the holder:

```
I (367906) content: fetching 001022, 128 byte(s), 4 chunk(s)
I (687776) content: transfer of 001022 ended (asked 3, served 0, snarfed 0, chunks 0, skipped 0, stale 0)
```

Three asks over the 320s the store is told to be patient for, and **nothing**. The holder's journal
has every one of them answered and on the radio:

```
04:23:35.927 node: down -> 57D (142 bytes, tracked, content)
04:23:36.768 device-e22900t22: write: sent 142 bytes
04:23:36.770 content: 057D asked for 001022 attempt 1 -- 1 of 4 frame(s), 4 chunk(s), 135 byte(s)
```

**THE REQUESTER'S OWN COUNTERS SAY WHERE IT WAS LOST.** `skipped 0, stale 0`: nothing arrived and
was refused for landing off the high-water mark, and nothing arrived carrying a spent tag. The
content module was never offered a byte. The node was awake throughout -- it holds its receive
window open for a transfer and logs `receive: yielding a held window` at each cycle boundary -- and
the same object, asked for again as a fresh transfer eight minutes later, arrived on the first ask
(`asked 1, served 1, chunks 4`).

**AND IT IS NOT "BIG FRAMES DO NOT FLY".** The same night, on the same bench, the 5 KB rung moved
160 chunks to each of two sensors in frames of about 200 bytes (node.content_transfer_concurrent,
both copies crc-matched). Whatever this is, it is not the size.

**ONE OF THE THREE HAS AN EXPLANATION AND THE OTHER TWO DO NOT.** Attempt 1 was stepped on: the
relay put the rebroadcast of the sensor's own 13-byte request on the air 104ms into the holder's
142-byte transmission, and at 2400bps that frame occupies the channel for ~475ms --

```
04:23:36.768 write: sent 142 bytes          <- the answer, still transmitting
04:23:36.872 exec: ECHO to=57D var=0 len=13 <- the relay, transmitting over it
```

-- which is a collision, and a structural one rather than bad luck: both transmissions are triggered
by the same event (the sensor speaking), and the relay's forwarding delay and the holder's answer
latency are of the same order. **Attempt 3 had the air to itself** (`write: sent 142` at
04:27:36.447, nothing else until 04:27:38.161) and was lost anyway.

**THE CANDIDATES, and what each would predict.**

- **(A) collisions.** Explains attempt 1 exactly. Predicts attempt 3 should have arrived. It did not.
- **(B) the requester's radio was not in receive at that instant** despite the window being held --
  a yield boundary, or a reconfiguration between the ask and the answer ~850ms later. Predicts the
  radio reports nothing read.
- **(C) the frame was dropped above the radio**, in the node layer, before the content module. The
  down-frame dedup is the only thing there that discards silently. A chunks answer carries the ask's
  attempt tag, which the requester bumps per ask, so three answers to three asks differ -- but the
  tag is **four bits and a fresh transfer starts again at 1**, and the holder's own store said so out
  loud when the later transfer re-asked: `node: down -> 57D (142 bytes, duplicate, content)`. That
  frame still flew (the disposition only decides whether to HOLD it), so the dedup blocked nothing
  measurable tonight. It is an arrangement one wrap away from doing exactly this, though.

**THE EXPERIMENT.** One 128-byte fetch, nothing else on the air, the sensor's E22 at debug level, and
the holder's `write: sent 142` lined up against the sensor's `rx-forensic` read sizes. If the radio
never reports the bytes it is (A) or (B) and the next question is which; if it reports them and the
content counters stay at zero it is (C), and the dedup is the only suspect left. Everything needed is
already built: this is half an hour with `diag drop` off and one object.

**THE LOSS PATH THIS ENTRY RAISED IS REAL, AND SHARPER THAN FIRST WRITTEN.** Three facts, all
verified 2026-12-13:

- **A relay honours the down verdict and must** -- a flooding mesh node cannot re-forward a frame it
  has already seen, because that silence is what bounds the flood -- and downward dedup is keyed on
  the **FRAME HASH**, held for up to `IOTDATA_NODE_DOWN_TTL_MS_DEFAULT`, a **day**. So a byte-identical
  re-answer to a sensor reachable only through a relay is lost outright, with nothing at either end
  to say so.
- **Within one transfer, answers are told apart by the ask's attempt tag** -- but the tag is FOUR
  BITS, `(tag + 1) & 0x0F`, so it comes round every sixteen asks.
- **The 5 KB rung already makes 15 and 16 asks per object** (run `20261213-062806`). We are at the
  wrap boundary at the rung just certified; at 250 KB it wraps around forty times. Two asks sixteen
  apart from the same high-water mark produce the same ask, the same tag, and an identical answer.

So this is not a field-only nicety. It is on the path to the larger rungs. **It is also not what
caused the loss measured at the top of this entry**: on this bench the gateway reaches both sensors
directly and ignores the down verdict, correctly, by its role.

### The direction, and it is better than the one this entry first proposed

**Matt, 2026-12-13, on automatic discrimination in general:** *"i generally don't favour any
automatic use of discriminator ... it breaks deduplication and other things, so it needs careful
thought about the risks."* That is the position `iotdata_node_down.h` already argues at length
(*"NEVER ADDED AUTOMATICALLY ... a flood would not terminate ... a sleeping node would be handed
four copies of one command"*), and I.56 is the measured cost of extra distinct copies reaching a
sleepy node.

**His alternative: let the ASK open the gate, in the relay, for content only.** *"whether we treat
content as a bit of a special case, so we do allow overriding the dedup IF the sensor has
specifically asked for something ... in just the case of content, whenever anything is specifically
asked, then the relay will allow through anything that was previously sent, irrespective of how
recently."* It is deep packet inspection on CONTENT at the relay, which that node is getting anyway
for the cache work -- holding what passes it, answering from it, and suppressing or rewriting range
requests.

**WHY IT IS THE BETTER SHAPE, and the reason is structural rather than a matter of cost.** Dedup
identifies a frame by its BYTES. The gate identifies it by **the ask it answers** -- and the relay
is the one node that knows both halves, because the ask went up through it. Under that identity
**the four-bit tag wrap stops mattering at all**: the relay is matching an answer against an ask it
forwarded seconds ago, not against a hash it remembers from yesterday. It costs no airtime, no wire
change and nothing on any holder, and it leaves every other table exactly as designed -- upward
dedup on {origin, sequence} untouched, so floods still terminate, and blind commands still get their
one copy.

**WHAT THE DESIGN HAS TO SETTLE (open, for the relay-cache exercise):**

1. **What opens it.** An up CONTENT frame whose value decodes as `RANGES`, yielding (asking station,
   content id, tag). The relay already holds the library's decoder, so this is parsing it has.
2. **How much it admits.** Not one frame: an ask may legitimately be answered with up to `maxframes`
   frames (4 today, 15 at the wire's ceiling -- I.61). **The ask states its own `maxframes` byte**,
   so the budget can be read straight off it and needs no policy of its own. That is the attractive
   answer; a time window from the transfer policy's round-trip figure is the alternative.
3. **What it is keyed on.** (station, id, **tag**), not (station, id). With the tag, admitting a
   frame is correct by construction -- it answers the ask we just saw. Without it, a genuinely stale
   answer from a previous transfer slips through while the gate is open, which is the case dedup was
   protecting.
4. **How it closes.** Budget spent OR window elapsed, whichever first -- otherwise a burst that is
   lost in the air leaves a gate open behind it.
5. **How many at once**, and the eviction rule when the table is full. A fleet-size question.
6. **THE RISK MATT ASKED ABOUT, stated plainly.** A forged or replayed ASK opens a gate; §8 has no
   authenticity by design. The blast radius is bounded on three sides: admitted frames must be
   addressed to the asking station, the bytes they carry are checked by that station's own crc64,
   and sequential assembly discards anything landing off its high-water mark. So what a forged ask
   buys an attacker is wasted airtime at one relay -- not corruption at a sensor, and not a path to
   anything it could not already do by advertising a lie.
7. **WHERE THE EXCEPTION MUST BE RECORDED.** The relay's `IOTDATA_NODE_LAYER_DUTIES` declaration
   answers `DOWN_VERDICT: HONOURED`, with a comment explaining why a flooding node must. If it
   starts conditionally overriding that for content, **that duty's answer changes and has to be
   restated there** -- which is exactly the mechanism I.10 exists for, and the only place the next
   reader will be standing.
8. **THIS BENCH CANNOT PROVE IT AS WIRED.** The gateway ignores the down verdict by role, so a
   directly-reached sensor never had this problem; the loss path is relay-reached sensors, which is
   the field topology and not ours. Proving the gate wants a sensor that cannot hear the gateway --
   a placement, or a deliberate suppression. Settle that before the work, not after.

**AND ONE CASE THE GATE DOES NOT COVER, which is the argument for keeping the fallback.** If the
gateway hears an ask DIRECTLY while the relay misses it, the answer travels down through a relay
with no gate open, and is deduped as before. `again = tag > 1` -- six bytes on a retry only, with
the discriminator's room taken off the frame before the encode so it cannot fail (I.21's trap) --
covers that case and the gate does not. It is the fallback if the gate's table will not fit the
relay, or if that direct-ask asymmetry turns out to matter; the receiver side is already safe for it
by existing contract (*"NOBODY DECODES IT ... a node's TLV walk recognises the TYPE only so it can
ignore the value without counting it UNKNOWN"*).

**STATUS: the direction is chosen, the design is open, and it belongs to the relay-cache exercise
rather than to this entry.**

**AND IT IS NOT I.59 EITHER, though both end with a requester holding nothing.** The counters tell
them apart and that is the whole of it: here `skipped 0, stale 0, chunks 0` -- not a byte ever
reached the content module. There, `chunks 160` -- every byte reached it, was accepted in order, and
the assembled object was destroyed at commit. Lost-on-the-air and thrown-away-at-the-end are
different faults with different suspects.

**COVERAGE.** node.content_store_inspect now asks again rather than reporting an empty store as the
inspect door's fault, and traces what each attempt moved (friction P.42's rule applied to a file
that had just broken it).


## I.59 A whole object, assembled and checked, destroyed at commit -- and not one of the three classes said a word -- **INSTRUMENT FIXED 2026-12-13; the mechanism is UNREPRODUCED**

**WHAT WAS MEASURED (node.content_transfer_concurrent, run 20261213-051859, the 5 KB rung).** One
sensor, one object, every counter healthy:

```
I (915906) content: 00101e 5120 of 5120 bytes
I (915946) content: transfer of 00101e ended (asked 10, served 26, snarfed 1, chunks 160, skipped 30, stale 0)
I (931896) content: 00101e no such content id
```

160 chunks of 160, the full 5120 bytes acknowledged by the node's own inspect door, and **sixteen
seconds later the same node denies holding it** -- with nothing logged in between. The suite then
failed nine assertions downstream of that one fact, none of which could say what had happened.

**WHERE THE OBJECT WENT.** `_iotdata_node_content_tick_insert` verifies the crc64 at commit; a
mismatch sets `ERR_CHECKSUM`, destroys the scratch id, and returns `EVENT_INSERT_FAILED`. The
staging-under-a-scratch-id design is right and stays (a half-object must never wear the real id, and
a failed assembly must leave the store as it found it). What was wrong is what became of the verdict.

**NOBODY HAD EVER READ THAT RETURN.** A `grep` for `iotdata_node_content_tick` across every
application in the tree: the only event any caller tested for was `REBOOT_REQUIRED`. The sensor
template, the survey app, the relay and the gateway all discarded the rest with `(void)`. So the most
consequential sentence the content module can speak -- *that object you spent eleven minutes
assembling is gone, and here is why* -- was returned to callers that threw it away. An
eleven-minute, 160-frame, two-node transfer could fail at its last step and leave the fleet's logs
reading as though it had never been asked for.

**FIXED, and all three parts are reporting rather than mechanism:**

- `iotdata_node_content_event_name()` in the module, so the three classes say the same five words
  rather than inventing their own.
- **The store keeps the insert's identity past the event.** `why` was already kept for exactly this
  reason; `id`, `offset` and `size` now are too, on both the failure and the success path. `active`
  is still cleared, so the ONE ACTIVE JOB RULE is untouched and the retained fields are read only
  through `insert_progress()`/`insert_why()`, which a caller reaches only after the event. The
  alternative -- every tick site snapshotting the id before the call -- is a snapshot that can be
  forgotten, and the symptom of forgetting is a report that names object `000000`, i.e. a report
  that lies. The same argument `insert_begin` already makes about its own bookkeeping.
- **The relay's existing event line was reporting the wrong thing entirely.** It dispatched to
  `iotdata_node_console_content_event`, which names a *console upload*'s id and line counts, so an
  air-delivered insert failing at commit was announced either to nobody or as upload `000000`.

A sensor is the class where this is the only place it COULD be said: a relay and a gateway have a
console with somebody watching it, a sensor has a log and an air-delivered insert that no caller is
waiting on.

**THE MECHANISM IS STILL NOT FOUND, and this entry does not pretend otherwise.** The same suite,
re-run on the build that speaks (run 20261213-062806), passed whole: both items, both sensors, 5120
bytes each, both copies crc-matched against the holder, snarfing fired on both (2 unasked answers
taken in the first item, 26 in the second), and the deliberate-loss item discarded 10 of 54 answers
and still converged. **No `NOT taken` line anywhere.** So the destruction was intermittent, it is
unexplained, and it can no longer happen quietly: the next occurrence prints

```
content: 00101e NOT taken -- <status>, at <n> of 5120 byte(s), and the scratch is gone
```

which names the status that destroyed it. If that status is `checksum`, the first suspect is the
snarf/sequential-assembly interaction -- the failing transfer carried `snarfed 1, skipped 30`, so
unasked bytes were landing while asked ones were being refused off the high-water mark.

**NOT THE SAME FAULT AS I.58, and the counters are what separate them.** I.58's signature is
`skipped 0, stale 0` -- nothing reached the content module at all. This one's is `chunks 160`
-- everything reached it, was accepted, and was then thrown away at the end. A reader who conflates
them will go looking for lost frames in a transfer that lost none.

**COVERAGE: none yet, and the reason is worth recording.** No suite can provoke a checksum failure
on purpose: `diag drop` discards a whole answer, which the sequential assembler then voids cleanly
and correctly. Corrupting a chunk in flight rather than dropping it would be a new aiming mode on
that instrument (`chunk n --corrupt`), and it is the right next instrument IF this recurs. Until
then the honest state is: the failure is now loud, and nothing asserts the loudness.


## I.60 An insert occupies TWO ids and only one of them was protected: `content-delete 000001` destroys a transfer in progress -- **FOUND and FIXED 2026-12-13**

**WHERE.** `iotdata_node_content_delete`, whose in-flight guard read

```c
if (c->rx.active && c->rx.id == id)
    return IOTDATA_NODE_CONTENT_ERR_STATE;
```

**WHAT IT MISSES.** An insert stages into a probed SCRATCH id (`0x000001..0x000FFF`) and is renamed
to the real id only once the crc64 agrees -- a design that is right and stays, because a half-object
must never wear the id a manifest promised. So from the moment `insert_begin` returns until the
commit, there are two ids in the store and the guard named only one. Delete the other and the bytes
go; the insert finds out at its next `insert_write`, which fails with `ERR_STORE`.

**IT IS REACHABLE FROM EVERY DOOR, AND NEEDS NO PRIVILEGE.** `IOTDATA_NODE_ACTION_CONTENT_DELETE`
parses any u24 and hands it straight down -- it does NOT call `iotdata_node_content_id_is_valid`,
which exists and would have rejected station `0x000` outright. So `content-delete 000001` at a relay
console, or the same action in a CONTROL frame off the air, is one word and one frame. The scratch
space is 4095 ids wide and an insert probes UPWARD from 1, so the id a transfer is using is almost
always `000001`: the cheapest possible guess is also the right one.

**WHY NOTHING CAUGHT IT.** Scratch ids are the module's private business everywhere else, and the
code says so in as many words: the inventory omits them (*"a half-built file is nobody's
business"*), the startup sweep reaps the orphans through the backend rather than through this
function, and §4 reserves station `0x000` so a scratch id can never appear on the wire. The one door
that had not been told the rule is the destructive one. And the failure it produces is I.59's exact
shape from a different cause -- an insert that dies at a step no operator could connect to what they
typed -- which until last night was reported nowhere at all.

**FIXED** by naming both ids in the one guard:

```c
if (c->rx.active && (c->rx.id == id || c->rx.scratch == id))
```

**THE GUARD SAYS *LIVE*, NOT *SCRATCH*, AND THAT IS DELIBERATE.** An orphaned scratch -- what a power
cut or a reset mid-insert leaves -- must stay deletable: `node.content_lab_clear` depends on it, and
so does any operator tidying a store the sweep has not reached. Refusing the whole scratch range
would have traded one hazard for a store nobody can clean.

**COVERED** in `iotdata-platform/tests/unit/test_node_content.c` (`list, delete and describe` ->
*"but not out from under something that is using it"*), with four checks: the live scratch is
refused, the staged bytes survive, the insert can still be written to afterwards, and an ORPHANED
scratch still deletes. **Verified by removing the fix**: exactly the first three fail without it, the
third one proving the insert really did die (`insert_write` stops returning OK once the staging is
gone).

**AND THE OBVIOUS TIDY-UP IS A TRAP -- DECIDED 2026-12-13 (Matt): DO NOT DO IT.** The open question
was whether the doors should refuse a malformed id with `ERR_ID` rather than passing it to the store
to come back `no such content id`, since the manifest path already validates (`manifest.h:1055`,
`:1721`, `:1815`). Looked at properly it collapses twice over:

- **Only three content actions reach the store unvalidated** -- `DELETE`, `INSPECT`, `VALIDATE`.
  `FETCH` already answers `malformed content id` (it goes through `insert_begin`, which validates),
  and `ADVERTISE`, `REVOKE`, `FORGET` and `MANIFEST_SET` all run through manifest paths that do.
- **Two of those three must stay open deliberately.** `INSPECT` prints `, scratch` for a scratch id
  on purpose, and `VALIDATE` on one gives the genuinely useful `INCOMPLETE, so the sum is of a
  fragment`. Both are diagnostics about exactly the ids `id_is_valid` exists to reject.

So the change is only at `DELETE` -- and **`id_is_valid` is the wrong predicate there**, because it
rejects station `0x000`, which is every scratch id, and an ORPHANED scratch must stay deletable:
`node.content_lab_clear` depends on it, and so does anyone tidying a store that a power cut left
half-written. The live one is already refused, above. What `id_is_valid` would newly catch is the
broadcast station `0xFFF` and ids past `u24`, which three bytes cannot express — **one wording case
and no hazard.**

**THIS PARAGRAPH IS THE POINT OF RECORDING THE DECISION.** `id_is_valid` at the delete door is
precisely the tidy-looking one-liner somebody adds later for consistency, and it would silently
break the lab clear's teardown -- a failure that would present as a sensor's store filling up over
days, nowhere near the edit. If a narrower check is ever wanted, it is "the broadcast station is not
an id", not "the id is valid".


## I.61 A transfer's throughput ceiling is a build constant nobody has measured against a node that is awake and asking — **OPEN, raised 2026-12-13**

**WHY NOW.** The 128-byte, 1 KB and 5 KB rungs proved the mechanics. The 100–250 KB rungs are the
first that cannot afford the per-ask cost, and the cost is not loss: it is how little an ask is
allowed to bring back.

**WHAT WAS MEASURED.** `node.content_transfer_concurrent`, run `20261213-062806`, two sensors each
fetching the same 5120-byte object (160 chunks of 32 bytes), from the requesters' own counters:

| requester | asked | served | snarfed | chunks | skipped | stale |
|-----------|-------|--------|---------|--------|---------|-------|
| sensor1 `00101e` | 15 | 25 | 2 | 160 | **95** | 0 |
| sensor2 `00101e` | 16 | 27 | 0 | 160 | 28 | 18 |
| sensor1 `001020` | 11 | 1 | **26** | 160 | 15 | 0 |
| sensor2 `001020` | 11 | 27 | 0 | 160 | 11 | 0 |

**TWO INDEPENDENT FINDINGS FALL OUT OF THAT TABLE.**

**(1) An ask brings back about half of what it is allowed to.** `IAPP_CONTENT_MAXFRAMES` and
`RELAY_CONTENT_MAXFRAMES` are both **4**, and a 240-byte radio frame carries **7** chunks, so an ask
may be answered with 28 chunks (896 bytes). Measured: 160 chunks over 11–16 asks, i.e. **11 to 15
chunks an ask** — two frames where four are permitted. The wire's own ceiling is
`IOTDATA_CONTENT_MAXFRAMES_MAX` = **15** (it is a four-bit field), which would be 105 chunks or 3360
bytes an ask. At the measured rate, 250 KB is ~8000 chunks ≈ **660 asks**; at the wire's ceiling it
is ~76.

**(2) Better than a third of everything received was thrown away.** `skipped` counts chunks that
arrived and landed off the requester's high-water mark, which sequential assembly must discard.
sensor1's first transfer took 160 and discarded **95** — 37% of the 255 it received. The mechanism
is understood (I.51: a snarfed answer was aimed at somebody else's high-water mark, so most of it
cannot land on ours) and it is a good trade at 5 KB, where snarfing fired and the object still
arrived. At 250 KB it is hours of airtime, and nothing currently measures it as a *rate*.

**WHY NOTHING CATCHES IT.** Every suite asserts that the bytes arrive and that the crc agrees, which
they do. Efficiency has no assertion anywhere — `transfer_budget_s` sizes a WAIT, not a cost — so a
transfer that takes four times the airtime it needs passes identically to one that does not.

**AND THE CONSTANT'S OWN REASONING HAS AN INHERITED PREMISE.** Both `MAXFRAMES` comments justify 4
by citing I.30's measurement — *ten frames a minute before a node goes deaf*. That was an
**unsolicited diagnostics dump being pumped at a node**, which is the opposite situation from an
answer the node asked for and is awake holding a window open for. The number may still be right; it
has not been measured in the case it is now governing.

**THE CANDIDATES FOR (1), and the one line that tells them apart.** Three things can stop the
holder's loop before `maxframes`: the requester's RANGES asked for less than four frames hold, the
store ran out (not possible mid-object), or `node_send_down` refused — and the third is the
suspicious one, because I.30's fix set the down-queue depth to **3** and ~2 frames an ask against a
queue of 3 is not a coincidence one should assume away. **The gateway already prints the
discriminator**: `-- STOPPED, the radio would take no more` is logged exactly when the queue or the
radio refused. One journal capture alongside a transfer settles it, and that measurement should come
before any change to the constant.

**THE OPTIONS, none taken.**

1. **Raise the constant.** Cheapest, and wrong on its own if the queue is what is binding — it would
   change nothing and look like it had been tried.
2. **Make `maxframes` the transfer policy's fourth figure.** Rows 0x071–0x073 already carry the
   three timings with a floor derived from the node's receive window (I.45); a fourth row plus a
   window-derived default is the same shape, which is an argument for it beyond the feature: the
   derivation site already knows the cycle length and the radio's room.
3. **Leave it and fix the discard rate instead** — have a snarfing requester ask for what it is
   missing *from where the other requester's answers are landing*, so an overheard answer is more
   often useful. This is the one that needs real thought: it couples two requesters' ask schedules,
   which is the opposite of what makes snarfing cheap today (nobody coordinates).
4. **Nothing, and size the rung for it.** 250 KB at 660 asks is a soak test run deliberately and
   infrequently, which is what Matt has said it should be. Then the entry's value is the number
   itself: it says what the rung will cost before anybody waits for it.

**NOT A DECISION FOR TODAY**, by Matt's own sequencing (2026-12-13: *"we'll do a focused exercise on
that when we get up to it"*). What this entry is for is that the measurements above were taken while
the bench was warm and would otherwise have to be taken again.

## I.63 A SENSOR has no door for its own diagnostics, and a build-time knob is standing in

**OPEN -- needs a decision on two wire codes. 2026-12-13.**

`diag offline` and `diag trace` (iotdata_node_offline.h, iotdata_node_trace.h) were built today for
the transfer hunt. A relay takes them at its console; a gateway takes them on its ctrl channel as
`diag-drop` does. **A SENSOR HAS NEITHER**, and a sensor is the class the hunt is about.

**WHAT IS STANDING IN:** `TRACE_FROM_BOOT=1`, a build-time knob set in the gitignored
`Makefile.<host>.defs` beside `NO_SLEEP_DEEP`. It works, and it is the wrong shape for anything but
a bench: tracing starts at boot and cannot be stopped, so the only way to answer "trace this sensor
for the next five minutes" is a reflash. There is no remote door at all for `offline`.

**BOTH PASS THIS PROTOCOL'S OWN TEST FOR A REAL VERB** -- the one written at the retired cart window
(I.18/I.6): *a verb no second implementation could be expected to have is not a protocol verb*.
Every class transmits, so every class can be told to stop; every class has the frame hooks, so every
class can trace. Both are already implemented on more than one class today.

**THE CONCRETE PROPOSAL:** two NODE actions, which is the subject whose verbs are about the node's
own participation rather than a subsystem's (REBOOT/RESET/ROLLBACK, and the tables numbered on from
them). NODE actions run 0x00-0x06 with no gaps, so:
- `IOTDATA_NODE_ACTION_NODE_OFFLINE 0x07` -- args: u16 seconds. **Zero means online.** No
  indefinite form over the air, for the reason already built into the module: a silenced sensor
  stops advertising its receive window, a gateway holds down frames until it hears one advertised,
  so nothing could ever deliver the command that undid it. The timer is the only way back.
- `IOTDATA_NODE_ACTION_NODE_TRACE 0x08` -- args: u8 0=off 1=on, following
  `DIAG_BBOX_ENABLE`'s shape (one code, the value is the word) rather than spending two.

**WHY IT IS NOT ALREADY DONE:** a new action code is permanent and wire-visible, and the one-way
door above is a safety property rather than a convenience, so it wants Matt's eye before it ships
rather than after. The build-time knob covers the bench until then. **Remove `TRACE_FROM_BOOT` from
`Makefile.iotdata-master.defs` when this lands** -- a field node must never trace from boot.

**FOUND ALONGSIDE:** the RECORDER block's note read *"0x03 IS FREE"* while `DIAG_INJECT` occupied
0x03 -- a wire-visible header claiming a live code was unused, which is how two verbs come to share
a number. Corrected the same day; the next free recorder code is 0x04.

## I.64

**TWO FRAMES CAN ARRIVE AS ONE READ, AND THE SECOND ONE SILENTLY DISAPPEARS.**

**MEASURED 2026-12-14**, on the first size sweep the new radio-layer instrument ever ran -- before
the suite that was meant to look for this had been written. The relay sent three 240-byte probe
frames at the gateway, 400ms apart. Twenty-one of twenty-one probes arrived. But one of them arrived
as **252 bytes**:

    D device-e22900t22: read: 252 bytes, rssi=-29 dBm
    D 0000: 00 01 FF FF 40 10 E9 0F 1B 00 02 27 2E 35 3C 43   <- station 001, sequence FFFF (DOWN)
      ...                                                        probe header F1B/#2, fill i*7+11
    D 00F0: E4 FF 1B 37 47 00 01 01 10 01 00 96                <- 12 bytes, pattern BROKEN
    I trace: RX for 001 252b -29dBm discriminator(233)
    I exec: ECHO to=001 var=0 len=252

The probe is 240 bytes (233-byte value + 7 bytes of header and TLV, which every other size in the
sweep confirms). The trailing twelve bytes are a **second frame**, appended to the first by the
read, and the fill pattern stops exactly at offset 0xF0 which is where the probe ends.

**THE PROTOCOL ACCEPTED IT WITHOUT A MURMUR.** `iotdata_decode` bounds its walk by the TLV's own
length, so the trailing bytes are simply not looked at: the frame decoded correctly, the trace
printed a normal line, and the node acted on the first frame exactly as it should. **The second
frame was lost -- never decoded, never counted, and nothing anywhere recorded that bytes had been
discarded.** If it was a mesh ACK, a delivery went unacknowledged; if it was a command, it was never
received; and in both cases the sender's own counters say it was transmitted successfully.

**THIS IS THE MIRROR OF THE 119-BYTE TEAR** (solved 2026-12-10). That was ONE frame split across TWO
reads; this is TWO frames merged into ONE. Both come from the same place: `lora_read()` ends a read
when `_LORA_RX_GAP_MS` elapses between bytes, so a frame that starts inside that gap is appended to
its predecessor. The tear was found because it broke a transfer. **A merge breaks nothing visibly**
-- which is why it has probably been happening all along.

**THE DETECTION IS CHEAP AND BELONGS AT THE NODE, NOT THE DRIVER.** The driver is transport-level and
must not parse iotdata. But a decoder already knows the frame's true length, so a read whose length
exceeds the frame it contains has trailing bytes by definition. That is a counter -- call it a
MERGED read -- and it is the only way this fault is ever visible. Without it, the sweep that found
this would have reported `21 of 21` and been right.

**OPEN -- the shape of the fix is a decision:**
1. **Count it** (certain, cheap): a node that decodes a frame shorter than its read increments a
   counter and says how many bytes were dropped. Makes the fault VISIBLE; fixes nothing.
2. **Recover it** (correct, harder): hand the trailing bytes back through the decoder as a second
   frame. A merged pair is two valid frames; nothing is corrupt, only concatenated. This is the
   right answer if merges are common.
3. **Prevent it** (driver-level): shrink `_LORA_RX_GAP_MS` so a following frame cannot land inside
   the gap. The 119-byte tear was the cost of this gap being too SHORT relative to the module's
   pacing, so this trades one fault for the other and needs the pacing sweep (tier 2) first.

**DO NOT PICK ONE WITHOUT MEASURING THE RATE.** One merge in twenty-one frames at 400ms spacing is
either a serious finding or a bench artefact of two nodes sitting 20cm apart, and the two call for
different answers. The rate at realistic spacing is tier 2's job, and this issue is the reason that
tier now has a specific question to answer rather than a general one.

**Evidence:** `/opt/iotdata/src` tree 202612140820, gateway journal 2026-12-14 08:28:52, sweep log in
the session scratchpad. Relay TX side was not traced for this frame -- the relay's driver refuses any
write over `LORA_PACKET_SIZE_MAX` (240), and the burst's own unit test pins a 240-byte ask to a
240-byte frame, so the extra bytes were added at or after transmission rather than by the sender.

### REPRODUCED BY test_01, AND THE RATE IS NOT NEGLIGIBLE (2026-12-14 09:53)

The radio-layer suite's first real run failed on exactly this, twice in one pass:

    FAIL  and the gateway decoded every one of them    expected '21', got '19'
    FAIL  the gateway, which never sleeps, heard every one    expected '20', got '18'

and the gateway's own size histogram for the sweep names the cause without ambiguity:

    3 15b   3 32b   3 64b   3 119b   3 120b   3 206b   2 240b   1 256b

**256 BYTES IS NOT A SIZE ANYONE CAN SEND** -- the driver refuses a write over 240 -- and `240b`
shows two where three went out. 240 + 16 = 256. The dump confirms it:

    read: 256 bytes, rssi=-136 dBm
    0000: 00 01 FF FF 40 10 E9 0F 1B 00 02 27 2E 35 3C 43   <- the 240b probe, F1B index 2
    [00F0] E6 01 53 C0 F6 49 70 D5 B4 00 00 00 20 00 08 00  <- 16 foreign bytes, pattern broken

**SO THE TEST IS CORRECTLY RED AND THE DEFECT IS REAL.** Two frames entered the receiver and one
came out. This is not a counting artefact: the second frame is never decoded, never counted, and
nothing records that it existed.

**THE MERGES CLUSTER ON THE LARGEST FRAMES.** Three occurrences now -- 252b (240+12) on 2026-12-14
08:28, 256b (240+16) at 09:53, and the 240b slot short by one in both. That is physically what one
would expect: a 240-byte frame occupies the most air time, so the chance that the next frame begins
inside the inter-byte gap that ends the read is highest there. **It also means every measurement this
tree makes with maximum-size frames is affected**, which includes content transfer.

**AND A MERGED READ CARRIES A NONSENSE RSSI** -- `-136 dBm`, far below any real sensitivity floor.
That is a NEW and separable observation with a consequence: `_lora_rx_rssi_floor` counts exactly this
condition, so **some of what has been read as "weak signal" may be merges**. The 2026-12-14 pre-move
baseline attributed sensor2's 31-in-182 floor rate to cross-polarisation; if merges also floor the
RSSI byte, that attribution is partly wrong. **NOT ESTABLISHED** -- it needs the floor events and the
oversize reads counted together over one window, which is a cheap measurement nobody has made.

### AND IT DID NOT REPRODUCE IN test_02, WHICH NARROWS IT USEFULLY (2026-12-14 10:04)

The stress suite sent **ten 240-byte frames at 400ms** -- the same size and pacing as the leg of
test_01 that merged -- and all ten decoded with their full `discriminator(233)`. The overload item
sent thirty more at an impossible rate: 27 transmitted, 3 refused, and the gateway decoded exactly
27. **No merge in either.**

So the merge is PROBABILISTIC AND NEEDS A SECOND TRANSMITTER. A relay cannot merge its own frames
with each other -- it is not transmitting while it transmits -- so the trailing bytes always come
from somebody else. The 16 bytes in the 256b read are another node's frame, and the likely candidate
on this bench is a mesh ACK. That gives a sharper rule than "it happens on big frames":

**merge probability rises with (background traffic density) x (frame air time)**

which is why test_01 -- a size sweep running while two sensors report and the mesh beacons -- finds
it, and test_02's tight burst of one node's own frames does not. **It also predicts that the soak,
which puts two transmitters on the air deliberately, should find it most often of the three.**

**AND IT MEANS A QUIET BENCH CANNOT CLEAR THIS.** A test that passes while nothing else is talking
says nothing about a field node sharing a channel, which is the condition the fleet actually runs in.

### FIXED 2026-12-14 BY CAPPING THE READ, AND NOT BY ANY OF THE THREE OPTIONS BELOW

**Matt's objection killed option 2 as written**, and it is the objection that matters: *"I am not
sure it works on nodes where the variant map is not known: it has no idea what the variant map means
for the actual data inside the frame. even sensors can't do it properly if they are snarfing other
sensor frames with unknown variants to try and cherry pick content TLV."*

He is right. The decode-based split needs to know where frame one ENDS, and the fields precede the
TLVs: you cannot skip them without the variant's layout. The host test that "proved" option 2
feasible used a frame whose variant the decoder already knew -- so it proved the easy half and said
nothing about the case that matters. A node handed an unfamiliar variant cannot compute the boundary
at all.

**THE FIX IS THE ONE PIECE OF KNOWLEDGE EVERY NODE HAS WITHOUT PARSING ANYTHING: the protocol
maximum.** 240 bytes is what a frame can be, for every variant that exists or ever will. So
`lora_read` now stops there instead of at the caller's buffer size:

    size_t cap = (size_t)_LORA_CONFIG(packet_size) + 1u;   /* +1: the module's appended RSSI byte */
    if (cap > max) cap = max;
    while (total < cap && hw_uart_read(...) > 0) total++;

`hw_uart_read` takes one byte at a time from the UART's own buffer, so stopping early leaves the
remainder queued and the NEXT read collects it as the separate frame it always was. No decode, no
variant knowledge, three lines.

**+1 FOR THE RSSI BYTE, and getting that wrong would have been a new bug for an old one.** The module
appends an RSSI byte which `total -= 1` strips, so the RAW read is frame + rssi. A cap of 240 would
have taken a maximum-size frame's last byte for its RSSI and handed up 239. This also corrects the
arithmetic in the entries above: the 256-byte figure is the frame length AFTER the strip, so the raw
read was 257 = 240 + rssi + 15 + rssi.

**A COUNTER CAME WITH IT**, `capped`, reported by `diag radio` beside `fragments` and `tails`. It
counts exactly the condition that used to be a silent merge, which makes the rate measurable for the
first time -- and that was option 1's entire value, obtained for three more lines.

**WHAT IS STILL BROKEN, AND IT IS NOT SMALL: two SMALL frames still merge.** The cap only separates
frames when the first one reaches the maximum. A 64-byte frame followed inside the gap by another
64-byte frame is 130 raw bytes, under the cap, delivered as one -- and the second is lost exactly as
before. Nothing in the length distinguishes that from a legitimate 129-byte frame.

**WHICH IS THE HONEST ARGUMENT FOR A LENGTH BYTE**, and Matt named it himself: *"it's not an
unreasonable argument for the protocol having a length byte. I really resisted that, but I can see
some reason for it in cases where it's not easy to detect a frame boundary."* **NOT DECIDED HERE.** A
length byte costs one byte on every frame forever and is the kind of change this protocol should make
once, deliberately, with the alternatives written down -- not as a bug fix.

**AND THE "IT ONLY HAPPENS ON BIG FRAMES" CLAIM NEEDS A CAVEAT I DID NOT GIVE IT.** All three
observed merges involved a 240-byte frame, and I presented that as a property of merges. The merge
condition is "another frame begins within `_LORA_RX_GAP_MS` of this one ending", which has nothing to
do with the first frame's size. In a sweep of KNOWN sizes a small merge would show up as an
unexpected length and would have been caught -- so the observation is real for those runs -- but
three samples is three samples, and the cap's new `capped` counter is the instrument that can
actually settle it.

### THE SPLIT-BY-DECODE ATTEMPT WAS BACKED OUT (2026-12-14), AND WHY

A consumer-side `iotdata_node_frame_extent()` -- decode the buffer, read `packed_bytes`, keep the
tail -- was built, unit-tested, wired into the gateway and the sensor template, gated green, and then
**removed in full at Matt's direction**. The objection is correct and is not about style:

> *"the node_frame_extent decodes the frame, and then we decode it again later. it's double decoding.
> that's all the wrong approach. it's inefficient for an embedded system which needs to be smarter:
> it needs to process the frame AS it needs to process it for whatever purpose, and in that, it
> effectively needs to send back the bytes that were determined to be extra."*

Measuring and then decoding walks the same bits twice, and on a part where `iotdata_decoder_t` is
2576 bytes against a 1024-byte stack budget, the measurement also had to keep a static decoder whose
only consumed output was one `size_t`. The work is already being done by the consumer; the leftover
should fall out of the pass that was happening anyway.

**THE DIRECTION INSTEAD (Matt's, 2026-12-14, unbuilt).** The final consumers -- `node_on_packet` and
`process_mesh_packet` -- return how much they consumed; the reading layer moves the leftover to the
front of the buffer and the next read fills in behind it. One walk, and the knowledge of where the
frame ended stays with the code that had to find out anyway.

### WHAT THE DESIGN HAS TO CONTEND WITH, ESTABLISHED WHILE BACKING THE CHANGE OUT

**(a) A VARIANT-BLIND CONSUMER CANNOT ALWAYS FIND THE SEAM, AND THE GATEWAY IS HEADING FOR BLIND.**
The gateway has variant maps compiled today, but *"it shouldn't and it ultimately wont"* -- so the
design cannot assume them. A frame forwarded to MQTT, or relayed as mesh, is not decodable by a node
that does not carry its variant: the data fields precede the TLVs and their widths come from the map.
The relay is in the same position. A sensor can decode what is addressed to it and not much else.

**(b) BUT A TLV-ONLY FRAME IS WALKABLE BY ANYBODY, AND THAT IS THE USEFUL CASE.** Matt's point:
*"if the presence map only indicates TLVs, anywhere, then yes it's fully decodable globally. but if
it indicates a variant field is present, it can't"* -- and *"most opportunistically snarfed content
chunks will be decodable because they are in a frame with no variant field present"*. Confirmed
against the header: `IOTDATA_PRES_TLV` is bit 6, `IOTDATA_PRES_EXT` bit 7, so the data-field bits are
the low 6 of pres0 and the low 7 of each of up to `IOTDATA_PRES_MAXIMUM` = 4 extension bytes. The
test is `(pres[0] & 0x3F) == 0` and `(pres[n] & 0x7F) == 0` -- at most four bytes read straight after
the header, no map, no field widths, no decode. That is the "may I find the seam?" question, and a
blind gateway can answer it.

**(c) THE LIBRARY ALREADY DOES THIS -- IN THE BRANCH NOTHING COMPILES.** `iotdata.c:1009-1018`, under
`IOTDATA_VARIANT_MAPS_NOT_INSTALLED`, applies exactly that test: refuse a frame carrying data fields,
otherwise walk the TLVs. The branch every app compiles (`iotdata.c:1020-1021`) is **stricter**:
`if (!vdef) return IOTDATA_ERR_HDR_VARIANT_UNKNOWN;` -- it refuses an unknown variant *before* asking
whether the frame carries any data fields at all. So today a content chunk from an unfamiliar variant
is **refused by a node with maps and accepted by a node without them**, which is backwards for where
the gateway is going. The code below already tolerates it: line 1023 is
`const int slot_count = !vdef ? 0 : (...)`, so the field loop is skipped for a NULL vdef and the TLV
walk proceeds. The early return is the only thing in the way.

**(d) THERE ARE FIVE CALL SITES, NOT TWO, AND TWO OF THEM ARE INNER FRAMES.** In the gateway,
`process_packet` reaches the consumers from three mutually exclusive outer branches (exec.h lines
438, 476, 506) -- so an unconsumed count has to agree across all three -- and `process_mesh_forward`
calls both consumers again on `fw.inner_packet` (lines 205, 212), a frame extracted from inside a
mesh envelope. Leftover there means leftover *within the envelope*, not in the radio read, and must
not be pushed back to the reading layer.

**(e) THE RSSI IS MISATTRIBUTED TODAY AND ANY FIX INHERITS THIS.** A merged read is
`[f1][rssi1][f2][rssi2]` and the driver strips only the last byte -- so whatever consumes the first
frame is handed the **second** frame's signal strength, and the byte at the seam, which is the first
frame's own, sits inside what the consumer thinks is payload. Worth folding into the design rather
than discovering later.

### THE SUB-CAP CASE CANNOT BE FORCED FROM ONE SENDER, AND THE ARITHMETIC SAYS WHY (2026-12-14)

The plan for a system test was to send two small frames back to back and watch them merge. It does
not work, and the reason is structural rather than a matter of trying harder.

**MEASURED TWICE.** `diag send frame 001 15 2 0` -- two 15-byte frames, no spacing -- arrived at the
gateway as **two separate 15-byte reads**, both before and after the burst was changed to hand both
frames to the radio in a single pass without returning to the application loop. The timestamps say
it plainly: `12:36:59.377` and `12:36:59.675`, **298ms apart**.

**THE TRANSMIT GUARD IS EIGHT TIMES THE RECEIVE GAP.** `_LORA_TX_GUARD_USB_MS` is 400ms and
`_LORA_RX_GAP_MS` is 50ms. A sender physically cannot place its own frames close enough together to
be merged at the far end, whatever the software asks for -- the guard that stops a module being
handed a frame while it is still radiating the last one also guarantees its frames arrive apart.

**SO A MERGE NEEDS TWO SENDERS, which is exactly what the evidence always said** and what I failed to
read: all three observed merges happened while other nodes were talking, and test_02 -- one sender,
quiet channel, ten maximum-size frames back to back -- has never produced one. Two independent
senders cannot be timed to tens of milliseconds from a test host over ssh and MQTT.

**THEREFORE THE SYSTEM HALF MUST BE OPPORTUNISTIC, NOT PROVOCATIVE.** It cannot assert that a merge
occurs; it can assert that **when one occurs, it is counted and nothing is lost** -- which needs the
consumer-side split to count what it recovers. The soak is where that assertion belongs, because two
deliberate transmitters is the only configuration in the tree that reproduces the condition at all,
and even there only by luck.

**AND THIS IS WHY THE UNIT SUITE IS THE PRIMARY ONE HERE** (test_node_frames.c). A condition that
cannot be provoked cannot be covered by a hardware test, and enumerating the cases -- a pair, a
triple, junk, an extent past its buffer, a zero extent that would spin a receive loop for ever -- is
something only the host can do. The system half proves the recovery is wired up; the unit half proves
it is right.

### THE THREE OPTIONS AS THEY STOOD (kept: the reasoning is why the cap won)

**THIS STRENGTHENS OPTION 2 (recover the trailing bytes).** Option 1 (count it) would turn the two
failures above into a reported number and still lose the frames. Option 3 (shrink the gap) trades
this against the 119-byte tear. Option 2 is the only one that stops losing data, and the dumps show
why it is tractable: the trailing bytes are a WHOLE frame at a known offset, not corruption -- the
first frame's own length says exactly where the second begins.
