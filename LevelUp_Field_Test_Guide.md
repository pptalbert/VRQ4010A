# Level Up autonomous field test v1

This project adapts the supplied CatapultAuton route to the A1.1 manual program and the team's confirmed mechanism behavior. It is a first physical-test version. Import into VEXcode IQ, compile and test on the actual robot. Software structure and an idealized motion model have been checked. VEXcode compilation, actual field geometry, scoring accuracy and real run duration remain unverified.

## Opening the project

Open `LevelUp_Autonomous_FieldTest_v1.iqblocks` in VEXcode IQ for a second-generation Brain. Select an unused download slot. The project opens with `Test_Mode = 1` in its main When Started stack. Route and mechanism functions are editable Blocks. Small embedded Python blocks display status text and stop the project, following the mixed Blocks/Python format already present in the manual project.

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

1. Keep the catapult empty when launching the project. Startup runs the working shooting/pullback sequence to reset it.
2. Startup opens the claw, retracts the blocker and calibrates the inertial sensor. Keep the robot stationary during calibration.
3. Wait for a green Touch LED and the READY message. Place the robot in its selected starting pose. For a route run, the catapult faces into the field and the claw faces the starting wall.
4. Load the lowered catapult for modes 0 or 4. For mode 3, place the bag in the open claw. Modes 1 and 2 use an empty robot.
5. Release the Brain Check button if held, then press it to begin. The match timer starts at this press. A blue Touch LED indicates the run has started.

The project records the inertial rotation at the Check press. This permits placement after calibration while maintaining a defined route heading reference.

## Test modes

Change the first `set Test_Mode` block and download again.

| Mode | Action | What to observe |
| --- | --- | --- |
| 1, default | Drive 360 motor degrees toward the claw at up to 30% | Direction, straightness, actual distance and timeout behavior |
| 2 | Turn 90 degrees to the right, pause, return | Turn direction, angle, overshoot and return accuracy |
| 3 | Close claw, transfer a bag, reverse gently to the stopper, shoot and reset | Start near the scoring position with a bag in the claw. Set Shot_Level to 3 or 4 before download |
| 4 | First L4 route segment and preloaded shot | Start pose, reverse approach, guide engagement and scoring |
| 0 | Entire adapted route, then repeated loading cycles | Test individual movements and mechanism actions first |

Use the Brain's project stop control if a movement is wrong. A timeout ends the project with a red LED and a DRIVE TIMEOUT, TURN TIMEOUT or MECHANISM TIMEOUT message. Green COMPLETE indicates a completed test or routine. TIME LIMIT indicates the run limit was reached.

## Route assumptions requiring field confirmation

The original program's numeric route parameters are retained as tuning seeds. Three explicit interpretations were needed to adapt them to the new starting pose and drive convention.

1. `Start_Heading = 185` assigns the new catapult-inward starting pose to the template's first turn target. That first turn therefore becomes effectively zero. The template's other absolute turn targets retain their original numbers.
2. `Route_Distance_Sign = -1` reverses the template's driving distances. This makes the positive template distances before shooting become rearward travel with the actual robot's claw-forward convention. This mapping is inferred from the supplied route and must be checked at mode 4 and each subsequent pickup.
3. The `Angle` input of `drive_turn` is now a relative heading offset measured from entry to that movement. Zero holds the current heading. This resolves the template's repeated commands to drive at absolute zero immediately after substantial turns. Nonzero offsets are retained as provisional steering values. Verify them individually, especially the -70-degree L4 approach.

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

The Brain timer resets once at the start signal. Each operation uses its own elapsed-time deadline without resetting that match timer. Every movement and mechanism wait checks the run limit. Motors are stopped and the project ends after 59.5 seconds, reserving a nominal 0.5-second margin for stopping. Physical stopping time must be checked.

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

Mode 1 uses a fixed 360 motor degrees to measure the physical distance per motor revolution. It does not apply Distance_Scale. Once measured, convert a desired route distance using `motor degrees = desired distance / measured distance for 360 degrees × 360`. Adjust individual route values for geometry. A shared scale alone cannot correct an incorrect heading or pickup location.

## First tuning session

On Tuesday, December 8, record the following.

- Mode 1 direction and measured travel distance for 360 motor degrees, repeated three times.
- Mode 2 direction and final angle after the right turn and return. If rotation runs away, stop and check the inertial sign and motor configuration before increasing timeout or gain.
- Mode 3 results at L3 and L4, including transfer completion, guide contact, shot accuracy and reset.
- Mode 4 start placement and first L4 shot. Record any needed distance or heading changes.
- Short videos showing the whole robot and nearby field elements for any failed step.

Then tune each route segment in order. Tune the full run and loader timing after individual segments repeat reliably. The December 10 target depends on the December 8 test results and a successful VEXcode import/download.

## Validation performed

The project JSON and Blockly XML parse successfully. Block identities are unique, procedure calls resolve with matching arguments, variable references resolve, and embedded Python snippets pass syntax checks. Hardware mapping and drive reversal settings match the manual program. There is one match-timer reset and no controller handlers.

An interpreter exercised the generated Blocks with an idealized drive model. Forward/reverse travel, relative heading changes, turns across angle boundaries, stopped-drive timeouts, mechanism timeouts, deadline interruption during shooting, L3/L4 blocker restoration, and complete-route control flow passed. These checks establish software behavior under the modeled inputs. Actual VEXcode compilation, wheel slip, obstacles, guide engagement, bag possession and scoring require physical validation.

## References

The official Level Up v2.2 Skills section specifies the one-minute run, red-side start and Brain-button start. Use Figure RSC3-1 for the Skills field arrangement. https://manuals.vex.com/iq/level-up/v2.2/skills/

VEX IQ Python documentation describes the project-stop method used by the status/stop blocks. https://api.vex.com/iq2/home/python/Logic/Controls.html
