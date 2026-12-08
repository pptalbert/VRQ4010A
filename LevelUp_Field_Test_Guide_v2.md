# Level Up autonomous field test v2

This project adapts the supplied CatapultAuton route to the A1.1 manual program and the team's confirmed mechanism behavior. It is a first physical-test version. Import into VEXcode IQ, compile and test on the actual robot. Software structure and an idealized motion model have been checked. VEXcode compilation, actual field geometry, scoring accuracy and real run duration remain unverified.

## Opening the project

Open `LevelUp_Autonomous_FieldTest_v2.iqblocks` in VEXcode IQ for a second-generation Brain. Select an unused download slot. The project opens with `Test_Mode = 1` in its main When Started stack. Route and mechanism functions are editable Blocks. Small embedded Python blocks display status text, following the mixed Blocks/Python format already present in the manual project. Terminal states stop the motors and compressor and enter a waiting loop that retains the screen and LED. Exit using the Brain Stop control.

## Changes from v1

- `bag_2_new` and `bag_load_1_new` use fixed pickup and scoring headings through `drive_absolute`. Each cycle returns to the same target, eliminating the programmed accumulation of -10 degrees per cycle.
- All L3 route shots share `L3_Score_Heading`, including the final turn in `bag_1_new`. The initial score target is 300 degrees, and both pickup targets are 310 degrees. These values are field-tuning seeds derived from the template's L3 approach.
- Startup stops every motor and the compressor, waits `Calibration_Settle_Seconds` and then calibrates. Pumping resumes afterward for mechanism and claw tests.
- Modes 1 and 2 skip the catapult reset and all cylinder commands, and keep the compressor off. Mode 5 also skips the catapult reset and moves only cylinder 1 after Check.
- Claw polarity is centralized in `claw_close` and `claw_open`. `Claw_Close_Extends = 1` follows the team's explicit extend-to-close statement. Mode 5 provides an isolated physical check. The active manual macro uses the opposite cylinder sequence with inconsistent state labels, so successful transfer still needs physical verification.
- Terminal diagnostics stop motion before updating the display. A permanent stopped loop keeps the message visible until the operator uses Brain Stop. There is no automatic return to the route.
- `Blocker_Settle_Seconds` exposes the provisional 0.15-second delay as a visible setting.

## Hardware mapping

| Component | Ports | Reversal settings |
| --- | --- | --- |
| Left drive group | 3, 2 | Both reversed, matching the working Python declarations |
| Right drive group | 9, 8 | Both normal, matching the working Python declarations |
| Left differential | 6 | Reversed, matching the manual Devices configuration |
| Right differential | 7 | Normal, matching the manual Devices configuration |
| Pneumatics | 10 | Both cylinder reversal settings normal |
| Touch LED | 1 | Status indicator |
| Inertial | Brain built-in | Calibrated before the start signal |

Cylinder 1 extends to close the claw and retracts to open it. Cylinder 2 extends for L4 and retracts for L3. The claw defines the front of the robot. Positive distance in `drive_turn` moves toward the claw. A negative distance moves toward the rear catapult.

## Startup

For Modes 1 and 2, launch with an empty robot. These tests skip catapult and cylinder initialization. All motors and the compressor stop, the robot settles for 0.5 seconds, and the inertial sensor calibrates. The pump remains off. Wait for the green READY indicator and then press Check.

For Mode 5, leave the claw empty. Startup stops all motors and the compressor, waits and calibrates, then enables the pump. The catapult and cylinders receive no movement command before Check. After Check, the test requests a closed claw for two seconds and an open claw for two seconds. Observe the physical motion. The screen labels express the intended states. If extension actually opens the claw, set `Claw_Close_Extends` to 0 and repeat. Stop the project with Brain Stop after reading COMPLETE.

For Modes 0, 3 and 4, use this sequence.

1. Keep the catapult empty when launching. Startup runs the shooting/pullback sequence to reset it, opens the claw using the configured polarity and retracts the blocker.
2. Startup stops all motors and the compressor, waits `Calibration_Settle_Seconds`, and calibrates. Keep the robot stationary during this stage.
3. The compressor resumes after calibration. Wait for the green Touch LED and READY message. Ensure sufficient pneumatic pressure before starting.
4. For Modes 0 and 4, place the robot in its field start pose, with the catapult facing inward and the claw toward the starting wall, then load the lowered catapult. For Mode 3, position it near the intended scoring stopper and put a bag in the open claw. Mode 3 retains its placed heading and performs a short reverse alignment.
5. Release Check if held, then press it to begin. The match timer starts at this press. A blue Touch LED indicates that execution has begun.

The project records inertial rotation at Check, establishing the route reference after placement. Calibration itself must be completed while stationary.

## Test modes

Change the first `set Test_Mode` block and download again.

