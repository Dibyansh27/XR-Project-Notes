# XR research & Unity game projects

Project notes by [Dibyansh Garg](https://github.com/Dibyansh27). This collection documents the interaction design and implementation of a VR research environment and two Unity game studies. It contains selected development screenshots and design notes. The lab project, third-party Unity assets and game builds remain outside this repository.

## Virtual office · IIT Roorkee

During my summer research internship at the Built Environment Laboratory, I built a Unity 6 and OpenXR office to study how lighting and adjustable blinds affect visual comfort, attention and task performance.

[Read the kinetic facades chapter of my IIT Roorkee internship report (PDF, page 10)](https://dibyansh-garg.vercel.app/docs/iit-roorkee-report.pdf#page=10)

![The desk, monitor and adjustable blinds in the Unity editor](office.jpg)

The design held the combined illuminance target at 600 lux and varied the balance between daylight and electric light. These are **scene targets**. The simulation sampled the actual light at two different positions, one over the desk and one near the eyes.

| Scene | Daylight (lux) | Electric light (lux) |
|---|---:|---:|
| 1 | 0 | 600 |
| 2 | 100 | 500 |
| 3 | 200 | 400 |
| 4 | 300 | 300 |
| 5 | 400 | 200 |
| 6 | 500 | 100 |
| 7 | 600 | 0 |

A virtual screen let participants work through Inquisit tasks while wearing a VIVE Focus 3. I mapped the host display onto the monitor in the scene. This kept the task visible in VR while Inquisit handled the trials and scoring. Session and scene identifiers connected the exported task data with gaze, pupil and lighting measurements. No participant data is included.

![The host display mapped onto the virtual monitor during development](monitor.jpg)

The [ET5 recorder](https://github.com/Dibyansh27/ET5-Research-Recorder) is a separate desktop eye-tracking project.

## Living Dead

A four-person Unity project exploring navigation and feedback in a 3D survival game. In normal and zombie modes, characters move between patrol and pursuit. The scene and UI coordinate level changes, pickups, a minimap, timed objectives and end states.

Our coursework builds on the existing [Living Dead game by Ayush Gangwar](https://aayush21.itch.io/living-dead). The team project is presented here as a study of the game systems. Original game materials belong to their respective creators.

## AR Balloon Shooter

My [AR Balloon Sequence game](https://github.com/Dibyansh27/AR-Balloon-Sequence) gives players 60 seconds to pop balloons from 1 to 10 in order. Ten different numbered models rise from 20 possible positions. Each disappears after ten seconds, and only the next correct number advances the sequence. The separate Unity repository includes the scene, C# scripts, assets and credits.

The main design trade-off was between following moving balloons and looking for a specific number. Random placement and short lifetimes encourage players to scan the room before tapping.

