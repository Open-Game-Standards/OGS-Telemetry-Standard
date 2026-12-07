# Common Channels Annex

Status: informative annex to the OGS-TS v1 schema. Channel names are *data*
carried in `ChannelDescriptor` — this annex has no schema or wire-format
impact. It ratifies well-known channel names **with required units** so
receivers can auto-map telemetry across games without per-game
configuration.

## Units

Channel units follow [CONVENTIONS.md](CONVENTIONS.md) C-3: SI units in the
spellings listed there, plus two declared exceptions, `degC` (temperature)
and `rpm` (rotational speed). Angles are always `rad`. Never degrees,
`km/h`, `kt`, `bar`, or `psi`; senders convert at the source.

## For senders

- If a channel's concept matches a ratified name below, use the ratified
  name, type, and unit exactly (`engine.rpm` is `rpm` and a number), and
  declare that type in the descriptor's `type`.
- You MUST NOT reuse a ratified name with a different unit — that is a
  different channel; give it your own name.
- Concepts not covered: name freely (`boat.anchorDepth`, `mech.reactorHeat`).
  Anything recurring may be ratified later (see below).

## For receivers

Match **exactly** on the ratified name — never fuzzy-match or substring-match
ratified names. A channel whose name+unit match an annex entry can be bound
with zero configuration. For everything else, fall back to per-game profiles.
Discovery always carries the sender's name and unit, so this annex is a
semantic convenience, never a dependency.

## Naming conventions (families — not ratified entries)

Some channel families recur across domains without single fixed semantics.
Use these prefixes so receivers can group them; individual names remain
free-form until a specific entry is ratified:

- `ctrl.*` — control inputs beyond the ratified ones below (`ctrl.total.*`
  after augmentation, `ctrl.steering.input`, …). Signs follow CONVENTIONS
  C-5: a positive input produces the positive rotation about the matching
  body axis.
- `wind.*` — per-tick wind: `wind.trueSpeed` / `wind.apparentSpeed` (m/s),
  `wind.trueDirection` / `wind.apparentAngle` (rad). Direction follows the
  meteorological **from** convention in the world frame; apparent angle is
  relative to the nose, positive = from the right (CONVENTIONS C-7);
  vector channels `wind.x/y/z` point toward where the air moves.
  Wind changes per gust, so it rides motion-frame channels — never the
  discovery-static `environment`.
- `air.*` — air data beyond the ratified entries below (`air.alphaX/Y/Z`
  angular accelerations, `air.variometer`, …).

- `haptics.*` — vibration sources, as a pair:
  `haptics.<source>.frequency` (`Hz`) and `haptics.<source>.amplitude`
  (0..1). Amplitude is the peak of a sine at that frequency. A sender that
  knows how strong its sources are relative to each other scales them all
  against one full scale, keeping that mix; otherwise 1 is the strongest the
  game produces for that source. For broadband shake the frequency is the
  center of the band. At amplitude 0 the frequency means nothing. Sources
  are named for the cause (`stallBuffet`, `gunfire`, `groundRoll`,
  `engine[2]`), not for the device that renders them. Both channels are
  carried in every motion frame (implementation-udp.md § Bounded refresh).

Further entries in these families are ratified as their naming stabilizes
across ≥2 games.

## Repeated parts

A part that occurs more than once is `family[n].name`, with `n` counting
from 1: `engine[2].rpm`, `gear[1].position`. A ratified `family.name` entry
covers its indexed forms with the same type and unit, and the unnumbered
channel describes part 1 or, for a single control, the whole vehicle.

## Counters

Something that happens faster than the tick, or must not be lost, is a
running total as well as (or instead of) an event. The name ends in `Total`
(`weapon.shotsTotal`, `weapon.recoilImpulseTotal` in `Ns`,
`weapon.releasedMassTotal` in `kg`). A counter only increases within a
session; a receiver acts on the difference between values, so a lost frame
loses nothing. The first value received is the baseline, and a lower value
sets a new one. Float32 counts whole numbers exactly up to 16,777,216.

## Ratification rules

1. The concept must exist in at least **two shipping games** (or clear
   equivalents across domains — e.g. `engine.rpm` for a car and a boat's
   propeller shaft).
2. Additions are pull requests to this file; OGS reviews for name quality
   (lowercase, dotted hierarchy), unit sanity, and non-overlap.
3. Entries are never renamed or re-united — corrections supersede by adding
   a new name and noting the deprecation inline.

## Ratified channels (v1)

