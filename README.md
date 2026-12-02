# Awesome Open Robot Hardware

A curated guide to public robot designs, build documentation, actuators, electronics and demonstration devices. Each entry says which artifacts are available and which parts remain external.

**16 curated projects and resources.** Last source review: **2 December 2026**.

Look for **CAD or printable parts, a BOM, assembly instructions, wiring/electronics, firmware and calibration**. Projects differ in which of these they publish. A public SDK, simulation model or product assembly manual alone does not establish that a robot’s manufacturing design is open.

Software licenses and hardware-design licenses are listed separately where upstream distinguishes them. Publicly documented systems using purchased robot components are identified as integrations. Designs with noncommercial restrictions appear in a separate related section.

## Contents

- [Arms and bimanual platforms](#arms-and-bimanual-platforms)
- [Legged robots and actuators](#legged-robots-and-actuators)
- [Mobile platforms and electronics](#mobile-platforms-and-electronics)
- [Demonstration devices and hand interfaces](#demonstration-devices-and-hand-interfaces)
- [Related designs with noncommercial restrictions](#related-designs-with-noncommercial-restrictions)

## Arms and bimanual platforms

| Project and official guide | What it provides | Availability and conditions |
|---|---|---|
| [SO-ARM100 / SO-ARM101](https://github.com/TheRobotStudio/SO-ARM100) · [guide](https://github.com/TheRobotStudio/SO-ARM100/blob/main/README.md) | Printable leader/follower arm designs, assembly resources and optional mounts. | Design repository with linked build documentation; [Apache-2.0 repository license](https://github.com/TheRobotStudio/SO-ARM100/blob/main/LICENSE). Check the selected revision and purchased actuator/electronics requirements. |
| [OpenArm](https://github.com/enactic/openarm_hardware) · [guide](https://github.com/enactic/openarm_hardware/blob/main/README.md) | CAD, print files, BOM and assembly documentation for an arm ecosystem. | Hardware is [CERN-OHL-S-2.0](https://github.com/enactic/openarm_hardware/blob/main/LICENSE.txt); the [software index](https://github.com/enactic/openarm) lists separately licensed control, description and simulation packages. |
| [BCN3D Moveo](https://github.com/BCN3D/BCN3D-Moveo) · [guide](https://github.com/BCN3D/BCN3D-Moveo/blob/master/README.md) | Robot-arm CAD, STL, assembly manual, firmware and bill of materials. | The repository bundles design and build artifacts under its [MIT license](https://github.com/BCN3D/BCN3D-Moveo/blob/master/LICENSE). Inspect the historical design’s parts and controller requirements before building. |
| [ALOHA](https://github.com/tonyzhaozh/aloha) · [guide](https://github.com/tonyzhaozh/aloha/blob/main/README.md) | Bimanual leader/follower system with an official hardware assembly tutorial. | Public integration and assembly guide; robot arms, motors and other purchased parts remain separate products. [MIT software](https://github.com/tonyzhaozh/aloha/blob/main/LICENSE) does not imply that those components have open manufacturing designs. |
| [Mobile ALOHA](https://github.com/MarkFzp/mobile-aloha) · [guide](https://github.com/MarkFzp/mobile-aloha/blob/main/README.md) | Mobile bimanual platform with a hardware assembly tutorial and collection stack. | Public system build/integration documentation; commercially sourced robot components remain separate. [MIT software](https://github.com/MarkFzp/mobile-aloha/blob/main/LICENSE); verify mechanical document terms independently. |

## Legged robots and actuators

| Project and official guide | What it provides | Availability and conditions |
|---|---|---|
| [Berkeley Humanoid Lite](https://github.com/HybridRobotics/berkeley-humanoid-lite) · [guide](https://github.com/HybridRobotics/berkeley-humanoid-lite/blob/main/README.md) | Humanoid platform with released CAD/print files, BOM, assembly and software documentation. | The official README separates MIT code from CC BY-SA 4.0 assets and links the design releases. Use the appropriate version’s files and notices. |
| [Open Duck Mini](https://github.com/apirrone/Open_Duck_Mini) · [guide](https://github.com/apirrone/Open_Duck_Mini/blob/main/README.md) | Small biped platform with CAD links, BOM and assembly guide. | Public CAD/build resources and [Apache-2.0 repository license](https://github.com/apirrone/Open_Duck_Mini/blob/main/LICENSE). Check the external CAD document’s terms and the exact robot revision. |
| [Stanford Pupper](https://github.com/stanfordroboticsclub/StanfordQuadruped) · [guide](https://github.com/stanfordroboticsclub/StanfordQuadruped/blob/master/README.md) | Quadruped platform with linked parts, assembly and software guides. | Build documentation and [MIT software](https://github.com/stanfordroboticsclub/StanfordQuadruped/blob/master/LICENSE); check the design documents and individual component conditions separately. |
| [Open Dynamic Robot Initiative hardware](https://github.com/open-dynamic-robot-initiative/open_robot_actuator_hardware) · [guide](https://github.com/open-dynamic-robot-initiative/open_robot_actuator_hardware/blob/master/README.md) | Actuator modules, electronics, Solo quadruped designs, finger mechanisms and test stands. | Mechanical/electrical build resources with [BSD-3-Clause repository license](https://github.com/open-dynamic-robot-initiative/open_robot_actuator_hardware/blob/master/LICENSE). Select the actuator, electronics and robot revisions together. |

## Mobile platforms and electronics

| Project and official guide | What it provides | Availability and conditions |
|---|---|---|
| [OpenBot](https://github.com/ob-f/OpenBot) · [guide](https://github.com/ob-f/OpenBot/blob/master/README.md) | Smartphone-based wheeled robot designs with a linked build and software ecosystem. | Public platform resources and [MIT repository license](https://github.com/ob-f/OpenBot/blob/master/LICENSE); the smartphone and off-the-shelf electronics are separate components. |
| [Linorobot2 hardware](https://github.com/linorobot/linorobot2_hardware) · [guide](https://github.com/linorobot/linorobot2_hardware/blob/master/README.md) | Microcontroller firmware, wiring/pin configuration and calibration for mobile bases. | Primarily an electronics/firmware integration resource, rather than a complete chassis CAD release. [Apache-2.0 code](https://github.com/linorobot/linorobot2_hardware/blob/master/LICENSE); match the ROS distribution and board. |

## Demonstration devices and hand interfaces

| Project and official guide | What it provides | Availability and conditions |
|---|---|---|
| [GELLO mechanical](https://github.com/wuphilipp/gello_mechanical) · [guide](https://github.com/wuphilipp/gello_mechanical/blob/main/README.md) | Printable parts, BOM and assembly instructions for a leader-arm teleoperation device. | STL files are public; the inspected README says editable CAD is available by contacting the author. [MIT repository license](https://github.com/wuphilipp/gello_mechanical/blob/main/LICENSE); distinguish printable files from editable CAD availability. |
| [Universal Manipulation Interface](https://github.com/real-stanford/universal_manipulation_interface) · [guide](https://github.com/real-stanford/universal_manipulation_interface/blob/main/README.md) | Handheld gripper-based collection interface with a linked hardware build guide. | Public build and deployment documentation; [MIT code](https://github.com/real-stanford/universal_manipulation_interface/blob/main/LICENSE). Check fabrication/design-file terms in the hardware guide; cameras and robot deployment hardware are separate. |
| [DexUMI](https://github.com/real-stanford/DexUMI) · [guide](https://github.com/real-stanford/DexUMI/blob/main/README.md) | Wearable hand interface with CAD and assembly tutorials for documented hand configurations. | Hardware guide and optimization tools are linked upstream. [MIT code](https://github.com/real-stanford/DexUMI/blob/main/LICENSE); purchased robot hands, tracking applications and external design files have separate conditions. |

## Related designs with noncommercial restrictions

| Project and official guide | What it provides | Availability and conditions |
|---|---|---|
| [ToddlerBot](https://github.com/hshi74/toddlerbot) · [guide](https://github.com/hshi74/toddlerbot/blob/main/README.md) | Humanoid platform with linked Onshape designs, print files and assembly documentation. | Code/documentation are [MIT](https://github.com/hshi74/toddlerbot/blob/main/LICENSE); hardware designs are CC BY-NC-SA 4.0. The noncommercial restriction means the designs are not unrestricted open hardware. |
| [Reachy Mini](https://github.com/pollen-robotics/reachy_mini) · [guide](https://github.com/pollen-robotics/reachy_mini/blob/main/README.md) | Desktop expressive robot with assembly documentation and hardware specifications. | The README declares [Apache-2.0 software](https://github.com/pollen-robotics/reachy_mini/blob/main/LICENSE) and noncommercial Creative Commons terms for hardware designs. Verify the exact design files and version before reuse. |

## Choosing and reproducing a build

| Question | What to inspect upstream |
|---|---|
| Can I manufacture or modify it? | Editable CAD, STEP/STL exports, mechanical drawings and design license |
| Can I source the parts? | Versioned BOM, actuator variants, fasteners, bearings and fabrication requirements |
| Can I wire and drive it? | Schematics, controller/firmware versions, pin maps and communications |
| Can I reproduce calibration? | Joint ordering, zero offsets, limits, encoder direction and configuration files |
| Can I collect data or deploy a policy? | Teleoperator, robot interface, camera mounting and control/observation definitions |
| Can I redistribute a derivative? | Terms for designs, code and purchased/third-party components separately |

Public design files do not make two builds dynamically identical. Record actuator choices, gear ratios, calibration, tool geometry and sensor placement when reporting robot-learning results. Prices and kit availability are deliberately left to the upstream project rather than presented as fixed build costs.

## Related directories

[RoboLabs](https://github.com/RoboGoGoGo/RoboLabs) (research labs and startups) · [RoboData](https://github.com/RoboGoGoGo/RoboData) (datasets and formats) · [RoboSim](https://github.com/RoboGoGoGo/RoboSim) (simulation environments) · [RoboBench](https://github.com/RoboGoGoGo/RoboBench) (benchmarks and tasks) · [RoboModels](https://github.com/RoboGoGoGo/RoboModels) (models and policies) · [RoboTools](https://github.com/RoboGoGoGo/RoboTools) (software tools) · [RoboTeleop](https://github.com/RoboGoGoGo/RoboTeleop) (teleoperation and collection)

## Contributing and review

Suggest an entry or correction through an issue or pull request. Include an official project or repository, a concrete description of the available artifacts, and the upstream license or access conditions. Keep entries in this root README and place them in the most specific section. Useful projects under any open-source license family are welcome; identify restrictions on separate weights, designs, data, assets or dependencies.

This is a curated discovery directory, not a ranking or a claim that every project has been installed or reproduced. Review dates describe source inspection, not runtime testing. Links and release conditions can change; use the upstream release and its notices for your actual setup.

## License

The original directory text is available under the [MIT license](LICENSE). Listed projects, model weights, hardware designs, datasets and other artifacts retain their own licenses.
