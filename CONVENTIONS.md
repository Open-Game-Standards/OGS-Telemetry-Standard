# OGS-TS Conventions (normative)

One closed set of conventions for every value on the wire. Schema field
comments, `CHANNELS.md` families, and per-game references cite these clauses
by number (`C-3`); nothing may contradict them. Adding or changing a clause
is a spec change (see DESIGN.md, Evolution).

## C-1 Frames

- **World frame** — left-handed, +Z forward, +Y up, +X right, meters,
  seconds.
- **Body frame** — the world frame rotated by the object's quaternion:
  x +right (sway), y +up (heave), z +forward (surge).
- **Object-local frame** — one sender-chosen origin per object (typically
  the CG), used by drive-point offsets and named points; declared via
  `referencePoint` + `namedPoints`.
- **Down** — unless declared otherwise (C-12), gravity acts along world −Y.

## C-2 Orientation

Orientation is a unit quaternion (x/y/z/w). Senders normalize; receivers may
renormalize defensively. Either sign is the same rotation — receivers must
not prefer one sign. The quaternion rotates **world axes into body axes**:
it is the object's attitude, so a body-frame vector `v_body` is
`v_world = q · v_body` in the world frame and `v_body = q⁻¹ · v_world` the
other way (C-12 uses the latter for specific force).
A sender that does not measure orientation sends the identity quaternion
`(0, 0, 0, 1)` and sets `ObjectDescriptor.orientationUnmeasured`; all-zero
is not a rotation. A sender that does not measure position sends zeros and
sets `positionUnmeasured`.

Receivers do not read an unmeasured value as a measurement. With
`orientationUnmeasured`, the object is not known to be level: receivers do
not cue tilt from the quaternion, rotate vectors between world and body
frames with it, or remove gravity from specific force with it (C-12).
`bodyDynamics` stays usable as it is, in the body frame. With
`positionUnmeasured`, receivers derive nothing from position.

## C-3 Units

SI units everywhere, with one closed whitelist of declared exceptions. The
`unit` column is the exact string a channel declares:

| Quantity | `unit` | Status |
|---|---|---|
| length; velocity; acceleration | `m`; `m/s`; `m/s2` | SI |
| angle; angular rate; angular acceleration | `rad`; `rad/s`; `rad/s2` | SI, never degrees |
| time; frequency | `s`; `Hz` | SI |
| mass; mass flow; moment of inertia | `kg`; `kg/s`; `kg*m2` | SI |
| volume; volume flow | `m3`; `m3/s` | SI |
| force; torque; impulse; pressure | `N`; `Nm`; `Ns`; `Pa` | SI |
| energy; power | `J`; `W` | SI |
| voltage; current | `V`; `A` | SI |
| temperature | `degC` | declared exception |
| rotational speed | `rpm` | declared exception |
| normalized quantities, 0..1 or −1..1; counts; enumerations | `""` | no unit |

Extending the table is a spec change; a unit outside it never rides the
wire. Receivers trust the declaration and never guess units onto the wire.

`degC` and `rpm` are the only two exceptions because, unlike velocity,
acceleration, force, and pressure, neither quantity typically feeds
further receiver-side math: washout filters, FFB force calculations, and
cueing transforms consume m/s, m/s², N, and Pa directly, so keeping those
SI avoids a hidden conversion before they can be used. Temperature and
rotational speed are terminal — read by a gauge, dashboard, or logger and
nothing else — so there SI buys the wire nothing, and the exception
matches what every tachometer and thermometer already shows. Speed does
not get the same exception despite `km/h`/`mph` being the common dashboard
unit, because velocity is exactly the kind of value consumer-side
kinematics (interpolation, derived acceleration, cueing) operates on
directly, the same reason pressure and force stay SI.

## C-4 Rotation sign

Rotations follow the body axes of C-1: **+pitch = nose-up (about x),
+yaw = nose-right (about y), +roll = right-wing/ right-side down (about
z)**. In this left-handed frame, a positive rotation about an axis appears
clockwise when viewed looking along that axis. Every angular quantity on
the wire (angular velocity, Euler-derived angles, steering angles) uses
this same sense — positive steering turns the same direction as +yaw:
**positive = right**. Symmetric-pair deflections (wing flap) are positive
= tip up on either side.