| Name | Type | Unit | Description |
|---|---|---|---|
| `engine.rpm` | number | `rpm` | Crankshaft / shaft revolutions per minute. Senders SHOULD declare a `range` whose maximum is the rated maximum, so receivers can work in fractions of it |
| `engine.throttle` | number | — | Driver throttle input, −1..1 (C-3): −1 = full reverse thrust, 0 = idle/no thrust, +1 = full forward. Unidirectional vehicles simply send 0..1; reverse-by-gear cars keep the pedal here 0..1 and express direction via `transmission.gear` |
| `engine.torque` | number | `Nm` | Current engine output torque |
| `engine.temperature` | number | `degC` | Coolant / motor temperature |
| `engine.running` | boolean | — | Engine/motor currently producing power |
| `transmission.gear` | number | — | −1 reverse, 0 neutral, 1…n forward |
| `vehicle.speed` | number | `m/s` | Speed over ground (display conversions are the receiver's job) |
| `brakes.pedal` | number | — | Driver brake input, 0..1 (C-3) |
| `brakes.pressure` | number | `Pa` | Master cylinder brake pressure |
| `ctrl.steering.angle` | number | `rad` | Handwheel angle, + = right (C-4); the road wheel's own angle is schema `steerAngle` (C-6) |
| `input.clutch` | number | — | Driver clutch input, 0..1 (C-3) |
| `lights.headlights` | boolean | — | Headlights on |
| `lights.highBeam` | boolean | — | High beams on |
| `lights.wipers` | boolean | — | Wipers active |
| `lights.turnSignal` | number | — | −1 left, 0 none, 1 right |
| `aids.abs` | boolean | — | Anti-lock braking currently active |
| `aids.tcs` | boolean | — | Traction control currently active |
| `aids.esp` | boolean | — | Stability control currently active |
| `fuel.level` | number | — | Remaining fuel/energy fraction, 0..1 (C-3) |
| `fuel.rate` | number | `m3/s` | Current consumption rate (L/h ÷ 3.6e6) |
| `session.paused` | boolean | — | Simulation paused for the player (pause menu, sim pause). Carried in every motion frame; senders keep streaming while paused (C-11). Evidence: MSFS 2024 (SimConnect pause state, reference-msfs2024.md), X-Plane `sim/time/paused`, Assetto Corsa / ACC shared-memory status `AC_PAUSE` |
| `session.replay` | boolean | — | A replay is playing rather than live simulation. Receivers treat it like a pause by default (CONVENTIONS C-11). Evidence: X-Plane `sim/time/is_in_replay`, iRacing `IsReplayPlaying`, Assetto Corsa / ACC status `AC_REPLAY` |
| `session.inControl` | boolean | — | The player is controlling the primary object in a live simulation. Carried in every motion frame (C-11). |
| `session.simRate` | number | — | Simulation time per real time: 1 = real time, 4 = 4× accelerated, 0.5 = slow motion. Evidence: X-Plane `sim/time/sim_speed_actual`, MSFS `SIM RATE` |
| `air.indicatedAirspeed` | number | `m/s` | Indicated airspeed |
| `air.trueAirspeed` | number | `m/s` | True airspeed |
| `air.verticalSpeed` | number | `m/s` | Rate of climb, + = climbing |
| `air.mach` | number | — | Mach number |
| `air.aoa` | number | `rad` | Angle of attack, + = nose above the flight path |
| `air.beta` | number | `rad` | Sideslip angle, + = relative wind from the right (as C-7 apparent angles) |
| `air.loadFactor` | number | — | Normal load factor in g, 1 in level flight |
| `air.turnBall` | number | — | Slip/skid ball, −1..1, + = ball right of center |
| `ctrl.elevator` | number | — | Pilot pitch input, −1..1, + = nose-up (C-5) |
| `ctrl.aileron` | number | — | Pilot roll input, −1..1, + = roll right-down (C-5) |
| `ctrl.rudder` | number | — | Pilot yaw input, −1..1, + = nose-right (C-5) |
| `ctrl.flaps` | number | — | Flap lever, 0..1 (0 = retracted); where the surfaces are is `flaps.position` |
| `ctrl.spoilers` | number | — | Spoiler / speedbrake lever, 0..1 (0 = retracted; an armed state rides its own channel) |
| `ctrl.trim.elevator` / `ctrl.trim.aileron` / `ctrl.trim.rudder` | number | — | Trim, −1..1, signs as the matching control (C-5) |
| `gear.position` | number | — | Landing gear extension, 0 = up, 1 = down |
| `flaps.position` | number | — | Actual flap extension, 0..1 (0 = retracted) |
| `spoilers.position` | number | — | Actual spoiler / speed brake extension, 0..1 |
| `brakes.left` / `brakes.right` | number | — | Left and right brake input, 0..1 |
| `vehicle.onGround` | boolean | — | At least one wheel or skid is on a surface |
| `env.heightFromGround` | number | `m` | Height above the surface below |
| `engine.manifoldPressure` | number | `Pa` | Absolute manifold pressure |
| `ap.on` | boolean | — | Autopilot is flying the controls |
| `warn.stall` | boolean | — | Stall warning active |
| `vehicle.id` | text | — | The game's own identifier for the vehicle type (session value). Stable across sessions, and across liveries, languages and display names where the game allows. Unique only within a game, so receivers key settings on `gameName` and `vehicle.id` |
| `air.dynamicPressure` | number | `Pa` | Dynamic pressure of the airflow |
| `controlSurface.elevator` / `controlSurface.aileron` / `controlSurface.rudder` | number | `rad` | Surface deflection, + = the direction that produces nose-up pitch, right-side-down roll, nose-right yaw (C-4). The aileron value is the mean of the pair, (left − right) / 2 with each trailing-edge down positive |
| `ffb.steering.torque` | number | `Nm` | Torque on the steering column, + = toward the right (C-13) |

Evidence for the `air.*`, `ctrl.*` and `gear.position` entries: MSFS 2024,
X-Plane 12, DCS World, Falcon BMS and IL-2 (the sender references and the
OGS-TS Bridge's sources for them). Further evidence:

<!-- vale Vale.Spelling = NO -->

| Name | Evidence |
|---|---|
| `flaps.position`, `spoilers.position` | X-Plane 12, DCS World, IL-2, War Thunder |
| `brakes.left` / `brakes.right` | MSFS 2024, X-Plane 12 |
| `vehicle.onGround` | MSFS 2024, X-Plane 12, Falcon BMS |
| `env.heightFromGround` | MSFS 2024, X-Plane 12, DCS World, IL-2, Falcon BMS, Condor |
| `engine.manifoldPressure` | X-Plane 12, iRacing, War Thunder |
| `ap.on`, `warn.stall` | MSFS 2024, X-Plane 12, DCS World |
| `ffb.steering.torque` | iRacing, rFactor 2 |
| `air.dynamicPressure`, `controlSurface.*` | MSFS 2024, X-Plane 12 |
| `session.inControl` | iRacing `IsOnTrack`, Forza `IsRaceOn`, MSFS `CAMERA STATE`, ManiaPlanet game state, X-Plane `sim/flightmodel2/misc/has_crashed` |
| `vehicle.id` | DCS World, MSFS 2024, War Thunder, X-Plane 12 |

<!-- vale Vale.Spelling = YES -->

## Control loading and force feedback

Proposed names, not yet ratified. Signs and the spring model are
CONVENTIONS C-13. `<axis>` is `pitch`, `roll` or `yaw`: the cockpit control
whose position is `ctrl.elevator`, `ctrl.aileron` or `ctrl.rudder`. These
name the control the pilot holds, so they fit a cyclic or side stick as well
as a stick; a surface's hinge moment is a different quantity.

| Name | Type | Unit | Description |
|---|---|---|---|
| `ffb.<axis>.center` | number | — | Spring center, −1..1, in control position |
| `ffb.<axis>.stiffness` | number | `N` | Newtons per unit of position, + = restoring |
| `ffb.<axis>.bias` | number | `N` | Steady force independent of position |
| `ffb.<axis>.force` | number | `N` | Total steady force at the current position |
| `ffb.<axis>.shake.frequency` | number | `Hz` | Frequency of the shake on the control; the center of the band for broadband buffet |
| `ffb.<axis>.shake.amplitude` | number | `N` | Peak force of a sine at that frequency; 0 = no shake |
| `ffb.<axis>.travel` | number | `m` | Grip or pedal travel from position 0 to 1 (session value) |
| `ffb.<axis>.gameDriven` | boolean | — | The game is driving a device on this axis |

Every `ffb.*` channel except `travel` is carried in every motion frame
(implementation-udp.md § Bounded refresh).

`travel` lets a receiver scale to a device whose throw differs from the
aircraft's: `stiffness / travel` is the spring rate in newtons per metre.

Deliberately out of scope for now: race state (`race.lap`,
`race.position`, lap timing) — recurring, but domain-specific enough to go
through the ratification process as a real first test of it.

## Event names (unratified — same process as channels)

`EventFrame` stimuli (CONVENTIONS C-10) use dot-namespaced names, ratified
by the same ≥2-game bar as channels. Candidates seen in the wild so far
(none yet two-game, none ratified):

| Name | Notes |
|---|---|
| `body.impact` | collision, direction + intensity |
| `weapon.fire` | the player's own weapon firing |
| `weapon.hit` | being hit; direction points toward the shooter |
| `explosion` | high-intensity, often sustained |
| `surface.scrape` | duration > 0 sustain window |
| `footstep.stomp` | heavy footfall (also derivable from `LegState.contact`) |

Senders facing a concept not listed: name freely, exactly as with
channels (`mech.stomp`, `space.decompress`). Reuse only exact ratified
names.
