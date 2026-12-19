# Independent Review: VEX IQ Level Up Autonomous Program

Attach the actual source files alongside this brief so the reviewer can verify the implementation rather than relying on the documentation’s claims.

## Your task

Independently review our VEX IQ autonomous testing program and its English and Chinese documentation.

Check whether the generated program:

- Correctly adapts the original autonomous route to our actual robot.
- Preserves the mechanism behavior that already works in manual control.
- Implements reliable motion control, timeouts, and runtime limits.
- Can be imported, compiled, and executed in VEXcode IQ.
- Matches the procedures and claims in the accompanying Markdown guides.

Treat the generated code and documentation as **unverified deliverables**. Distinguish confirmed facts, inferred assumptions, static code findings, simulated results, and matters requiring physical testing.

## 1. Project context and goals

We are adapting existing autonomous code for our robot competing in **VEX IQ Level Up**.

The approach is to combine:

1. An existing autonomous route from **CatapultAuton**.
2. Hardware configuration and working mechanism actions from the **A1.1 manual-control program**.
3. Our confirmed physical configuration and intended starting orientation.

The immediate goal is a staged testing program that allows individual movements and mechanisms to be checked before running the complete route.

The eventual goal is to:

- Score a preloaded bag at L4.
- Collect and score additional bags at L4.
- Switch to L3 and score additional bags.
- Repeatedly collect bags from the red Load Zone and score while time permits.
- Stop within the one-minute Skills run.

Initial physical testing was planned for **December 8, 2026**, with a target of a working routine by **December 10**, subject to test results.

## 2. Resources to review

| Resource | Role |
| --- | --- |
| `CatapultAuton.iqblocks` | Original autonomous route and numerical route parameters. Compare versions rather than assuming they are identical. |
| `A1.1.iqblocks` | Manual program containing the robot’s hardware configuration and working mechanism actions. Establish which revision was used to generate the autonomous project. | `LevelUp_Autonomous_FieldTest_v1.iqblocks` | Generated autonomous testing program to audit. |
| `LevelUp_Field_Test_Guide.md` | English testing guide and description of implementation choices. |
| `LevelUp_Field_Test_Guide_zh.md` | Chinese translation; verify technical equivalence with the English guide. |
| `A1.1-annotated.md`, if supplied | Explanatory aid for the manual program; the actual program remains authoritative. |

Official references cited by the guide:

