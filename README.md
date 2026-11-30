<h1 align="center">🤖 EDRO-16</h1>

<h3 align="center">Design of a Low-Cost Humanoid Robot for STEM Education in Resource-Constrained Classrooms</h3>

<p align="center">
  <!-- Replace assets/original-prototype.jpg with the original full-robot photograph from the existing README. The supplied asset is a single walking-trial frame from the manuscript. -->
  <img src="assets/original-prototype.jpg" width="400" alt="Physical EDRO-16 humanoid robot prototype" />
</p>

<p align="center">
  <a href="https://youtube.com/playlist?list=PLQrHOmw8Q7Ug&amp;si=Uitsfv6Wf2Tod0b9"><img src="https://img.shields.io/badge/YouTube-Playlist-FF0000?style=for-the-badge&amp;logo=youtube&amp;logoColor=white" alt="YouTube Playlist" /></a>
  <a href="https://b23.tv/2bloCQD"><img src="https://img.shields.io/badge/Bilibili-Video%20Demo-00A1D6?style=for-the-badge&amp;logo=bilibili&amp;logoColor=white" alt="Bilibili Video Demo" /></a>
</p>

---

## 📖 Project Overview

EDRO-16 (Education Driven Robot with 16 Degrees of Freedom) is a compact, affordable humanoid robotics platform designed to make hands-on STEM education accessible in resource-constrained classrooms. It integrates modular 3D-printed mechanics, embedded C++ programming, wireless control, sensor-triggered interaction, and bipedal locomotion in a single educational system.

The project bridges the gap between inexpensive introductory robotics kits and substantially more expensive commercial humanoid platforms. Students can explore mechanical assembly, electronics, servo actuation, motion sequencing, and embedded software through a physical, programmable robot.

<div align="center">

