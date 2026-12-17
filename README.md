# Awesome Open Robot Hardware

**Website directory:** [Browse on RoboGoGoGo](https://robogogogo.com/resource/robohardware/).

A curated guide to public robot designs, build documentation, actuators, electronics and demonstration devices. Each entry says which artifacts are available and which parts remain external.

**17 curated projects and resources.** Baseline source review: **2 December 2026**; MABEL design and build artifacts checked **7 December 2026**.

Look for CAD or printable parts, a BOM, assembly instructions, wiring, firmware and calibration. Public SDKs or product manuals do not establish that manufacturing designs are open. Some entries document integrations built from purchased robot components.

**Availability:** **Editable CAD**, **Print files**, **Build guide** and **Firmware** describe distinct artifacts. **CAD on request** is not a public CAD download. **Noncommercial designs** are separated below; software and design licenses can differ.

**Evaluation tip.** For a repeatable hardware trial, record the arm and gripper revisions, payload, camera calibration, firmware and controller settings. Check which of these changed before attributing a missed grasp to a policy update.

## Contents

- [Arms and bimanual platforms](#arms-and-bimanual-platforms)
- [Legged robots and actuators](#legged-robots-and-actuators)
- [Mobile platforms and electronics](#mobile-platforms-and-electronics)
- [Demonstration devices and hand interfaces](#demonstration-devices-and-hand-interfaces)
- [Related designs with noncommercial restrictions](#related-designs-with-noncommercial-restrictions)
- [Choosing and reproducing a build](#choosing-and-reproducing-a-build)
- [Related directories](#related-directories)
- [Contributing and review](#contributing-and-review)
- [License](#license)

## Arms and bimanual platforms

| Project | What it provides | Available artifacts and terms |
|---|---|---|
| [SO-ARM100 / SO-ARM101](https://github.com/TheRobotStudio/SO-ARM100) | Printable leader/follower arm designs, assembly resources and optional mounts. | **Editable CAD** · **Print files** · [STEP](https://github.com/TheRobotStudio/SO-ARM100/tree/main/STEP) · [STL](https://github.com/TheRobotStudio/SO-ARM100/tree/main/STL) · [BOM](https://github.com/TheRobotStudio/SO-ARM100#sourcing-parts) · [assembly](https://huggingface.co/docs/lerobot/so101). [Apache-2.0 repository license](https://github.com/TheRobotStudio/SO-ARM100/blob/main/LICENSE). |
| [OpenArm](https://github.com/enactic/openarm_hardware) | CAD, print files, BOM and assembly documentation for an arm ecosystem. | **Editable CAD** · **Print files** · [design releases](https://github.com/enactic/openarm_hardware/releases) · [BOM and assembly](https://docs.openarm.dev/hardware/). [CERN-OHL-S-2.0](https://github.com/enactic/openarm_hardware/blob/main/LICENSE.txt); software is separately licensed. |
| [BCN3D Moveo](https://github.com/BCN3D/BCN3D-Moveo) | Robot-arm CAD, STL, assembly manual, firmware and bill of materials. | **Editable CAD** · **Print files** · [CAD](https://github.com/BCN3D/BCN3D-Moveo/tree/master/CAD%20files) · [STL](https://github.com/BCN3D/BCN3D-Moveo/tree/master/STL%20files) · [BOM](https://github.com/BCN3D/BCN3D-Moveo/tree/master/BOM) · [manual](https://github.com/BCN3D/BCN3D-Moveo/tree/master/USER%20MANUAL). [MIT license](https://github.com/BCN3D/BCN3D-Moveo/blob/master/LICENSE). |
| [ALOHA](https://github.com/tonyzhaozh/aloha) | Bimanual leader/follower system with an official hardware assembly tutorial. | **Build guide** · [assembly](https://docs.google.com/document/d/1sgRZmpS7HMcZTPfGy3kAxDrqFMtNNzmK-yVtX5cKYME/edit). [MIT software](https://github.com/tonyzhaozh/aloha/blob/main/LICENSE); purchased arms/actuators are separate products. |
| [Mobile ALOHA](https://github.com/MarkFzp/mobile-aloha) | Mobile bimanual platform with a hardware assembly tutorial and collection stack. | **Build guide** · [assembly](https://docs.google.com/document/d/1_3yhWjodSNNYlpxkRCPIlvIAaQ76Nqk2wsqhnEVM6Dc/edit). [MIT software](https://github.com/MarkFzp/mobile-aloha/blob/main/LICENSE); purchased robot components and mechanical-document terms are separate. |

## Legged robots and actuators

| Project | What it provides | Available artifacts and terms |
|---|---|---|
| [Berkeley Humanoid Lite](https://github.com/HybridRobotics/berkeley-humanoid-lite) | Humanoid platform with released CAD/print files, BOM, assembly and software documentation. | **Editable CAD** · **Print files** · [design releases](https://berkeley-humanoid-lite.gitbook.io/docs/releases). [License statement](https://github.com/HybridRobotics/berkeley-humanoid-lite#license): MIT code, CC BY-SA 4.0 assets. |
| [Open Duck Mini](https://github.com/apirrone/Open_Duck_Mini) | Small biped platform with public CAD and BOM; assembly documentation is unfinished. | **Editable CAD** · [Onshape](https://cad.onshape.com/documents/a18ff8cc622a533762a3a6f5/w/27ef6089ad5fe9ba396b6036/e/9ce9b71d7a21eb04415b067f) · [BOM](https://docs.google.com/spreadsheets/d/18hrYgjaE9uL2pnrnq5pNUzFLZcI4Rg0AvSc9sqwE680/edit). [Apache-2.0 repository license](https://github.com/apirrone/Open_Duck_Mini/blob/main/LICENSE); alpha design, assembly guide remains TODO in this repository. |
| [Stanford Pupper](https://github.com/stanfordroboticsclub/StanfordQuadruped) | Quadruped platform with linked parts, assembly and software guides. | **Build guide** · [parts and assembly](https://pupper.readthedocs.io/en/latest/). [MIT software](https://github.com/stanfordroboticsclub/StanfordQuadruped/blob/master/LICENSE); design documents/component terms are separate. |
| [Open Dynamic Robot Initiative hardware](https://github.com/open-dynamic-robot-initiative/open_robot_actuator_hardware) | Actuator modules, electronics, Solo quadruped designs, finger mechanisms and test stands. | **Build guide** · [mechanics](https://github.com/open-dynamic-robot-initiative/open_robot_actuator_hardware/tree/master/mechanics) · [electronics](https://github.com/open-dynamic-robot-initiative/open_robot_actuator_hardware/tree/master/electronics). [BSD-3-Clause repository license](https://github.com/open-dynamic-robot-initiative/open_robot_actuator_hardware/blob/master/LICENSE); select matching module revisions. |

## Mobile platforms and electronics

| Project | What it provides | Available artifacts and terms |
|---|---|---|
| [MABEL](https://github.com/robotmabel/open_mabel) | Mobile bimanual robot with released mechanical assembly, build guide, BOM and electronics designs. | **STEP assembly** · **Build guide** · [CAD and BOM](https://github.com/robotmabel/open_mabel/tree/main/hardware) · [electronics](https://github.com/robotmabel/open_mabel/tree/main/electrical). [CERN-OHL-S-2.0 hardware](https://github.com/robotmabel/open_mabel/blob/main/LICENSE-HARDWARE.txt), [Apache-2.0 software](https://github.com/robotmabel/open_mabel/blob/main/LICENSE), CC BY 4.0 documentation/media; upstream parts retain their own notices. |
| [OpenBot](https://github.com/ob-f/OpenBot) | Smartphone-based wheeled robot designs with a linked build and software ecosystem. | **Build guide** · [robot body](https://github.com/ob-f/OpenBot/blob/master/body/README.md) · [firmware](https://github.com/ob-f/OpenBot/blob/master/firmware/README.md). [MIT repository license](https://github.com/ob-f/OpenBot/blob/master/LICENSE); smartphone/electronics are external components. |
| [Linorobot2 hardware](https://github.com/linorobot/linorobot2_hardware) | Microcontroller firmware, wiring/pin configuration and calibration for mobile bases. | **Firmware** · [wiring and calibration](https://github.com/linorobot/linorobot2_hardware). [Apache-2.0 code](https://github.com/linorobot/linorobot2_hardware/blob/master/LICENSE); electronics integration, not a complete chassis CAD release. |

## Demonstration devices and hand interfaces

| Project | What it provides | Available artifacts and terms |
|---|---|---|
| [GELLO mechanical](https://github.com/wuphilipp/gello_mechanical) | Printable parts, BOM and assembly instructions for a leader-arm teleoperation device. | **Print files** · **CAD on request** · [parts](https://github.com/wuphilipp/gello_mechanical#organization) · [BOM and assembly](https://docs.google.com/document/d/1bdvqPiW4jI5PJm6aIFizhcTuyVJZGEIgqbJe92IoyaM/edit). [MIT repository license](https://github.com/wuphilipp/gello_mechanical/blob/main/LICENSE). |
| [Universal Manipulation Interface](https://github.com/real-stanford/universal_manipulation_interface) | Handheld gripper-based collection interface with a linked hardware build guide. | **Build guide** · [hardware and assembly](https://docs.google.com/document/d/1TPYwV9sNVPAi0ZlAupDMkXZ4CA1hsZx7YDMSmcEy6EU/edit). [MIT code](https://github.com/real-stanford/universal_manipulation_interface/blob/main/LICENSE); verify external fabrication/design-file terms. |
| [DexUMI](https://github.com/real-stanford/DexUMI) | Wearable hand interface with CAD and assembly tutorials for documented hand configurations. | **Editable CAD** · **Build guide** · [CAD and assembly](https://dex-umi.github.io/tutorial/hardware.html). [MIT code](https://github.com/real-stanford/DexUMI/blob/main/LICENSE); hand products and tracking applications have separate terms. |

## Related designs with noncommercial restrictions

| Project | What it provides | Available artifacts and terms |
|---|---|---|
| [ToddlerBot](https://github.com/hshi74/toddlerbot) | Humanoid platform with linked Onshape designs, print files and assembly documentation. | **Editable CAD** · **Print files** · **Noncommercial designs** · [Onshape](https://cad.onshape.com/documents/565bc33af293a651f66e88d2) · [print guide](https://hshi74.github.io/toddlerbot/hardware/03_3d_printing.html). [MIT](https://github.com/hshi74/toddlerbot/blob/main/LICENSE); CC BY-NC-SA 4.0 designs. |
| [Reachy Mini](https://github.com/pollen-robotics/reachy_mini) | Desktop expressive robot with assembly documentation and hardware specifications. | **Build guide** · **Noncommercial designs** · [hardware documentation](https://huggingface.co/docs/reachy_mini/platforms/reachy_mini/hardware). [Apache-2.0 software](https://github.com/pollen-robotics/reachy_mini/blob/main/LICENSE); README separately declares noncommercial Creative Commons design terms. |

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

Suggest additions or corrections through an issue or pull request. Include the official source, available artifacts, upstream license/access conditions and the most specific category. Keep entries in this root README; projects across open-source license families are welcome. Label restrictions on separate weights, designs, data, assets or dependencies.

The review date records source inspection. Entries are discovery resources, not rankings or reproduced results. Check the selected upstream release and its notices before use.

## License

The original directory text is available under the [MIT license](LICENSE). Listed projects, model weights, hardware designs, datasets and other artifacts retain their own licenses.

## Licensing of original work

Original software is available under [Apache-2.0](LICENSE-APACHE); original
documentation and media are available under [CC BY 4.0](LICENSE-CONTENT).
See [LICENSING.md](LICENSING.md) for scope, existing licenses and third-party
exceptions.
