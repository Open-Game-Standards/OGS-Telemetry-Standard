# Implementing OGS-TS

The single path from zero to a conformant sender or receiver — for any
language, any engine (including your own). Everything normative lives in
this repo; the reference implementations and engine plugins are siblings.

## Read in this order

1. [README](README.md) — what the standard is and is not
2. [CONVENTIONS.md](CONVENTIONS.md) — units, world frame, quaternion
   policy, signs, timestamps. **Read before writing any value.** The
   world frame is left-handed, +Z forward, +Y up, metres; rotations are
   radians; channel units are SI plus a closed whitelist
3. [ogs_telemetry.capnp](ogs_telemetry.capnp) — the schema (single
   source of truth). It is self-contained: feed it to any Cap'n Proto
   toolchain
4. [implementation-udp.md](implementation-udp.md) — the 8-byte `OMT1`
   envelope, multicast group/port, TTL, liveness rules
5. [implementation-capnproto.md](implementation-capnproto.md) — schema
   usage, message framing, and the encoding rules senders and receivers
   follow
6. [CHANNELS.md](CHANNELS.md) — ratified channel names with required
   units. Use them when the concept matches; never re-unit a ratified name
7. [recording.md](recording.md) — the `.ogsrec` capture format, for tools
   that record and replay sessions

## The minimum conformant sender

1. **Discovery** — one `DiscoveryFrame` at session start, re-sent every
   ~2 s (late joiners) and whenever anything it declares changes. It must
   declare your primary object and every channel you stream, with ids
   that stay stable for the session, each with its value `type`. Increment `generation` whenever
   anything declared changes (not for session values alone). A typical
   sender fits one datagram and leaves `page` and `pageCount` at 0; a
   sender with hundreds of channels pages it. Every datagram is at most
   1,400 bytes (implementation-udp.md § Datagram budget)
2. **Motion** — `MotionFrame`s at your telemetry rate (60–120 Hz
   typical), declared as discovery's `motionRateHz`: object name, position + unit quaternion in the CONVENTIONS
   world frame, channel values keyed by discovery ids. Keep sending while
   the game is paused, and report the pause with `session.paused`
   (CONVENTIONS C-11)
3. **Events (optional)** — `EventFrame`s on in-game stimuli, re-carried
   ~100 ms for loss tolerance, session-monotonic ids
4. **Envelope** — every datagram is `OMT1` + frame-type byte + reserved
   zeros, then the Cap'n Proto message (single segment), following the
   encoding rules in implementation-capnproto.md
5. **Transport** — UDP multicast, default group `239.255.17.17:40123`
   (IPv6: `[ff12::4f47:5453]:40123`, one family per session),
   TTL 1 (local subnet), every frame from one socket (implementation-udp.md
   § Senders and sessions)
6. **Size** — stay within the sender size envelope
   (implementation-udp.md § Sender size envelope): one datagram per tick
   and ~30 KB of discovery. A game with deeper telemetry offers its own
   API alongside OGS-TS and still publishes the core and a curated set
   here

That's the whole contract. Receivers also apply the liveness,
duplicate removal, page-merge and generation rules in implementation-udp.md.

### Conformance levels

A sender or receiver states the level it meets, so users and developers
know what to expect. Each level includes the ones before it. The
[OGS-TS Monitor](https://github.com/Open-Game-Standards/ogs-ts-monitor)
checks most of it live.

**Senders**

| Level | Requires |
|---|---|
| **Core** | the minimum conformant sender above: envelope, discovery declaring the primary object and every channel with its value type, re-sent every ~2 s and on change with the generation rules, pose motion frames, every datagram within 1,400 bytes, one socket |
| **Motion** | Core, plus: native dynamics (`bodyDynamics` or `kinematics`), `session.paused` with streaming kept up while paused (C-11), a declared `motionRateHz`, gravity declared (C-12), encoding that byte-matches the conformance corpus |
| **Full** | Motion, plus: ratified channel names wherever the concept matches (CHANNELS.md), events with session-monotonic ids and replay (C-10) where the game has stimuli, the sender size envelope, instance identity, and the competitive play and privacy guidance below |

**Receivers**

| Level | Requires |
|---|---|
| **Core** | decodes the positive corpus and survives the negative corpus as specified; per-sender sessions; page merging and generations; liveness and session end |
| **Hardware** | Core, plus: the trust and safety rules (implementation-udp.md § Trust and safety: one bound session, output limits, implausible input as a fault, arming), pause, replay, simulation-rate and player-control handling (C-11), and for force devices the force output rules (implementation-udp.md § Force outputs) and control-force ownership (C-13) |

State it as, for example, "OGS-TS sender: Motion" or "OGS-TS receiver:
Hardware".

### Naming games and objects

`gameName` identifies the session's source on receiver UIs and in
per-game state (channel mappings, profiles), so senders SHOULD use the
engine's product/project name when one is available (`Application.productName`,
`FApp::GetProjectName()`, …) rather than a process/executable name; if only
the executable is available, strip pack/build tokens ("Game-Win64-Shipping"
→ "Game"). Users can always override via sender config. Where more than
one instance can run on a network (two rigs, a sim and its instructor
station), senders SHOULD let the user set `instanceLabel`, and SHOULD fill
`host` with the machine's host name; receivers show both in session
pickers and pin choices by them (implementation-udp.md § Senders and
sessions).

