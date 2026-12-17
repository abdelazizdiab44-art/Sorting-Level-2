
<p align="center">
  <img src="IMAGE.png" alt="Sorting Level 2 Project" width="100%">
</p>

---

# Sorting Level 2 | Factory I/O + Siemens TIA Portal

> **Level 2 PLC Project** — A practical industrial automation project focused on developing and implementing a sorting system using Factory I/O and Siemens TIA Portal.

![Project Status](https://img.shields.io/badge/Project-Educational-DF806A?style=flat-square)
![Focus](https://img.shields.io/badge/Focus-PLC%20%7C%20Industrial%20Automation-26313B?style=flat-square)
![Tools](https://img.shields.io/badge/Tools-Factory%20I%2FO%20%7C%20TIA%20Portal-526B66?style=flat-square)

---

## Table of Contents

- [Project Overview](#project-overview)
- [System Description](#system-description)
- [Project Requirements](#project-requirements)
- [Repository Contents](#repository-contents)
- [Getting Started](#getting-started)
- [System Architecture](#system-architecture)
- [I/O Address Map](#io-address-map)
- [Sorting Sequence](#sorting-sequence)
- [PLC Program and Ladder Logic](#plc-program-and-ladder-logic)
- [Troubleshooting](#troubleshooting)
- [Learning Outcomes](#learning-outcomes)
- [Industrial Applications](#industrial-applications)
- [Safety Note](#safety-note)
- [Author and License](#author-and-license)

---

## Project Overview

This project is based on the **Sorting Level 2** Factory I/O scene.

The objective is to develop a PLC-based sorting control system using Siemens TIA Portal and Factory I/O.

The project focuses on understanding industrial sorting operations, processing sensor signals, controlling actuators, and implementing an automated sorting sequence using Ladder Diagram (LAD) programming.

## System Description

The system simulates an industrial sorting process in which objects are detected, identified according to the available sensor information, and directed through the appropriate sorting path.

The PLC receives signals from Factory I/O sensors, processes the sorting conditions, and activates the corresponding control outputs.

**Main system elements:**

- Conveyor system.
- Object detection sensors.
- Sorting and identification sensors, according to the scene.
- Sorting actuators.
- PLC control system.
- Factory I/O simulation environment.

## Project Requirements

| Component | Description |
|---|---|
| Factory I/O | Industrial automation simulation |
| Siemens TIA Portal | PLC programming environment |
| PLC | Compatible Siemens PLC |
| PLC Simulator | PLCSIM / PLCSIM Advanced |
| Factory I/O Driver | Compatible Siemens PLC driver |
| Operating System | Windows 10/11 (64-bit) |

*Record the exact software versions, PLC model, and driver configuration used in the working setup.*

## Repository Contents

| Path | Purpose |
|---|---|
| `IMAGE.png` | Main project cover image |
| `Sorting_Level_2.factoryio` | Factory I/O simulation scene |
| `Sorting_Level_2/` | Siemens TIA Portal project files |
| `docs/images/` | Screenshots and project documentation images |
| `README.md` | Project documentation |
| `LICENSE` | License terms |

## Getting Started

Follow these steps to run the project:

1. Open the Siemens TIA Portal project from the `Sorting_Level_2/` folder.
2. Compile the PLC program and check for errors.
3. Download the program to the PLC or PLCSIM.
4. Set the PLC operating mode to **RUN**.
5. Open `Sorting_Level_2.factoryio` in Factory I/O.
6. Navigate to **File → Drivers**.
7. Select the appropriate Siemens PLC driver.
8. Configure the communication settings and connect.
9. Verify that the communication status is active.
10. Start the Factory I/O simulation and observe the sorting process.

**Important:** Make sure that the Factory I/O tags match the PLC tag table before running the simulation.

## System Architecture

The system consists of two main environments:

- **Factory I/O:** Simulates the conveyor system, sensors, objects, and sorting actuators.
- **Siemens TIA Portal:** Contains the PLC program responsible for processing signals and controlling the sorting process.

```mermaid
flowchart LR
    A[Objects / Operator Commands]

    subgraph SIM[FACTORY I/O - SIMULATION]
        B[Conveyor System]
        C[Detection and Identification Sensors]
        D[Sorting Actuators]
    end

    subgraph PLC[SIEMENS TIA PORTAL]
        E[PLC Inputs]
        F[Ladder Logic]
        G[PLC Outputs]
    end

    A --> B
    B --> C
    C --> E
    E --> F
    F --> G
    G --> D
    D --> B

    style SIM fill:#E8F0EF,stroke:#557C78,color:#202A32
    style PLC fill:#EAF0F4,stroke:#718895,color:#202A32
```

### Signal Flow

1. Objects enter the sorting system through the conveyor.
2. Sensors detect the presence and available characteristics of each object.
3. The PLC receives the sensor signals through its inputs.
4. Ladder logic evaluates the sorting conditions.
5. PLC outputs activate the appropriate sorting actuators.
6. The objects are directed through the corresponding sorting paths.

## I/O Address Map

The following tables are templates. Fill them using the actual Factory I/O scene and TIA Portal tag table.

### Inputs (Factory I/O → PLC)

| Signal | Description | Factory I/O Tag | PLC Address | Type |
|---|---|---|---|---|
| Start | Start push button | `<tag>` | `<address>` | BOOL |
| Stop | Stop push button | `<tag>` | `<address>` | BOOL |
| Reset | Reset push button | `<tag>` | `<address>` | BOOL |
| Object Sensor | Detects object presence | `<tag>` | `<address>` | BOOL |
| Identification Sensor | Detects object characteristics | `<tag>` | `<address>` | BOOL |
| Position Sensor | Detects object position | `<tag>` | `<address>` | BOOL |

### Outputs (PLC → Factory I/O)

| Signal | Description | Factory I/O Tag | PLC Address | Type |
|---|---|---|---|---|
| Conveyor Motor | Controls conveyor movement | `<tag>` | `<address>` | BOOL |
| Sorting Actuator 1 | Controls sorting mechanism | `<tag>` | `<address>` | BOOL |
| Sorting Actuator 2 | Controls sorting mechanism | `<tag>` | `<address>` | BOOL |
| Run Lamp | Indicates system operation | `<tag>` | `<address>` | BOOL |
| Alarm | Indicates abnormal conditions | `<tag>` | `<address>` | BOOL |

**Note:** Signal names and addresses must be adjusted according to the actual scene and PLC configuration.

## Sorting Sequence

The sorting sequence describes the general operation of the automated sorting process.

The exact sorting conditions and destination rules should be documented after checking the actual Factory I/O scene and PLC program.

```mermaid
stateDiagram-v2
    [*] --> Idle

    Idle --> Detection: Start / Object Detected

    Detection --> Identification: Sensor Data Available

    Identification --> Sorting: Sorting Condition Evaluated

    Sorting --> Transfer: Sorting Actuator Activated

    Transfer --> Idle: Object Clears Sorting Area

    Detection --> Stopped: Stop Command
    Sorting --> Stopped: Stop Command

    Stopped --> Idle: Reset Command
```

### Sequence Description

| Step | Action / Condition | PLC Response |
|---|---|---|
| 1 | System start command | Enable the sorting process |
| 2 | Object detected | Read sensor signals |
| 3 | Object identification | Evaluate sorting conditions |
| 4 | Sorting decision | Select the appropriate destination |
| 5 | Sorting operation | Activate the corresponding actuator |
| 6 | Object transfer completed | Return to the ready state |

*This is a general sequence template. The actual states and conditions must match the implemented PLC logic.*

## PLC Program and Ladder Logic

The control program is developed using **Ladder Diagram (LAD)** in Siemens TIA Portal.

The PLC program is responsible for:

- Processing operator commands.
- Reading object detection signals.
- Evaluating available identification signals.
- Executing sorting decisions.
- Controlling conveyor movement.
- Activating sorting actuators.
- Managing the sorting sequence.
- Handling stop and reset commands.

### Program Structure

| Block / Table | Purpose |
|---|---|
| `OB1` | Main cyclic PLC program |
| `<FC/FB>` | Sorting sequence and control logic |
| `<PLC Tag Table>` | Factory I/O input/output mapping |

Add screenshots of the actual ladder logic networks here.

## Troubleshooting

| Problem | Possible Check |
|---|---|
| Factory I/O driver does not connect | PLC RUN status, driver selection, and communication settings |
| Sensors do not respond | Sensor configuration and PLC input mapping |
| Conveyor does not move | Motor output address and control conditions |
| Sorting actuator does not operate | Output mapping and sorting logic |
| Object follows the wrong sorting path | Identification conditions and destination mapping |
| PLC inputs remain inactive | Factory I/O tags and simulator connection |
| Program does not download | PLC interface and PLCSIM configuration |

## Learning Outcomes

By completing this project, you will gain practical experience in:

- Understanding automated industrial sorting systems.
- Identifying sensors and actuators.
- Configuring PLC inputs and outputs.
- Processing sensor information.
- Developing sorting logic using Ladder Diagram programming.
- Controlling conveyor systems and sorting actuators.
- Connecting Siemens PLC with Factory I/O.
- Monitoring and troubleshooting automation processes.

## Industrial Applications

Automated sorting systems are widely used in different industrial sectors.

### Manufacturing

Sorting manufactured products according to their characteristics and specifications.

### Material Handling

Directing objects between different stations in automated production lines.

### Packaging Industry

Sorting products before packaging and distribution.

### Warehousing and Logistics

Automatically directing packages and products to designated destinations.

## Safety Note

This project is an educational simulation and is not a validated production control design.

Real industrial installations require appropriate risk assessment, machine guarding, emergency stop circuits, safety interlocks, and professional commissioning.

## Author and License

- **Author:** `<Your Name>`
- **GitHub:** `<Your GitHub Profile>`
- **LinkedIn:** `<Your LinkedIn Profile>`
- **Contributions:** Issues and pull requests are welcome.
- **License:** MIT License — see [`LICENSE`](LICENSE).

---

<p align="center">
  <strong>Sorting Level 2 | Factory I/O + Siemens TIA Portal</strong>
</p>

<p align="center">
  Industrial Automation | PLC Programming | Automated Sorting
</p>