## C-5 Control inputs

Driver/control input channels (`ctrl.*`) follow the same rule as C-4: a
positive input produces the positive rotation about the corresponding body
axis — `ctrl.elevator` + = nose-up, `ctrl.rudder` + = nose-right,
`ctrl.aileron` + = roll right-down, `ctrl.steering.angle` + = steering
right. Pedals/levers are 0..1 (C-3). Control inputs describe what the
*driver* did; effects on the vehicle live in schema fields or other
channels (C-6).

## C-6 Identity — what a value measures

A value lives on the physical object it is named for. Schema fields in a
`WheelState` describe that road wheel; `steerAngle` is the angle of that
wheel about its steer axis, **not** the handwheel (that is
`ctrl.steering.angle`). Anything measuring the driver's input is a `ctrl.*`
channel; anything measuring the vehicle's state is a schema field or
object/channel state. When a source mixes these (stick position vs.
orientation), senders resolve the identity before naming the value.

## C-7 Wind

`wind.*Direction` is the meteorological **from** convention, radians, in
the world frame of C-1 (direction from which the wind blows, measured as
yaw about +Y). Apparent-wind angles are relative to the object's nose,
**positive = from the right**. Wind vector components (`wind.x/y/z`) point
**toward** where the air moves, world frame (a vector, not a bearing).

## C-8 Timestamps

`MotionFrame.timestamp` is seconds since the session anchor
(`sessionStartUnixUs`, µs wall clock, from discovery). Timestamps are
monotonic within a session; a new anchor value declares a new session.

## C-9 Precision

Sampled values are Float32, not Float64 (`MotionFrame.timestamp` and
discovery's `Range` are Float64): every consumer class (motion
cueing, haptics, dashboards) renders or actuates from the value within
one frame, so the ~7 decimal digits of relative precision Float32 gives
is already well past what a physical actuator or a human eye resolves,
and halving every float field's wire cost matters at 60-120 Hz where
Float64 would not buy a receiver anything it can use. The one place this
trades against absolute magnitude is large worlds, handled structurally
rather than by widening the type: world `position` assumes a
session-stable local origin, so large-world senders re-origin on
teleport/session start rather than emitting absolute planetary
coordinates. Geographic lat/lon rides channels, where Float32 gives ~1 m
precision at Earth magnitudes — display-grade, not navigation-grade;
senders needing more split the value into coarse and fine channels.

Every number a sender puts on the wire MUST be finite: never NaN or
infinity. A sender with no finite value for a channel leaves it out of that
frame; for a force or vibration channel it sends 0.

## C-10 Events

`EventFrame` carries discrete stimuli (impacts, gunfire, footsteps) for
haptic and cueing consumers. Each event carries a session-monotonic `id`;
the transport is lossy, so senders SHOULD re-carry recent events (~100 ms
window) and receivers MUST dedup by id. A sender MUST send every event at
least once, however slowly it ticks, and keeps every event frame within the
datagram budget (implementation-udp.md § Event splitting). `intensity` is 0..1 normalized
(C-3). `duration` is seconds: 0 = momentary impulse, >0 = a sustain
window the consumer may render continuously. `direction` is optional,
in the body frame (C-1) of the associated object, and points **toward the
source** of the stimulus — a hit from the left has −x. Event names use
dot-namespaced strings ratified like channel names (CHANNELS.md).

## C-11 Pause and control

A pause (pause menu, sim pause, photo mode, any state where simulation
time stops for the player) is not the end of a session. Without a signal,
a paused sender is indistinguishable from a dead one, and a motion rig
holds whatever attitude the game froze in.

Senders:

- A sender that can tell when its game is paused SHOULD declare the
  ratified boolean channel `session.paused` (CHANNELS.md) on its primary
  object and carry its value in **every** motion frame, so a receiver
  that joins mid-pause sees it on the first frame.
- While paused, a sender MUST keep sending: discovery on its normal
  re-send cadence and motion frames at its normal rate, under the same
  session anchor, with timestamps that keep advancing (C-8 — they are
  wall-clock, not game time). Pose carries the frozen values.
- While paused, a sender SHOULD send `noDynamics`: no specific force or
  angular rates are measured while the simulation is stopped, and a
  derivative taken across the pause boundary is meaningless.