| Mode | Action | What to observe |
| --- | --- | --- |
| 1, default | Drive 360 motor degrees toward the claw at up to 30% | Direction, straightness, actual distance and timeout behavior |
| 2 | Turn 90 degrees to the right, pause, return | Turn direction, angle, overshoot and return accuracy |
| 3 | Close claw, transfer a bag, reverse gently to the stopper, shoot and reset | Verify the physical claw direction in Mode 5 first. Start near the scoring position with a bag in the claw. Set Shot_Level to 3 or 4 before download |
| 4 | First L4 route segment and preloaded shot | Start pose, reverse approach, guide engagement and scoring |
| 0 | Entire adapted route, then repeated loading cycles | Test individual movements and mechanism actions first |
| 5 | Request closed claw for two seconds, then open for two seconds | Only cylinder 1 moves. Verify the intended labels match the physical claw positions |

Use the Brain's project stop control if a movement is wrong. On timeout, every motor and the compressor stop before the red LED and diagnostic appear. DRIVE TIMEOUT, TURN TIMEOUT, MECHANISM TIMEOUT and TIME LIMIT remain displayed in a terminal waiting loop. Green COMPLETE also stays displayed after stopping. Use Brain Stop to exit. The program does not resume after entering this state.

## Route assumptions requiring field confirmation

The original program's numeric route parameters are retained as tuning seeds. Three explicit interpretations were needed to adapt them to the new starting pose and drive convention.

1. `Start_Heading = 185` assigns the new catapult-inward starting pose to the template's first turn target. That first turn therefore becomes effectively zero. The template's other absolute turn targets retain their original numbers.
2. `Route_Distance_Sign = -1` reverses the template's driving distances. This makes the positive template distances before shooting become rearward travel with the actual robot's claw-forward convention. This mapping is inferred from the supplied route and must be checked at mode 4 and each subsequent pickup.
3. The `Angle` input of `drive_turn` remains a relative heading offset measured from entry. Zero holds the current heading. The L4 segments retain provisional relative steering values, including the -70-degree approach that needs individual testing.
4. The L3 field pickup and repeated loading routines now use `drive_absolute`. This function computes the correction needed to reach a fixed heading in the template frame. `L3_Score_Heading = 300`, `L3_Field_Pickup_Heading = 310` and `Load_Pickup_Heading = 310` are initial choices. The 300-degree reference comes from the template's final L3 turn. The pickup headings retain the initial +10-degree approach idea. The return heading is always the configured score heading. This removes cumulative command drift while leaving route geometry subject to field tuning.

These choices define a testable route candidate. The original files do not establish a verified geometric path for the confirmed start pose. Wheel diameter, gearing, robot dimensions, exact pickup positions and guide contact positions are still needed through measurements or testing.

Each shooting action adds a short reverse alignment step at the installed guide or stopper. Initial speed is 15%, with 0.35 seconds for each goal level. The robot must already be near the correct contact point. Contact is inferred from timed motion because the robot has no configured contact sensor. Tune this step to seat the guide gently and stop before shooting.

## Sequence

| Routine | Purpose |
| --- | --- |
| bag_L4_1 | Approach L4 with the preload and shoot |
| bag_L4_2 | First additional L4 pickup, transfer, approach and shot |
| bag_L4_3 | Second additional L4 pickup, transfer, approach and shot |
| bag_1_new | Switch blocker to L3, collect and score |
| bag_2_new | Collect and score the next bag at L3 |
| bag_load_1_new | Collect from the red Load Zone, transfer and score at L3, then repeat while time permits |

A 0.6-second loader settling pause occurs at the loading pickup before closing the claw. The loader should consistently place the next bag in the agreed position and orientation. There is no bag sensor, so successful possession is not electronically confirmed.

Transfer completes before the return drive. It uses the working R Down motor directions and timing, with explicit extend-to-close claw control. The blocker is temporarily extended during transfer, matching the active manual macro, then restored to the selected shot level. Shooting follows the working L Up motor sequence.

## Timing and movement control

The Brain timer resets once at the start signal. Each operation uses its own elapsed-time deadline without resetting that match timer. Every movement and mechanism wait checks the run limit. When a check observes more than 59.5 seconds, it stops every motor and the compressor and enters the terminal waiting state. Checks during waits occur about every 20 milliseconds. The nominal half-second margin accommodates stopping, but actual physical stopping time must be checked. Status display can remain active after the movement cutoff.

The loading loop initially budgets 10 seconds for a complete cycle. After a completed loading cycle, its observed duration plus one second becomes the next-cycle budget, with a five-second minimum. It starts another cycle only if that budget fits. Adjust the initial budget using measured robot performance. The run limit can interrupt any action if a cycle takes longer than expected.

Drive and turn use proportional feedback with a 20-millisecond loop and five consecutive settled samples. Drive checks both encoder distance and heading. Turn uses shortest-angle error. Speeds are bounded. The supplied I/D parameters had no effective derivative calculation and an incorrect integral update. This version exposes the active P gains directly. Further PID tuning can follow measured overshoot or steady-state error.

Mechanism completion checks average the absolute speed of both differential motors and require three low-speed samples. Every such wait has a timeout. Low motor speed can also indicate a jam, so observe the mechanism during initial tests.