![Cost](https://img.shields.io/badge/Build%20Cost-%2458.09-2EA44F?style=for-the-badge)
![DoF](https://img.shields.io/badge/Degrees%20of%20Freedom-16-0078D4?style=for-the-badge)
![Walking](https://img.shields.io/badge/Walking%20Trials-15%2F15-2EA44F?style=for-the-badge)
![Height](https://img.shields.io/badge/Height-24.23%20cm-8B5CF6?style=for-the-badge)

</div>

<div align="center">

[![Conference](https://img.shields.io/badge/IEEE-RAAICON%202026-00629B?style=for-the-badge&logo=ieee&logoColor=white)](https://raaicon.org/)
![Platform](https://img.shields.io/badge/Platform-ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white)
![Language](https://img.shields.io/badge/Language-C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
[![PlatformIO](https://img.shields.io/badge/IDE-PlatformIO-F5822A?style=for-the-badge&logo=platformio&logoColor=white)](https://platformio.org/)
![CAD](https://img.shields.io/badge/CAD-SolidWorks-CB2027?style=for-the-badge)
![Fabrication](https://img.shields.io/badge/Fabrication-3D%20Printing-8B5CF6?style=for-the-badge)

[![Stars](https://img.shields.io/github/stars/OsamaIM/EDRO-16?style=flat-square&color=F5B041)](https://github.com/OsamaIM/EDRO-16/stargazers)
[![Forks](https://img.shields.io/github/forks/OsamaIM/EDRO-16?style=flat-square&color=00A1D6)](https://github.com/OsamaIM/EDRO-16/forks)
[![Issues](https://img.shields.io/github/issues/OsamaIM/EDRO-16?style=flat-square)](https://github.com/OsamaIM/EDRO-16/issues)

</div>

## ✨ Key Features

- **Affordable design:** reported hardware cost of USD 58.09.
- **16 degrees of freedom:** coordinated head, arm, leg and waist articulation.
- **Modular fabrication:** 33 PLA structural components manufactured using FDM 3D printing.
- **Embedded control:** ESP32-WROOM and PCA9685-based servo actuation.
- **Wireless operation:** Wi-Fi commands and programmable motion sequences.
- **Interactive skills:** walking, handshakes, dancing, poses and IR-triggered interaction.
- **Educational workflow:** SolidWorks, C++, PlatformIO and MATLAB for practical engineering learning.

---

## 🛠️ System Architecture

### Hardware & Technical Specifications

| Component | Specification |
| :--- | :--- |
| Microcontroller | ESP32-WROOM, up to 240 MHz |
| Servo driver | PCA9685, 16-channel PWM, I²C |
| Actuators | 16 × MG90S micro servos |
| Sensor | IR proximity sensor |
| Connectivity | Wi-Fi / HTTP commands |
| Battery | 2S LiPo, 1500 mAh, 35C, 7.4 V nominal |
| Logic supply | 5 V buck converter |
| Structure | 33 FDM-printed PLA parts |
| Dimensions | Height: 242.3 mm; foot: 80 × 60 mm |
| Mass | 450–500 g |
| Development | C++, Visual Studio Code, PlatformIO |
| Analysis | MATLAB |

### Electrical Architecture

<div align="center">
  <img src="assets/circuit-architecture.jpg" width="700" alt="Electrical architecture of EDRO-16 showing ESP32, PCA9685, servos, power supply and IR sensor" />
  <p><em>Electrical architecture reported in Figure 3 of the manuscript.</em></p>
</div>

> [!CAUTION]
> The manuscript describes a direct battery connection for the servos. A fully charged 2S LiPo can reach 8.4 V, which may exceed the rating of standard MG90S servos. Before reproducing the circuit, verify the actual servo and controller specifications, use a suitably rated regulated servo supply with adequate current capacity, and maintain a common ground. The research schematic is not a verified safe wiring guide for every hardware variant.

### System Operation & Control Flow

<div align="center">
  <img src="assets/flowchart.jpg" width="590" alt="EDRO-16 control flow: initialization, IR-triggered interaction, Wi-Fi commands, and walking mode" />
  <p><em>System operation and control flow (Figure 1).</em></p>
</div>

The ESP32 initializes the PWM driver, proximity sensor and Wi-Fi interface. The control logic monitors sensor input and wireless commands, selects the appropriate motion or interaction routine, and coordinates servo outputs through the PCA9685 driver.

### Degrees of Freedom

| Body region | DoF per unit | Units | Total DoF | Motion |
| :--- | :---: | :---: | :---: | :--- |
| Head | 1 | 1 | 1 | Neck pan |
| Arms | 3 | 2 | 6 | Shoulder pitch/roll, elbow |
| Legs | 4 | 2 | 8 | Hip pitch/roll, knee, ankle |
| Waist | 1 | 1 | 1 | Torso rotation |
| **Total** | — | — | **16** | Full-body motion |

---

## 📐 Mechanical Design & Locomotion

The SolidWorks assembly was iteratively designed for articulation, static balance, manufacturability and repairability. The PLA structure uses a reported 0.2 mm layer height, 20% infill and ±0.2 mm joint-interface tolerance. Modular subassemblies support repair without complete disassembly.

<div align="center">
  <img src="assets/Prototype.jpg" width="720" alt="Annotated SolidWorks assembly of EDRO-16 showing the joint configuration and structural components" />
  <p><em>SolidWorks assembly model and mechanical configuration (Figure 2 of the manuscript).</em></p>
</div>

The locomotion analysis uses three simplified mechanical models to inform the open-loop walking sequence. These are analytical design tools, not a claim of real-time closed-loop balance control.

**Center-of-mass stability:** the horizontal CoM projection should remain within the stance-foot support polygon under the quasi-static stability criterion.

$$
 x_{\mathrm{CoM}} \in [x_{\min},x_{\max}], \qquad y_{\mathrm{CoM}} \in [y_{\min},y_{\max}]
$$

**Linear inverted pendulum approximation (LIPM):**

$$
\ddot{x}=\frac{g}{h}x, \qquad h=0.133\ \mathrm{m}, \qquad \frac{g}{h}\approx73.76\ \mathrm{s}^{-2}
$$

**Static joint torque estimate:**

$$
\tau=mgl\sin\theta
$$

| Joint | Reported estimated torque | Motion amplitude |
| :--- | :---: | :---: |
| Hip | 0.022 N·m | 12° |
| Knee | 0.0064 N·m | 14° |

These simplified estimates do not account for all dynamic loads or guarantee balance under disturbances.

## 🎮 Interaction Modes

| Mode | Educational application |
| :--- | :--- |
| Bipedal walking | Gait sequencing and coordinated joint motion |
| Dancing | Multi-joint synchronization |
| Handshake | Human–robot interaction |
| IR-based hand detection | Sensor–actuator integration |
| Wi-Fi control | Wireless embedded communication |
| Static poses | Joint positioning and motion constraints |
| Custom skill programming | C++ motion routine development |

---

## 📊 Experimental Results

### Bipedal Walking Performance

The reported experiment comprised 15 independent normal/fast walking trials across 30.48 cm on a flat surface, starting from a static standing posture.

| Metric | Result (mean ± SD where applicable) |
| :--- | :---: |
| Walking speed | **0.87 ± 0.24 cm/s** |
| Slow walking speed | 0.40 ± 0.12 cm/s |
| Step length | 0.75 ± 0.19 cm |
| Gait cycle duration | 0.79 ± 0.05 s |
| Consecutive steps | 41 ± 10 |
| Hip angle range | 12° |
| Successful normal/fast trials | **15/15 (100%)** |

### Estimated Battery Runtime

| Operating mode | Estimated runtime |
| :--- | ---: |
| Idle / standby | 303 min |
| Smooth handshake | 167 min |
| Slow walking | 115 min |
| Fast walking | 83.7 min |
| Dancing | 75 min |

> **Methodology:** these runtimes were extrapolated from short-duration voltage-drop measurements, not measured in full-discharge endurance tests.

### Educational Evaluation

| Evaluation metric | Reported result |
| :--- | :---: |
| University students | 20 |
| Domain experts | 9 |
| Student overall rating | **4.40 ± 0.66 / 5** |
| Expert overall rating | **4.26 ± 0.80 / 5** |
| Mean assembly time | 30.4 ± 7.0 min |
| Student STEM motivation rating | 4.55 / 5 |

The undergraduate evaluation suggests promising classroom usability and student engagement. Further assessment in the intended resource-constrained school settings would help establish broader educational effectiveness.

---

## 💰 Bill of Materials

| Item | Qty. | Reported cost (USD) |
| :--- | ---: | ---: |
| ESP32 | 1 | $3.45 |
| PCA9685 driver | 1 | $2.94 |
| MG90S servo motor | 16 | $18.08 |
| IR sensor | 1 | $1.00 |
| 2S LiPo battery | 1 | $7.77 |
| 5 V buck converter | 1 | $0.99 |
| Switch | 1 | $0.26 |
| 3D-printed components | 33 | $22.40 |
| Glue stick | 2 | $0.20 |
| M2 × 8 screws | 50 | $1.00 |
| **Total** | | **$58.09** |

Prices reflect the research manuscript's reported component costs, not current retail quotations. Additional hardware required for a safe reproduction may affect the total.

### Comparison with Educational Platforms

| Platform | Approximate cost reported in paper | DoF |
| :--- | ---: | ---: |
| NAO | $8,000+ | 25 |
| Robotis Mini | $800+ | 16 |
| Otto DIY | $50–100 | 4 |
| STRIDE | $1,000+ | 17 |
| **EDRO-16** | **$58.09** | **16** |

---

## 📁 Repository Structure

```text
EDRO-16/
├── assets/                     # README figures and prototype photo
├── Different_Mode/             # Additional motion-mode resources
├── include/                    # Project headers
├── lib/                        # Project libraries
├── src/                        # Main embedded firmware
├── test/                       # PlatformIO test directory
├── .vscode/                    # Editor configuration
├── Design of Proposed Humanoid Robot in SolidWorks.zip
├── Printed parts of proposed Humanoid Robot.zip
├── fig.5.Proposed_Robot_Lower_Trajectory_(matlab code).m
├── fig.6.proposed_Robot_Upper_Trajectory_Graph(matlab code).m
├── fig.7.Proposed_Robot_Battery_Runtime(editable matlab code).m
├── platformio.ini              # PlatformIO build configuration
└── README.md
```

The repository contains the firmware, mechanical design archives and MATLAB scripts for the trajectory and battery-runtime analyses. Consult the actual project files for board settings and dependencies.

---

## 🚀 Getting Started

### 1. Software Requirements

- [Visual Studio Code](https://code.visualstudio.com/)
- [PlatformIO IDE](https://platformio.org/install/ide?install=vscode)
- [Git](https://git-scm.com/)
- SolidWorks (for CAD inspection or modification)
- MATLAB (for analytical scripts)

### 2. Clone the Repository

```bash
git clone https://github.com/OsamaIM/EDRO-16.git
cd EDRO-16
```

Open the repository in VS Code and allow PlatformIO to resolve the dependencies specified in `platformio.ini`.

### 3. Build and Upload Firmware

In the PlatformIO terminal (or with the PlatformIO CLI installed):

```bash
pio run
pio run --target upload
pio device monitor
```

Check the board and serial settings in `platformio.ini`, inspect the firmware's Wi-Fi configuration and servo-channel mapping, and adjust them for your own hardware as needed. Disconnect servo power during initial firmware flashing and calibration.

### 4. Fabrication & Assembly

1. Extract the SolidWorks and printed-parts archives.
2. Inspect the model and print the appropriate structural parts.
3. Assemble the modules and verify joint articulation before powering the servos.
4. Review the circuit and voltage ratings, calibrate neutral servo positions and check mechanical limits.
5. Test individual joints and interaction routines before attempting unsupported walking on a level surface.

### 5. Reproduce the MATLAB Analyses

Open the supplied `.m` files in MATLAB to inspect the lower-limb trajectory, upper-limb interaction trajectories and estimated battery runtimes.

---

## 🔬 Limitations & Future Work

The current bipedal walking controller uses pre-programmed open-loop servo sequences. Consequently, robustness on uneven surfaces and under external disturbances remains limited. The battery-runtime estimates also require full-discharge validation.

Future research directions include IMU-based feedback control, more advanced gait generation using model predictive control or reinforcement learning, and further evaluation in diverse educational environments.

---

## 👥 Authors

| Author | Affiliation |
| :--- | :--- |
| [Tanbir Hossain](mailto:027123136@sues.edu.cn) | Shanghai University of Engineering Science, China |
| [A. A. M. Muzahid](https://github.com/muzahidai) | Shanghai University of Engineering Science, China |
| [Md Awsaf Iqbal Chowdhury](mailto:awsaf50-066@diu.edu.bd) | Daffodil International University, Bangladesh |
| [Md Rasheduzzaman](mailto:027123134@sues.edu.cn) | Shanghai University of Engineering Science, China |
| [Osama Ibn Mahfuz](https://github.com/OsamaIM) | Shanghai University of Engineering Science, China |
| [Wang Jiadian](mailto:028123089@sues.edu.cn) | Shanghai University of Engineering Science, China |
| [Tafhimul Islam](mailto:tafhimul1116@student.nstu.edu.bd) | Noakhali Science and Technology University, Bangladesh |

**📄 Conference:** 2026 IEEE 5th International Conference on Robotics, Automation, Artificial-Intelligence and Internet-of-Things (RAAICON), Jashore, Bangladesh.

---

## 📚 Citation

If you use this work in your research or educational projects, please cite the associated manuscript using the following provisional IEEE-style conference reference (publication metadata to be updated when verified):

T. Hossain, A. A. M. Muzahid, M. A. I. Chowdhury, M. Rasheduzzaman, O. I. Mahfuz, J. Wang, and T. Islam, “Design of a Low-Cost Humanoid Robot for STEM Education in Resource-Constrained Classrooms,” in *2026 IEEE 5th International Conference on Robotics, Automation, Artificial-Intelligence and Internet-of-Things (RAAICON)*, Jashore, Bangladesh, 2026.

<details>
<summary><strong>BibTeX</strong></summary>

```bibtex
@inproceedings{hossain2026edro16,
  author    = {Hossain, Tanbir and Muzahid, A. A. M. and Chowdhury, Md Awsaf Iqbal and Rasheduzzaman, Md and Mahfuz, Osama Ibn and Wang, Jiadian and Islam, Tafhimul},
  title     = {Design of a Low-Cost Humanoid Robot for STEM Education in Resource-Constrained Classrooms},
  booktitle = {2026 IEEE 5th International Conference on Robotics, Automation, Artificial-Intelligence and Internet-of-Things (RAAICON)},
  address   = {Jashore, Bangladesh},
  year      = {2026}
}
```

</details>