- While paused, a sender SHOULD NOT send new events (C-10), and SHOULD
  discard events queued before the pause rather than send them after it:
  actuators are settling, and a stimulus from before the stop is stale.
- A sender that cannot tell when its game is paused does not declare the
  channel.

Receivers:

- While `session.paused` is true, receivers SHOULD bring actuators to
  rest at a gentle, receiver-chosen rate (motion platforms toward their
  neutral or park position) and SHOULD stop rendering haptic output; on
  resume they SHOULD return to the live values without a step. Devices
  that apply force follow implementation-udp.md § Force outputs.
- A pause MUST NOT count toward staleness or session end
  (implementation-udp.md, Liveness): the sender is still streaming.
- An undeclared `session.paused` means the sender does not report
  pauses, never "paused".

Replay and simulation rate:

- A replay is not live simulation: the motion is a recording the player
  watches. While `session.replay` is true, receivers SHOULD behave as for
  a pause by default; a user may opt in to motion during replays.
- `session.simRate` is simulation time per real time. Pose and dynamics
  are reported as the simulation computes them, so at a rate other than 1
  accelerations are the accelerated simulation's. Receivers SHOULD bring
  actuators to rest when the rate is not 1, unless the user opts in.
  Timestamps stay wall-clock (C-8).

Control:

`session.inControl` says whether the player is controlling the primary
object in a live simulation. It's false in menus, while loading, after the
object is destroyed, and while the player watches or waits instead of
controlling it (spectating, sitting in the garage). An autopilot or driving
aid doesn't make it false. It reports control, not time: a pause is
`session.paused`, and pausing alone doesn't change it.

- A sender that can tell SHOULD declare the boolean channel on its primary
  object and carry it in **every** motion frame.
- A sender that can detect only some of these cases reports false for those
  it can detect.
- While it's false, the sender MUST keep sending as it does while paused,
  with the primary object present. With no live object to report, it carries
  the last pose, or the identity quaternion and zero position, with
  `noDynamics`.
- Events that come with the loss of control, such as the impact that
  destroys the object, are still sent.
- While it's false, receivers SHOULD bring motion actuators to rest and
  stop continuous effects (`haptics.*`, control shake) as for a pause, and
  SHOULD still render events. Devices that apply force follow
  implementation-udp.md § Force outputs. On regaining control they SHOULD
  return to the live values without a step.
- While paused or not in control, receivers SHOULD ease from the last live
  values. The pose and dynamics that arrive during a rest are not targets,
  and nothing is derived across it.
- An undeclared `session.inControl` means the sender does not report it,
  never "not in control".

## C-12 Gravity

Gravity is a vector **g** in the world frame (C-1), m/s², pointing the way
gravity pulls (toward the attracting mass). Each object has one
**effective gravity** per motion frame, resolved in this order:

1. `MotionObject.localGravity.vector`, when selected in that frame;
2. otherwise `Environment.gravityVector`, when selected;
3. otherwise (0, −`Environment.gravity`, 0).

A zero vector is a real value (weightless), never "not provided"; absence
is always the `Void` default of the union.

Dynamics are defined against the effective gravity:

- `kinematics.acceleration` is coordinate acceleration **a**, gravity
  excluded.
- `bodyDynamics.specificForce` is **f** = q⁻¹ · (**a** − **g**), what an
  accelerometer at the reference point reads. At rest under default
  gravity it is (0, +`gravity`, 0) in the body frame of a level object.
- Receivers convert between the two with **a** = q · **f** + **g**, and
  remove the gravity reaction from specific force with
  q⁻¹ · **a** = **f** + q⁻¹ · **g**.

Senders:

- `Environment.gravity` is always the magnitude of the session gravity,
  also when `gravityVector` is set (|`gravityVector`|), so a receiver that
  reads only the scalar still has the right value.
- A sender whose session gravity does not point along world −Y sets
  `Environment.gravityVector`. Discovery is re-sent when it changes (as
  for any environment change), so it suits values that change rarely.
- A sender whose gravity varies by object position or changes faster than
  discovery re-sends (planet surfaces, rotating habitats, multi-body
  scenes) sets `localGravity.vector` on the
  affected objects. The field describes its own frame only: a sender
  using it carries it in **every** motion frame for that object, so a
  receiver that joins mid-session sees it on the first frame.