Object `name` is the identity receivers match motion frames to discovery
by — it MUST stay stable for the session. Senders that track a
runtime-discovered object (an injected mod following the local pawn)
SHOULD keep a stable role name ("player") and surface what is
being tracked in `typeLabel`, updated by a discovery re-send when it
changes (possession, vehicle swap). Raw instance names (UE
"BP_Foo_C_3", Unity "Player (2)") are not stable — strip the instance
suffix before putting them on the wire.

### Receiver profile selection

Motion software that lets users tune rig response selects profiles along
a three-level cascade over discovery, most to least specific:

1. `gameName` — per-game profile (channel mappings, cueing defaults)
2. the primary object's `ObjectType` — cueing preset per class (car vs
   aircraft vs watercraft vs on-foot humanoid)
3. the primary object's `vehicle.id` channel, or its `typeLabel` when the
   sender declares no `vehicle.id` — per-vehicle refinement, when a user
   wants one specific machine to respond differently from its class

Each level falls back to the one above it when nothing matches.
`typeLabel` is sender-chosen free text: receivers match it exactly
(case-sensitive equality), never fuzzily — an absent or unmatched label
simply keeps the `ObjectType` preset. The switch signal is discovery
itself: a vehicle swap re-sends discovery immediately (the ~2 s periodic
re-send heals a lost one), so profile swaps land in realtime while the
motion stream never changes shape.

### Competitive play and privacy

Everything a sender declares reaches every device on the network.

- **Competitive multiplayer:** publish only the local player's own object and channels. Other players' positions, states or hidden information (a radar of the field, an opponent's fuel) are a cheat feed, and multiplayer games SHOULD NOT publish them while a competitive session runs. Spectator, replay and single-player modes may publish other objects.
- **Personal data:** do not publish other people's personal data (names, account ids, chat) by default. A sender that offers it (a league overlay) makes it a user opt-in. The local player's own display name is the user's choice too.
- **Location:** geographic position (`position.lat/lon`) of a real-world-mapped sim is the simulated aircraft's or vehicle's, not the user's; senders never publish the device's own location.

## Game-native units (bind-path conversions)

The wire speaks C-3 units only. Games rarely do. The engine SDKs'
bind path converts game-native readings to the channel's declared unit
at bind time — a factor precomputed once, then one multiply per sample.
The shared conversion set, kept identical across the reference
implementations:

| Quantity | Source (game-native) | Target (wire) | Factor |
|---|---|---|---|
| speed | km/h | m/s | ÷3.6 |
| speed | mph | m/s | ×0.44704 |
| speed | ft/s | m/s | ×0.3048 |
| speed | kn | m/s | ×1852/3600 |
| length | ft | m | ×0.3048 |
| angle | deg | rad | ×π/180 |
| angular rate | deg/s | rad/s | ×π/180 |
| rotation rate | rps | rpm | ×60 |
| acceleration | g | m/s² | ×9.80665 |
| acceleration | ft/s² | m/s² | ×0.3048 |
| pressure | bar | Pa | ×10⁵ |
| pressure | psi | Pa | ×6894.757293168361 |
| pressure | `kPa` | Pa | ×1000 |
| mass | g | kg | ×10⁻³ |
| ratio | % | (no unit) | ×10⁻² |
| temperature | °F | °C | (v−32)×5/9 |

This set is implementation guidance, not a clause: nothing here rides
the wire. Source units are never declared on a channel — a channel whose
name matches a ratified CHANNELS.md entry uses that entry's unit exactly.
Readings outside the set convert inside the getter; an unknown pair
fails the bind rather than guessing a factor onto the wire.
Implementations that extend the set keep it identical across engines —
the reference suites verify it (.NET conversion tests; UE
`OgsConversionTestActor` on the wire; Godot `ConformanceCheck`).

### Native angular velocity (component sense)

Engines that expose a measured angular velocity (Unity
`Rigidbody.angularVelocity`, Unreal `GetAngularVelocityRadPerSecond`,
PhysX `readAngularVelocity`) report it in the engine's *stored-Hamilton*
component sense, which differs from C-4 on two of three axes: a positive
stored rotation about +y is nose-right (matches C-4 +yaw), but about +x it
tilts the nose down and about +z it rolls left-side-down. Senders that
bind native rates instead of deriving them from pose deltas must

1. rotate the world-frame reading into the body frame (the inverse of the
   reported orientation), then
2. map components as **(−x, +y, −z)** onto C-4.

The derivation and its receiver-side anchors live in the reference
implementations' `BodyDynamicsDeriver` (dotnet/Unity/Godot share the C#
class; UE has the C++ twin). Getting this wrong inverts pitch and roll
cues silently — prefer the shared helper over hand-mapping.

