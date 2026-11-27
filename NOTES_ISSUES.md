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

---

## I.1 The mesh beacon interval is a fleet-wide constant held on one node

**Status: RESOLVED 2026-09-28**, by option 3 below: the root states its cadence in the beacon and a
relay derives its timeouts from what it heard. Kept here rather than deleted because the reasoning
is the record of why the beacon carries a field that looks redundant, and why two config ids are
retired. Raised 2026-09-28 while migrating gateway config to the shared tables.

### What

The root's beacon interval sets the cadence of the whole tree, and every relay's ageing constant is
derived from it -- but the relays cannot see it, and nothing stops the two from disagreeing.

A relay does not beacon on a timer. It rebroadcasts, once, when what it advertises changes:

```c
/* rebroadcast if our advertised beacon changed (first join / new gen / cost) */
if (!was_joined || n->my_cost != old_cost || n->my_generation != old_gen)
    mesh_transmit_beacon(n, now_ms);
```

That is the intended design and it is a good one: ONE CLOCK, at the root. The root beacons every
`MESH_BEACON_INTERVAL_S` and bumps `generation`; the bump propagates down as each relay sees a newer
generation and rebroadcasts once, jittered. N relays beaconing on N intervals would drift against
each other and leave nobody able to say what the tree's refresh rate is.

The consequence is that a peer's freshness is refreshed ONLY by beacons -- `mesh_peer_upsert()` is
reached only from `mesh_on_beacon()` -- so the root's interval bounds how long a relay may wait
before deciding its peers, and its parent, are gone.

### The evidence

The relay's defaults already encode the root's number, in comments, as assumptions:

| constant | default | its own comment |
|---|---|---|
| `IOTDATA_CONFIG_MESH_PEER_TTL_MS` | 300000 | `/* ~5x a 60s beacon */` |
| `IOTDATA_CONFIG_MESH_PARENT_TIMEOUT_MS` | 190000 | `/* ~3 missed 60s beacon rounds */` |
| `IOTDATA_CONFIG_MESH_BEACON_INTERVAL_S` | 60 | the root's, and the "60s" both of the above mean |

Those hold at the defaults. They are also all three SETTABLE, independently, on different machines.
Set the root to `mesh-beacon-interval-s = 600` and leave the relays alone: every relay drops its
parent at 190s, drops its peers at 300s, goes orphan, and re-joins when the next generation arrives
-- a fleet-wide flap every ten minutes, caused by one number on one box, with nothing in any log
saying the two are related.

### Why nothing catches it

The config framework's cross-entry validation (`iotdata_config_update_peek()`) reads the LOCAL
table. These rows are not in one table and never will be: `MESH_BEACON_INTERVAL_S` is in the
gateway's, `MESH_PEER_TTL_MS` and `MESH_PARENT_TIMEOUT_MS` are in each relay's. The relationship is
between machines, so no validator can express it and no single node can refuse the write.

Nor can a relay infer it. It sees beacons arrive, but "slower than I expected" and "my parent is
gone" are the same observation -- which is exactly the condition being mis-detected.

### What the options look like

1. **Say the rule and leave it to the operator.** Document the ratio (`peer_ttl > 3 x beacon
   interval`, say) in Appendix G and stop. Cheapest; relies on whoever changes the number reading
   the right paragraph.
2. **Bound the root's row.** Cap `MESH_BEACON_INTERVAL_S` at something the shipped relay defaults
   survive. Enforceable locally, but it caps the fleet from one node's table and is wrong the moment
   a deployment tunes its relays differently.
3. **Put it in the beacon.** The root already advertises `generation`, `cost` and `flags`; it could
   advertise its interval, and a relay could derive its own timeouts from what it actually hears
   rather than from a constant. This makes the coupling explicit and self-correcting, and it is the
   only option that survives a mixed fleet -- but it is a wire-format change.
4. **Make the relay's timeouts adaptive.** Measure the observed inter-beacon interval and scale the
   timeouts off the measurement. No wire change; harder to reason about, and wrong for the first
   few rounds after a join.

### What was done

**Option 3.** Stating the interval rather than a derived timeout was the deliberate choice: the root
knows its cadence, the relay knows its own tolerance, and the relay is left with something it can
take apart rather than an answer it must accept.

- **The wire.** `BEACON` gains `interval_s` (u16 seconds) at bytes 9-10, so 9 bytes becomes 11, and
  the field is MANDATORY: every beacon carries it, and a frame short of 11 bytes is not a beacon.
  It was built optional-by-length first, so a pre-interval root and a new relay could interoperate
  without a flag day. That is the right instinct for a deployed protocol and the wrong one for this
  one, which is still in development with nothing in the field that cannot be reflashed: optional
  buys a compatibility nobody needs and charges for it for ever, in a format where "is the cadence
  stated?" becomes a question every reader keeps having to ask. Mandatory puts the tree's clock in
  every frame and narrows `interval_s = 0` to one honest meaning -- the SENDER does not know it
  either, being a relay that has joined but not yet heard a beacon of its own.
- **The relay's rows became ROUND COUNTS.** `MESH_PEER_TTL_MS` and `MESH_PARENT_TIMEOUT_MS` become
  `MESH_PEER_TTL_ROUNDS` and `MESH_PARENT_MISS_ROUNDS`, keeping their ids (0x042, 0x050). A round
  was always the unit these numbers meant; their old comments said so in words ("~3 missed 60s
  beacon rounds") while their values said milliseconds. Being relative is what makes the
  inconsistency impossible rather than merely unlikely, and the min/max validator between them is
  now checkable locally for the right reason: both sides live on the same node.

  Keeping the ids is a deliberate exception to never-reuse, recorded in `iotdata_node_config_mesh.h`
  beside the rule. Same meaning, different unit and width, so a stale cached name->id map would read
  a live value and be wrong about it -- which is the thing burning an id prevents. It is safe only
  while nothing deployed can be confused by it, which is true today and will not always be.
- **A relay rebroadcasting a beacon carries the interval down**, so a node three hops out ages
  against the same clock as one at the top.
- **The fallback is the build's assumption**, used only until the first beacon arrives -- which is
  also the only window in which a relay has no peers to expire and no parent to lose.

**Changing the interval is safe**, which was not obvious and is the reason the design works: the
root advertises the new value on a beacon that is still due on the OLD schedule, so every relay has
widened its timeouts before the longer gap begins.

**What it would have cost.** A deployment slowing the beacon to save air time -- the obvious thing
to do on a busy 2.4kbps channel, and the only reason anyone would touch the number -- would have
orphaned every relay in the tree once per round, indefinitely, with nothing in any log connecting
the two settings.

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

### What is still open

`IOTDATA_ERR_BUF_TOO_SMALL` reads "Buffer too small for minimum packet". For this case the packet
is over a maximum rather than under a minimum, so the words mislead even though the code is
right. The message is shared with the genuine below-minimum uses, so it wants rewording to cover
both rather than a second code.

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