## Adjustable values

| Setting | Initial value | Purpose |
| --- | --- | --- |
| Test_Mode | 1 | Select test or full route |
| Run_Limit | 59.5 seconds | Run cutoff measured from Check press |
| Start_Heading | 185 degrees | Template heading assigned to starting orientation |
| Route_Distance_Sign | -1 | Template-to-robot distance direction mapping |
| Distance_Scale | 1 | Multiplier for template route distances |
| Gyro_Sign | 1 | Maps inertial rotation to right-positive convention |
| Drive_Kp | 0.5 | Distance correction strength |
| Heading_Kp | 0.5 | Heading correction during driving |
| Turn_Kp | 0.5 | Turning correction strength |
| Drive_Tolerance | 5 motor degrees | Distance settling tolerance |
| Turn_Tolerance | 2 degrees | Heading settling tolerance |
| Align_Speed | 15% | Reverse approach to guide/stopper |
| L4_Align_Seconds | 0.35 seconds | L4 contact approach duration |
| L3_Align_Seconds | 0.35 seconds | L3 contact approach duration |
| Load_Wait_Seconds | 0.6 seconds | Pause at loading pickup before closing |
| Cycle_Budget | 10 seconds initially | Required remaining time for another load cycle |
| Shot_Level | 4 initially | Test mode 3 shot level. Full route changes it automatically |
| Claw_Close_Extends | 1 | 1 means extend closes, 0 means retract closes. Verify in Mode 5 |
| Calibration_Settle_Seconds | 0.5 seconds | Quiet interval with motors and compressor stopped before calibration |
| Blocker_Settle_Seconds | 0.15 seconds | Delay after selecting the L3/L4 blocker position |
| L3_Score_Heading | 300 degrees | Common fixed L3 scoring heading in the template frame |
| L3_Field_Pickup_Heading | 310 degrees | Fixed heading used for the bag_2_new pickup |
| Load_Pickup_Heading | 310 degrees | Fixed heading used for each loading-zone pickup |

Mode 1 uses a fixed 360 motor degrees to measure the physical distance per motor revolution. It does not apply Distance_Scale. Once measured, convert a desired route distance using `motor degrees = desired distance / measured distance for 360 degrees × 360`. Adjust individual route values for geometry. A shared scale alone cannot correct an incorrect heading or pickup location.

## First tuning session

On Tuesday, December 8, record the following.

- Mode 1 direction and measured travel distance for 360 motor degrees, repeated three times.
- Mode 2 direction and final angle after the right turn and return. If rotation runs away, stop and check the inertial sign and motor configuration before increasing timeout or gain.
- Mode 5 physical claw positions during CLOSE and OPEN. Confirm cylinder 1 polarity before transfer testing.
- Mode 3 results at L3 and L4, including transfer completion, guide contact, shot accuracy and reset.
- Readable retained status after a completed test and a controlled timeout. Use Brain Stop to exit.
- Mode 4 start placement and first L4 shot. Record any needed distance or heading changes.
- Short videos showing the whole robot and nearby field elements for any failed step.

Then tune each route segment in order. For the repeated loading path, measure actual heading at the scoring stopper after every cycle. Each cycle should return to the same heading and location. Fixed heading targets address commanded angular accumulation; wheel slip and positional error can still accumulate. Tune the full run and loader timing after individual segments repeat reliably. The December 10 target depends on the December 8 test results and a successful VEXcode import/download.

## Validation performed

The project JSON and Blockly XML parse successfully. All block identifiers are unique, variable references resolve, procedure calls have matching parameters and embedded Python snippets pass syntax checks. The project has one match-timer reset. Cylinder-1 commands are centralized in the polarity helpers.

An interpreter exercised the generated Blocks with an idealized drive model. Tests covered all six modes, each complete startup path, a quiet calibration interval with the pump off, lack of mechanism movement in Modes 1/2/5, both claw polarity settings, L3/L4 blocker restoration, movement timeouts, deadline interruption during a shot, and retention of the terminal status after motors and compressor stop.

The route regression executed 12 consecutive pickup/return cycles at scoring targets of 300, 5 and 355 degrees, starting with an imposed heading offset. Every return was within the configured 2-degree tolerance, without cumulative -10-degree drift. These are software-model results. The earlier v1 simulation had omitted the repeated-cycle heading requirement.

VEXcode import and compilation, physical actuator directions, pneumatic settling, real gyro calibration quality, actual route geometry, bag possession and scoring accuracy remain unverified on hardware. Mode 5 tests polarity. The complete transfer in Mode 3 must also match the mechanism's successful physical sequence. This release remains a field-test candidate.

## References

The official Level Up v2.2 Skills section specifies the one-minute run, red-side start and Brain-button start. Use Figure RSC3-1 for the Skills field arrangement. https://manuals.vex.com/iq/level-up/v2.2/skills/

VEX IQ inertial documentation describes calibration and rotation measurements. https://api.vex.com/iq2/home/python/Inertial.html