### Deriving dynamics from pose

A sender with no native accelerometer or angular rate derives `bodyDynamics`
from successive poses. It SHOULD:

1. **Start from the static value.** On its first sample, and after any
   reset (spawn, spawning again, teleport, a change of tracked object, regaining control, resuming
   from a pause per C-11), report the gravity reaction in the body frame
   and zero angular rates.
2. **Seed velocity at a reset, not zero.** The sample after a reset takes
   the previous velocity from that sample's own velocity (engine-measured
   when the engine has one, otherwise the position delta) and keeps
   reporting the static value. Differencing against a zero previous
   velocity reads a craft that is already moving as a jump from rest: a
   false acceleration of `v / dt`, large for any vehicle and enormous for a
   spacecraft at cruise.

The reference `BodyDynamicsDeriver` does both, and the conformance suites
check it (conformance/README.md § Sender behaviour).

Two timing problems can also create acceleration that the game doesn't
have. This is advice, with no conformance check.

- **A position may not change once per sample.** A game can step physics at
  a different rate from the sender's frames. One frame then covers no step
  and another covers two, so dividing each frame's movement by its frame
  time makes a steady speed look like repeated acceleration and braking. Use
  the engine's velocity when it matches how the object moves. Without it,
  time each movement to the position updates, or filter out the outliers.
- **Slow motion changes the time that movement covers.** When positions
  follow a slowed game clock, calculate velocity and acceleration with that
  clock. Real time makes a slowdown look like braking, and the return to
  full speed look like acceleration. While the game holds the simulation
  still, hold off calculating. Only the calculation uses game time: message
  timestamps stay on real time.

## Validate against the conformance corpus

[`conformance/`](conformance/) holds golden datagrams (envelope included)
plus a semantic manifest. Two checks, either or both:

- **Decode**: parse each `.hex` and compare against the manifest — proves
  your reader
- **Encode**: build each manifest input in canonical OGS encoding and
  byte-compare with the `.hex` — proves your writer

All corpus floats are float32-exact, so comparisons need no epsilon.

Receivers also run the **negative corpus**
([conformance/negative/](conformance/negative/)): malformed, foreign and
future-shaped datagrams, each with what a receiver must do (skip, count a
decode error, read an unknown variant as its default, drop a value, treat
non-finite pose as a fault).

Instant sanity check with the official tool. Note the `.hex` files are
text: the 8-byte envelope is 16 hex characters, so strip from character
17 (not byte 9):

```bash
tail -c +17 conformance/vectors/motion-pose.hex | xxd -r -p \
  | capnp decode ogs_telemetry.capnp MotionFrame
```

(No `capnp` CLI handy? The same check in Python: `pip install pycapnp`,
then `capnp.load("ogs_telemetry.capnp").MotionFrame.from_bytes(
bytes.fromhex(open("conformance/vectors/motion-pose.hex").read().strip()[16:]))`
— use it as a context manager.)

## Fastest paths by engine

| Situation | Start from |
|---|---|
| **Custom .NET engine** (MonoGame, Stride, FNA, bespoke) | [`ogs-ts-dotnet`](https://github.com/Open-Game-Standards/ogs-ts-dotnet) — `Ogs.Telemetry` is engine-agnostic by design; the Unity and Godot plugins are thin wrappers over it |
| **Custom C++ engine** | [`ogs-ts-unreal/Source/OgsTelemetryCore`](https://github.com/Open-Game-Standards/ogs-ts-unreal) — std-only, zero dependencies, byte-exact against the corpus; vendor it and add your socket + glue |
| **Any other language** | The schema + this page + any official `capnp` implementation (C++, Rust, Go, Python, Java, JS…) — its messages are valid OGS-TS payloads as-is; convert them to canonical form to byte-match the corpus |
| **Unity / Unreal / Godot** | The engine plugins ([ogs-ts-unity](https://github.com/Open-Game-Standards/ogs-ts-unity), [ogs-ts-unreal](https://github.com/Open-Game-Standards/ogs-ts-unreal), [ogs-ts-godot](https://github.com/Open-Game-Standards/ogs-ts-godot)) — wired and validated |

Testing your sender: the [OGS-TS Monitor](https://github.com/Open-Game-Standards/ogs-ts-monitor)
(Windows, Linux, macOS) shows what it sends and checks every frame against
this standard, listing anything non-conformant by rule. From a terminal, the
reference receiver prints the stream with its core checks:
[`ogs-ts-dotnet`](https://github.com/Open-Game-Standards/ogs-ts-dotnet) → `dotnet run --project src/TelemetryReceive`.