- A sender reporting `bodyDynamics` computes specific force against the
  same effective gravity it declares.

Receivers:

- Resolve the effective gravity per object and frame as above. A
  receiver that does not read `localGravity` or `gravityVector` falls
  back to the scalar along world −Y.
- Receivers that present acceleration in multiples of g choose their own
  reference (standard gravity 9.80665 m/s² or the effective magnitude);
  the wire stays in m/s² (C-3).

Vessel-fixed gravity:

Some objects carry their own "down": a spacecraft with artificial gravity
pulls the occupant toward the cabin floor whatever the vessel's attitude
in the world. This is `localGravity`, and because it turns with the
object it cannot be carried by `Environment.gravityVector`.

- The sender sets `localGravity.vector` = q · (0, −`g`, 0) in **every**
  motion frame, where `g` is the cabin gravity magnitude and q the
  object's orientation, and computes `bodyDynamics` against it (above).
- Steady flight is then the same in every attitude, inverted included:
  coordinate acceleration **a** is zero and specific force is
  (0, +`g`, 0). A maneuver shows as the difference from that baseline.
- `Environment` describes the world, not the cabin. A sender whose world
  has no gravity (vacuum) declares `gravity` 0, and does not repeat the
  cabin value there: a receiver that applies the scalar along world −Y
  would remove it from the wrong direction (inverted, it would find twice
  the support force).
- A receiver that reads only the scalar cannot interpret such a sender: it
  sees the constant support force as a sustained acceleration. Receivers
  that implement C-12 resolve `localGravity` per frame. One that does not
  SHOULD NOT drive actuators from an object whose `localGravity` differs
  from the effective environment gravity, since it cannot tell the
  support force from a maneuver. Senders that never set `localGravity`,
  or set it equal to the environment's, are unaffected.
- For such an object, receivers SHOULD take cues from specific force with
  the effective gravity removed, and from angular rates: its static
  orientation says nothing about what the occupant feels, so an object
  steady upside down in the world is not a command to invert the
  platform.

## C-13 Control forces

Force feedback telemetry describes the forces on the cockpit controls. It
is read-only like all telemetry: the receiver decides what to send to its
device. Channel names are in CHANNELS.md § Control loading and force
feedback.

**Position.** The control's position is its `ctrl.*` input (C-5): +1 is full
aft stick, full right stick or full right pedal. A sender that declares
`ffb.<axis>.*` channels reports that input as the player's device gives it
after calibration, so that it compares directly with `center`: with no trim
added, and before any response curve or dead zone the game applies.

**Sign.** A force or torque is what the vehicle applies to the control,
positive when it pushes toward positive position. A stick held aft of its
center therefore reports a negative pitch force. This is the opposite sign
to a flight-test "pull force", which is what the pilot applies.

**Magnitude.** Linear controls report newtons at the grip or pedal. A
steering wheel reports `Nm` about its column.

**Spring model.** A sender that models control loading reports three terms
per axis, and the total at any position is:

    force = bias − stiffness × (position − center)

- `center` is the position at which the receiver centers its spring. It
  counts trim exactly once: when the game adds trim to the input itself,
  `center` leaves trim out. On a vehicle whose autopilot moves the
  controls, `center` follows the autopilot; on one whose controls stay put
  (an independent side stick), it does not.
- `stiffness` is in newtons per unit of position, positive for a restoring
  force.
- `bias` is every steady force that does not depend on position (g-load,
  weight, asymmetric thrust), however many causes the game models.

Vibration is in none of the three. Shake on the control itself is
`ffb.<axis>.shake.*`, in newtons; effects felt elsewhere are `haptics.*`.

A sender that knows only the total reports `force`. A receiver renders
either the spring model or `force`, never both, and prefers the spring
model: the device then closes the centering loop at its own rate. A
receiver that cannot render negative stiffness safely treats it as zero.

**Ownership.** While `ffb.<axis>.gameDriven` is true the game is driving a
device on that axis, and receivers MUST NOT send control forces to it.
Haptic effects on separate hardware are not affected. When a sender does
not declare the channel, ownership is unknown, and a receiver drives the
axis only when the user has chosen to.
