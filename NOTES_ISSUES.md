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
> **AGREED ORDER (2026-12-07):** I.26's STATUS field together with I.28's counter reader, then
> **I.16**, then **I.12**. I.29 and I.18 are each a one-line fix behind a decision Matt has not
> made yet, so they are available whenever that decision is; I.30 is a day old and changes the
> pacing path.

---

## Index

| | | |
|---|---|---|
| I.1 | mesh beacon interval is a fleet-wide constant | **resolved** 2026-09-28 |
| I.2 | DIAG is cargo inside FORWARD | open |
| I.3 | a command over the air is never acknowledged | **DECIDED 2026-12-08: the STATUS counter triple (already built) is the answer for now.** The ACK TLV is deliberately not opened before deployment: a new reply direction needs a loss story, and an identical retry is a DUP for a day (I.8) |
| I.4 | a node disowns its own broadcast, a relay hands it back | parked |
| I.5 | a TLV's admissible length vs what a packet can carry | answered; **the error WORDING is fixed too, 2026-12-08** -- one code, two shortfalls, now worded for both |
| I.6 | the protocol/application line in CONTROL's number space | open -- but its **one instance is gone** 2026-12-08 (I.18: the cart is an `_APP` key, so the sub-question dissolved at its premise). What is unbuilt is a CHECK that refuses a system number to an application |
| I.7 | a node states a receive window it does not keep | open |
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
| I.25 | the CONFIG `written` scope | **DECIDED 2026-12-08**: documented as the last write's echo (internal to the write path); chosen-flag sequenced with the SETTINGS lift; differs-from-default ruled OUT because the store is dense. Patch half was done 2026-12-07. Removing the scope WORD is left open |
| I.26 | a CONTROL command carries no reply, so REFUSED is unobservable | **CLOSED 2026-12-08**: both cheap halves built and the STATUS field proved to MOVE on silicon; the remaining reply half IS I.3's question, decided there. One question, one number |
| I.27 | the cart's CONFIG block reaches nothing | **CLOSED 2026-12-08.** Matt chose per-row notify -- and the mechanism was already complete: the table names a notify per row and `config_apply()` calls it for every row NAMED AND MOVED. The relay already overrode mesh's and content's; the cart's was a third instance of that pattern, plus `cart_reconfigure()` and ONE builder shared by init and notify. ddup's four rows want the same two lines |
| I.28 | the platform node layer's counters have no reader | **resolved** 2026-12-07 -- an accessor + a `node stat`; EIGHT counters, not the seven this entry listed. Its title and its "same spelling as the relay" claim are both WRONG, corrected in place 2026-12-08: see I.31 |
| I.29 | an absent numeric column reaches a JSON reader as `0` | **resolved** 2026-12-08 -- `null`, Matt's call; one line in csv2json.js, 6 assertions, mutation-verified both ways (absence is null AND a real zero stays 0) |
| I.30 | a node mid-dump is deaf, and the clear that would end the backlog cannot reach it | **FIXED AND PROVEN 2026-12-08**: three conservative knobs (queue depth 3, fill 75%, 10 frames/60s). Measured 0 of 15 replies before -> 11 of 11 frames received and 9 of 10 replies after, dump 23.4 -> 9/min. Mutation-proved, relay suite 853 |
| I.32 | "a diagnostics dump starves the GATEWAY's control plane" -- **PREMISE WITHDRAWN**: `ctrl=0` was the wrong counter (mesh frames on the air, not MQTT arrivals); requests do arrive, parse, stage and air during a dump | withdrawn 2026-12-08, same day it was filed. The real counter `ctrl{req=}` now exists. Open remnant: reachability under a SATURATED dump (23/min) is unmeasured | **MEASURED 2026-12-08 (evening): under SATURATION (23.4/min) a node is DEAF -- 15 discriminated asks, all 15 staged AND aired by the gateway, 0 answered, `rx` unmoved on a validated counter. Not servicing order: they never arrive. I.30's title is confirmed, not withdrawn. Plus: the dump self-feeds ~6 records/frame with filter=off** |
| I.33 | the first full 103-item run: 4 failures, 0 of them firmware | **ALL SIX FIXED AND VERIFIED 2026-12-09**. Every failure was a test asserting what the system never promised (incl. one demanding a SENDER a down frame deliberately does not carry, and one where setup chose a sensor by reading it then the next item re-asked and called it dead). One red suite was my own guard sweep's. Discriminator-by-default still OPEN for Matt |
| I.34 | a content advertisement the radio REFUSED is counted as an origination: the commit (generation, `told`, `advertised_ms`, sidecar) happens when the frame is BUILT, before `originate()` is even called | **FIXED 2026-12-10.** `READVERTISE_MAX` is 8, so eight refusals silenced an offer permanently, 12h apart, having aired nothing -- and a buffer-starved relay mid-dump (I.30's pool) is the ordinary way to refuse. Found by the first unit test `readvertise()` ever had (friction P.20). Fixed by neither candidate: the commit at build time is RIGHT, so `manifest_untell()` takes back the two fields that claim an audience heard something (`told`, `stat_advertised`) and leaves the generation spent. Both call sites untell; mutation-proved both ways |
| I.35 | the GATEWAY's content store reads STALE bytes after a file is replaced behind its back: `read()` keeps one `FILE*` open per id, and stdio served a small file wholly from its own buffer | **FIXED 2026-12-10, found on the bench.** `content-validate` recomputed the OLD crc64 from a file whose md5 had demonstrably changed, and the node then advertised that description. Only this backend, and only a write the module did not make -- every path it owns calls `_release()` first. The gateway's store is a plain DIRECTORY, so an operator's `scp` is the ordinary way in. Fixed with an unbuffered stream (in-place rewrite) plus a dev/ino comparison (replace-by-rename); both halves mutation-proved. **It is the read path TRANSFER will serve ranges through** |
| I.31 | the relay reimplements the node layer, so the PLATFORM's counter set is structurally ZERO there -- and I.28 pointed the relay's STATUS `refused` at it, publishing 0 for every refusal | **defect fixed** 2026-12-08 (STATUS reads the relay's own counter; `node stat` field order aligned). **The missing test now EXISTS and bites**: `node.status/the_refusal_count_moves` proved refused 1->2 then 2->3 on the relay. It needed a DISCRIMINATOR to do so -- sent as a bare `_control` it passed once a day and then failed accusing this entry of being unfixed (friction P.15) |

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

## I.3 A command sent over the air is never acknowledged, so the manager cannot tell refused from unknown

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

## I.6 The protocol/application line is drawn in CONTROL's number space, and nothing holds it

> **PART RESOLVED 2026-11-27: option 3 was taken.** REQUEST is its own TLV (0x0A), so the line is
> drawn at the TYPE level after all -- REQUEST + SETTINGS are the platform's fixed pair and
> CONTROL + CONFIG the application's. See [NOTES_NODE](NOTES_NODE.md) §2b1. The cost was the wire
> change through every repo that option 3 predicted, and it came in smaller than expected because
> the values did not move: a REQUEST entry's bytes and key number are what they were, and only the
> type around them changed.
>
> **AND THEN THE KEYS WENT, the same day.** Once REQUEST was its own type its fixed key was a
> constant -- it said nothing the TLV type had not already said -- so the SUBJECT became the kvr key
> and neither type defines keys of its own. That *did* move the values (each is a byte shorter), and
> it is what makes an inventory narrowable per subject: `ctrl mesh`, `requ version status`. The
> relevance here is that the line this issue is about is now drawn in TWO places that cannot
> disagree -- the TLV type for the axis, and the key's own 0x80 split for the ownership of a subject
> -- where before it was drawn in one number space that had to carry both.
>
> **WHAT IT DID NOT RESOLVE is the part option 3 warned about**: "still needs a rule about which
> band an action sits in". `ACTION_DIAG_CART_ENABLE` is still `DIAGNOSTICS/0x03`, a system action
> number declared in the protocol header for a feature one application has, and nothing still
> refuses a system action number to an application. So the split settled WHERE THE AXES ARE and
> left the numbering question below it open -- which is option 1 or 2 on its own merits, and the
> "What is still open" note at the end of this entry stands unchanged.

> **AND THE ONE INSTANCE IS GONE, 2026-12-08 (with I.18).** The last system action number declared
> for a feature one application has -- `ACTION_DIAG_CART_ENABLE` -- is deleted, and the answer was
> not a proprietary subject or a proprietary action. **It is `_APP`: the CONTROL TLV with a key the
> application owns**, which this header had already specified as the home for an application verb
> and which nobody had used for a second key. The sub-question "proprietary SUBJECT or proprietary
> ACTION for an application verb about a system subject" dissolves at its premise: the verb was
> never about a system subject. Opening the 5V rail to a side Pi is not a fact about the recorder,
> the node, or anything this protocol defines.
>
> **BUILT 2026-12-08, AND THE RULE CAME OUT DIFFERENT FROM EVERY OPTION ABOVE.** Matt's line:
> *the platform may go on adding arbitrary OPTIONAL features, as long as it keeps their keys below
> 0x80 and non-clashing; the app just includes them, for its config and control, and does as it
> pleases with 0x80 and up.* That is neither option 1 (renumber everything the app registers) nor
> option 2 (declare the range decorative): it says CONTROL's key space has **two owners**, and the
> question for any given verb is WHOSE FEATURE IT IS, not who happens to register it.
>
> **BY THAT TEST BOTH EXISTING KEYS ARE THE PLATFORM'S**, which is the opposite of what I.18
> concluded this morning. "Not the protocol's" does not make a thing "this application's": cart's
> driver and its ELEVEN named CONFIG rows live in iotdata-platform, and measure's argument is an
> `IOTDATA_NODE_SENSOR_MASK_*` -- also the platform's. An application that includes the cart should
> send the same byte as every other, or `ctrl-send 0x01=01` means something different per node.
> So they are allocated in `iotdata_node_control.h`'s registry **at the values they already had**:
> a declaration move with NO WIRE CHANGE, nothing reflashed to keep talking.
>
> **WHAT HOLDS THE LINE** is `iotdata_node_control_init()`, the one seam every application's table
> passes through, plus static asserts generated from the registry table:
>
>   - a CONTROL key must be one the platform allocated, or 0x80 and up (the app's own)
>   - a SUBSYSTEM action (0x40..0x7F) registered by an application must be 0x80 and up
>
> The second is the shape the cart had until this morning -- `RECORDER/0x03`, beside the blackbox's
> own three -- and the giveaway was always that the gateway, which has no cart, carried a wire
> encoding for it. **Both asserts mutation-proved** (replace either with `(void)0` and
> `test_node_control`'s new `test_key_ownership` fails), and the guard is covered permanently by
> four cases including two fork death-tests, because a guard nobody tests is what I.10 is about.
>
> **STILL NOT GUARDED, deliberately:** nothing stops the LIBRARY allocating an action >= 0x80. It
> is true today and the registry's own band asserts keep the platform half honest; the library's
> actions are per-subsystem and a sweep there would be a lint, not a seam. Cheap if it ever matters.

Raised 2026-11-25, from the audit finding S2 in `iotdata-testing/doc/node-tlvs.md`. S2 itself --
"a request is modelled as a command" -- is closed as INTENDED: one verb rather than two is the
design. What it was hiding is this, which is a decision rather than a repair.

### What

`SETTINGS` is entirely the protocol's values and `CONFIG` is entirely the device's; the two are
separate TLV types and nothing has to be told which is which. The CONTROL channel has no such
split at the type level -- one TLV carries the protocol's verbs and the application's -- and it does
not need one, because the line is already drawn in the NUMBER SPACE:

    subjects   0x00..0x3F  the TLV types     0x40..0x7F  system, not types     0x80..0xFF  the app's
    actions    0x00..0x7F  the subject's own                                   0x80..0xFF  the app's

So "the protocol's verb" and "the application's verb" are distinguishable without a second type:
a system subject or action is the former, a proprietary one the latter. The mechanism is there and
has been since the subjects were widened past the TLV types.

**What is not there is anything that HOLDS the line.** `IOTDATA_NODE_ACTION_DIAG_CART_ENABLE` is
`DIAGNOSTICS/0x03` -- a system action number, declared in the protocol header, for a feature one
application has: a relay switching power to a side Pi for an availability window. The protocol
knows about a cart. By its own rule that verb belongs at 0x80 and up, declared by the application
that has it.

### The evidence

- `iotdata_node.h` declares `ACTION_DIAG_CART_ENABLE` beside `BBOX_ENABLE`, `BBOX_CLEAR` and
  `BBOX_DUMP`, which are the recorder's and genuinely protocol-level.
- The relay's `app_control.h` handles it under `case IOTDATA_NODE_TLV_DIAGNOSTICS`, and the
  gateway does not implement it at all -- which is the test: a verb no second implementation could
  be expected to have is not a protocol verb.
- Nothing refuses a system action number to an application. The app control seam takes
  `(subject, action)` and asks the handler; a handler answering a system action it invented gets
  the same "serviced" as one answering a real one.

### Why nothing catches it

The proprietary ranges are documented and unenforced, which is correct for the wire -- a node
cannot know what another implementer's 0x80 means and must not reject it -- but it also means
nothing anywhere notices an application verb sitting at 0x03. The control tool's `make check`
compares VERB NAMES between its table and the node's; it says nothing about numbering, and could
not, since both sides read the same header.

### The options

1. **Renumber: the application's verbs move to 0x80 and up.** No wire mechanism, no new type. The
   protocol header stops declaring cart; the relay's own header declares `0x80` under DIAGNOSTICS,
   or takes a proprietary SUBJECT of its own if the verb is not really about diagnostics. Costs a
   firmware/tool flag day for one command that only the bench uses.
2. **Keep it and say so**, treating the few application verbs the system ships with as part of the
   protocol's own set because this implementation is the reference one. Honest, and it makes the
   proprietary range decorative.
3. **Split the channel by type** -- REQUEST for the protocol, CONTROL for the application -- which
   is the move S2 considered and set aside: it changes the type rather than the numbering, costs a
   wire change through every repo, and still needs a rule about which band an action sits in.

The argument grammar and the ownership rule are written down in
[NOTES_CONTROL](NOTES_CONTROL.md) §2 and §7; this is the decision that file defers.

### What is still open

Whether a proprietary SUBJECT or a proprietary ACTION is the right home for an application verb
that is about a system subject. A cart window is arguably diagnostics; a cart is not. The two
spellings differ in what a manager sees: a proprietary action under DIAGNOSTICS appears in that
subject's inventory, where a proprietary subject appears as a subject the manager has never heard
of, which is more honest and less discoverable.

## I.7 A node states a receive window it does not keep, and a holder spends that promise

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

**(d) AND AN ALWAYS-ON LAYER REPORTS A DUTY-CYCLE WINDOW IT NEVER KEEPS.** The platform's rule is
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

## I.25 -- the CONFIG `written` scope answers a question nobody asked, and records rows a refused write never changed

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

**NOT DONE, AND IT IS A SEPARATE CALL:** the scope WORD is still offered over the air and at the
console. Option (3) as written says "stop offering it as a scope a manager may ask for", and that
is a vocabulary change -- it touches the control tool's table and
`node.config/config_written_scope_shows_what_moved`, which asserts the word works and passes. Since
the word now answers correctly and is documented as internal, removing it is tidiness rather than a
fix; it is left for Matt rather than taken on his behalf. **Sequenced after the SETTINGS lift**, which
is already changing the image's magic -- a chosen-flag wants to land in the same format change
rather than cost a second one.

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

**WHAT THIS COSTS.** Every refusal test in the suite asserts an ABSENCE: `test_13`'s `0xF0` item and
`test_16`'s policy-bounded trigger both say "nothing reached the air", which is the honest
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

## I.27 -- the cart's CONFIG block can be written and reaches nothing, and its enable flag disagrees with ddup's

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
finding 47, from 2026-12-04: "the relay STOPPED RECEIVING part-way through `test_12_diagnostics.sh`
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
reading a delta through `node_counters()` (test_03, test_15).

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

## I.35 The gateway's content store went on reading a file it had already replaced, and said the checksum agreed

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

## I.34 A content advertisement the radio REFUSED is accounted as if it aired, and eight of those silence an offer nobody ever heard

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
