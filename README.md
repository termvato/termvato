<p align="center"><img src="img/banner.jpg" alt="MRV jump, chronophotograph" width="100%"></p>

# Vakhtang (Vato) Inasaridze

Mechanical engineer. I build robots myself and then measure what broke.
BEng Mechanical Engineering, University of Warwick, First Class (2026).

[vatolabs.com](https://vatolabs.com) · [LinkedIn](https://www.linkedin.com/in/vakhtang-inasaridze) · [VatoLabs](https://github.com/VatoLabs)

## Current work: a calibrated digital twin of the SO-101 arm

<p align="center"><img src="img/so101_twin.jpg" alt="SO-101 arm, real and simulated" width="100%"></p>

Stock MuJoCo models of the SO-101 use servo gains far from what the STS3215 servos actually run, so a policy that works in
simulation drifts on the real arm. I identify the servo control loop of each joint and fit a twin to one real arm.

- On held-out data the twin removed 86% of the stock model's error (blind, pre-registered).
- A path-tracking policy trained only in the twin tracked 20 fast paths on the real arm with 7.2 mm median tip error,
  against 29 mm for the stock model. One arm, one session, not yet replicated.
- The servo model was independently replicated offline on 10 public datasets ([Menagerie #368](https://github.com/google-deepmind/mujoco_menagerie/issues/368)).

Report: [vatolabs.com/sysid-report](https://vatolabs.com/sysid-report) · Code: [so101-arm-twin](https://github.com/VatoLabs/so101-arm-twin), [so101-doctor](https://github.com/VatoLabs/so101-doctor), [STS3215_profile](https://github.com/VatoLabs/STS3215_profile)

**Upstream:** [Rhoban/bam #29](https://github.com/Rhoban/bam/pull/29) (merged Dec 2026) adds a model of the STS3215 firmware
acceleration profile (registers 41, 85 and 86) to BAM. The register limit was first reported by T-K-233 in #20.

<p align="center"><img src="img/bam_accel_profile.png" alt="43 degree step on a load: real servo vs stock Menagerie vs BAM vs BAM with firmware profile" width="70%"></p>

## Hackathons

<table>
<tr>
<td align="center" valign="middle" width="34%"><img src="img/rocky_robotics.png" alt="R2 Rocky Robotics"></td>
<td><b>1st place</b>, Physical AI Hack London, 17 Oct 2026<br>
<b>R² Rocky Robotics</b>: retrofit autonomy for quarry haul trucks. Team of 4. My part: business case, quarry simulator built from a drone scan, voice radio for fleet commands, 3D operations view, branding.<br>
<a href="https://github.com/desmondzee/mining">desmondzee/mining</a></td>
</tr>
<tr>
<td align="center" valign="middle"><img src="img/orchestra.png" alt="Orchestra architecture"></td>
<td><b>Winner, Hugging Face Desk Hero track</b>, HackLab #2 Berlin, 21-22 Nov 2026<br>
<b>Orchestra</b>: a skill is built once for one SO-101 arm, then deployed across every arm plugged in, with live re-planning when an arm joins, a grasp misses or an arm drops out.<br>
<a href="https://github.com/termvato/HFTeamA">HFTeamA</a></td>
</tr>
<tr>
<td align="center" valign="middle"><img src="img/dave.jpg" alt="DAVE part detection on the real cell cameras"></td>
<td><b>2nd in simulation, 3rd on the real arm, judges' award for best technology</b>, Reality Check (AI Engine), London, 28-29 Nov 2026<br>
<b>DAVE</b>: a UR12e places bolts, nuts and washers from a text instruction. The policy rebuilds the scene in a copy of the simulator, plans there, and checks every reading on the real arm against the plan. I designed the architecture and wrote about 90% of the code.<br>
<a href="https://github.com/termvato/DAVE">DAVE</a> · <a href="https://github.com/termvato/dave-policy">dave-policy</a></td>
</tr>
</table>

## MRV: Monopedal Reconnaissance Vehicle (dissertation)

<p align="center">
<img src="img/mrv_robot.jpg" alt="MRV" height="260">
<img src="img/mrv_jump.jpg" alt="MRV jump test" height="260">
</p>

A 360 g jumping robot stabilised by two reaction wheels. I built it alone in 24 weeks: mechanism, 4-layer PCB and firmware
(Teensy 4.0, C++, gains derived in MATLAB). Mean jump 41.1 ± 1.2 cm against a theoretical maximum of 60.6 cm. Jump
reliability of 57% was traced to cam asymmetry in the release mechanism and leg bending.
[termvato/MRV](https://github.com/termvato/MRV) (MIT)

## Other builds

<table>
<tr>
<td align="center" valign="middle" width="40%"><img src="img/pendulum.jpg" alt="Reaction-wheel pendulum recovery"></td>
<td><a href="https://github.com/termvato/isaac-ros-pendulum"><b>isaac-ros-pendulum</b></a><br>
Reaction-wheel inverted pendulum in Isaac Sim, balanced by an LQR controller running as a separate ROS 2 node. The design is speed-limited: a quarter of the torque costs only 1° of recoverable lean.</td>
</tr>
<tr>
<td align="center" valign="middle"><img src="img/room_change.jpg" alt="Room change detection"></td>
<td><a href="https://github.com/termvato/Humanoid-Spatial-Challenge"><b>Humanoid-Spatial-Challenge</b></a><br>
Two phone videos of the same room, before and after. Builds one 3D model from both and finds what was moved, added or removed.</td>
</tr>
<tr>
<td align="center" valign="middle"><img src="img/phone_to_panda.jpg" alt="Phone recording to simulated Panda"></td>
<td><a href="https://github.com/termvato/Humanoid-Learning-Challenge"><b>Humanoid-Learning-Challenge</b></a><br>
An iPhone recording of my hand moving a jug becomes robot demonstrations for a Panda in LIBERO, used to train ACT and SmolVLA policies.</td>
</tr>
<tr>
<td align="center" valign="middle"><img src="img/piano.jpg" alt="Solenoid bank behind the piano strings"></td>
<td><a href="https://github.com/termvato/PianoPlayer"><b>PianoPlayer</b></a><br>
88 solenoids fitted into a Yamaha C-113 upright, up to 44 keys at once, about 70 hours. The electronics and firmware are Ben Switzer's open design (MIT); my work is the physical integration.</td>
</tr>
</table>