- [Level Up v2.2 Skills rules](https://manuals.vex.com/iq/level-up/v2.2/skills/)
- [VEX IQ Python Controls documentation](https://api.vex.com/iq2/home/python/Logic/Controls.html)

Verify the applicable rules and API behavior directly. If a required source file is missing, identify the resulting limitation.

## 3. Confirmed robot behavior and team intent

The team reported that the mechanisms work in manual control.

- The **claw defines the front** of the robot.
- The **catapult is at the rear**.
- The intended route start has the **catapult facing into the field**, carrying the preload, and the claw facing the starting wall.
- The claw **closes when its cylinder extends**.
- A physical stopper controls the reverse approach distance at L3.
- A loading arrangement is expected to provide additional bags for repeated cycles until time runs out.

The exact loader arrangement and repeatability still require physical confirmation.

### Hardware mapping recorded in the generated guide

Check this against the actual source files, including any differences between device configuration and embedded Python declarations.

| Component | Port(s) | Recorded configuration |
| --- | --- | --- |
| Left drive motors | 3, 2 | Both reversed |
| Right drive motors | 9, 8 | Neither reversed |
| Left differential motor | 6 | Reversed |
| Right differential motor | 7 | Not reversed |
| Pneumatics | 10 | Both cylinder reversal settings normal |
| Touch LED | 1 | Status indicator |
| Inertial sensor | Brain built-in | Calibrated before start |

Recorded cylinder behavior:

- Cylinder 1: extend = close claw; retract = open claw.
- Cylinder 2: extend = L4; retract = L3.

## 4. Important adaptation assumptions

These are provisional interpretations, **not verified field geometry**.

### Starting heading

`Start_Heading = 185`

The new starting orientation is assigned the template’s first turn target of 185 degrees. This makes the first turn approximately zero while retaining the other original absolute turn targets.

Check whether this heading transformation is internally consistent throughout the route.

### Distance direction

`Route_Distance_Sign = -1`

The template’s travel distances are reversed to match a robot whose positive direction is toward the claw and whose scoring approach is toward the rear catapult.

Check every segment. A global sign reversal may not correctly adapt all pickups and scoring approaches.

### Meaning of the driving angle

The generated version interprets `drive_turn`’s `Angle` input as a **relative heading offset from the beginning of that movement**.

- `Angle = 0`: maintain the entry heading.
- Nonzero values: steer toward an offset heading.

This differs from an absolute-heading interpretation. It was introduced because the template repeatedly commanded zero after substantial turns.

Review whether this interpretation preserves the route’s intent, particularly the **−70-degree L4 approach**.

### Mechanical alignment

Before shooting, the program adds a short reverse alignment movement:

- Speed: 15%.
- L3 duration: 0.35 seconds.
- L4 duration: 0.35 seconds.

The robot is assumed to already be close to the appropriate guide or stopper. No configured contact sensor confirms engagement.

### Bag handling

There is no configured bag sensor.

- Possession is assumed after closing the claw.
- The loader must place bags consistently.
- A 0.6-second pause precedes claw closure at the loading pickup.
- Transfer is assumed to complete before return travel.

Wheel diameter, gearing, robot dimensions, pickup coordinates, guide positions, and real traction remain unverified.

## 5. Intended startup and test workflow

The guide describes this startup sequence:

1. Start with an empty catapult.
2. Execute the working shooting/pullback sequence to reset the mechanism.
3. Open the claw, retract the blocker, and calibrate the inertial sensor.
4. Wait for green LED / `READY`.
5. Place the robot in its intended starting pose.
6. Load the catapult for modes 0 and 4, or put a bag in the claw for mode 3.
7. Release the Brain Check button if held, then press it to begin.
8. Record the inertial reference and start the match timer at that press.

Check the actual ordering, button handling, and whether startup actions can interfere with calibration or loading.

### Test modes

| Mode | Intended action |
| --- | --- |
| 1 — default | Drive toward the claw for 360 motor degrees, at up to 30% speed. |
| 2 | Turn right 90 degrees, pause, then return. |
| 3 | Close claw, transfer bag, reverse to stopper, shoot, and reset. Test separately at L3 and L4. |
| 4 | Execute the first L4 approach and preload shot. |
| 0 | Execute the complete route followed by repeated loading cycles. |

Mode 1 deliberately bypasses `Distance_Scale` so that actual travel per motor revolution can be measured.

## 6. Intended full-route sequence

| Routine | Intended purpose |
| --- | --- |
| `bag_L4_1` | Approach L4 and shoot the preload. |
| `bag_L4_2` | Pick up, transfer, and score the first additional L4 bag. |
| `bag_L4_3` | Pick up, transfer, and score the second additional L4 bag. |
| `bag_1_new` | Switch to L3, collect, and score. |
| `bag_2_new` | Collect and score another bag at L3. |
| `bag_load_1_new` | Collect from the red Load Zone, transfer, score at L3, and repeat when time permits. |

Transfer is intended to preserve the working manual **R Down** sequence. During transfer, the blocker temporarily extends, then returns to the selected shot level.

Shooting is intended to preserve the working manual **L Up** sequence.

Verify motor directions, timing, stopping behavior, pneumatic sequencing, and whether either action depends on a particular initial mechanism position.

## 7. Claimed control and timing behavior

The guide describes the following; verify each claim against the code.

- One match-timer reset at the start signal.
- Per-operation timeouts without resetting the match timer.
- Runtime checks during all movements and mechanism waits.
- A 59.5-second cutoff, leaving a nominal 0.5-second stopping margin.
- Drive and turn proportional control with a 20 ms loop.
- Five consecutive settled samples before movement completion.
- Drive completion checks both distance and heading.
- Turning uses shortest-angle error.
- Bounded motor commands.
- Mechanism completion uses the average absolute speed of both differential motors, requiring three consecutive low-speed samples.
- Timeouts terminate the project and indicate an error.

Low motor speed can also indicate a jam; it does not prove successful completion.

### Loading-cycle time budget

- Initial budget: 10 seconds.
- Subsequent budget: previous completed cycle duration + 1 second.
- Minimum budget: 5 seconds.
- A new cycle begins only if sufficient time remains.
- The global limit may interrupt an unexpectedly long cycle.

Check that the final stop works even during blocking motor commands, waits, or embedded Python execution.

### Initial tuning values

| Parameter | Value |
| --- | --- |
| `Run_Limit` | 59.5 s |
| `Start_Heading` | 185° |
| `Route_Distance_Sign` | −1 |
| `Distance_Scale` | 1 |
| `Gyro_Sign` | 1 |
| `Drive_Kp` | 0.5 |
| `Heading_Kp` | 0.5 |
| `Turn_Kp` | 0.5 |
| `Drive_Tolerance` | 5 motor degrees |
| `Turn_Tolerance` | 2° |
| `Align_Speed` | 15% |
| `L4_Align_Seconds` | 0.35 s |
| `L3_Align_Seconds` | 0.35 s |
| `Load_Wait_Seconds` | 0.6 s |
| `Cycle_Budget` | Initially 10 s |
| `Shot_Level` | Initially 4 |

## 8. Previously reported validation and its limits

The guide reports:

- Successful JSON and Blockly XML parsing.
- Unique block identifiers.
- Matching procedure definitions and calls.
- Resolved variable references.
- Syntax checks for embedded Python snippets.
- Hardware configuration checks.
- An interpreter using an idealized drive model.
- Simulated checks covering direction, heading changes, angle wraparound, timeouts, runtime interruption, blocker restoration, and complete-route control flow.

**These are reported checks, not independent proof.** If the validation scripts and outputs are unavailable, label them as unverified claims.

Actual VEXcode import/compilation, physical motion, mechanism reliability, guide engagement, possession, scoring, and total duration remain to be verified.

## 9. Requested review output

Please provide:

1. **Verdict:** Is the project suitable for staged physical testing? Identify any blocking defects.
2. **Source comparison:** Which original behaviors were preserved, changed, or omitted?
3. **Findings table:** Severity, exact function/block, evidence, consequence, and proposed correction.
4. **Route assessment:** Which heading and distance assumptions are justified, inconsistent, or unresolved?
5. **Timing assessment:** Can any action bypass timeout or runtime enforcement?
6. **Documentation assessment:** Identify discrepancies between code, English guide, and Chinese translation.
7. **Minimal corrections:** Prioritize specific fixes over an unnecessary rewrite.
8. **Physical test checklist:** Explain how to resolve the remaining uncertainties in stages.

Do not claim successful VEXcode compilation or physical validation unless you actually perform it. Clearly state what you inspected, what you tested, and what remains unknown.
