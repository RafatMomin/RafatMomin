<div align="center">

# Rafat Momin

**Computer Engineering senior at Iowa State University, working at the boundary of computer architecture and machine learning security.**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-rafatmomin-2563EB?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/rafatmomin)
[![Email](https://img.shields.io/badge/Email-rafatmom%40iastate.edu-2563EB?style=flat-square&logo=maildotru&logoColor=white)](mailto:rafatmom@iastate.edu)

</div>

<div align="center">

Graduating **December 2026** · Available for **new-grad roles starting January 2027** in embedded systems, hardware, and ML systems · Applying to **PhD programs in trustworthy ML** for Fall 2027

</div>

---

<table align="center">
<tr>
<td align="center" width="33%">

**5-Stage Pipelined MIPS**
<br/>58.04 MHz (SW-scheduled) · 53.27 MHz (HW-scheduled)
<br/>VHDL, full hazard detection + forwarding

</td>
<td align="center" width="33%">

**100+ img/sec Batched Inference**
<br/>TinyImageNet, GPU-profiled
<br/>up from 6.7 img/sec single-image

</td>
<td align="center" width="33%">

**8×8 Tiled Fixed-Point Inference**
<br/>Custom C++ CNN engine
<br/>runs unmodified on x86 and Zynq (ZedBoard)

</td>
</tr>
</table>

---

## Research

Advised by Dr. Debopriya Roy Dipta (Assistant Professor, University of Akron), I'm building
**ModelGuard**: a study of whether poisoned training samples can be caught at the data stage,
before they degrade a trained classifier, rather than diagnosed afterward from an accuracy drop.

**Method:** inject controlled label-flipping attacks at varying poison rates, then use an
Isolation Forest anomaly detector to flag suspected poisoned rows, and measure whether removing
flagged rows and retraining recovers accuracy. Code and results are not yet public while the work
is prepared for submission.

**Research interests:** trustworthy and secure machine learning, data poisoning and adversarial
robustness, model reliability and evaluation, applied ML for real-world systems.

---

## Featured work

<table>
<tr>
<td width="50%" valign="top">

**[Pipeline_Processor-Software-Hardware-Scheduled-5-Stage](https://github.com/RafatMomin/Pipeline_Processor-Software-Hardware-Scheduled-5-Stage)**

Two independent 32-bit, 5-stage pipelined MIPS datapaths in structural VHDL — one
hardware-scheduled, one software-scheduled — each with its own hazard detection and forwarding
logic. Team project with Tyler Kloser.

`VHDL` · `ModelSim`

**58.04 MHz (software-scheduled) and 53.27 MHz (hardware-scheduled), benchmarked on three MIPS test programs.**

</td>
<td width="50%" valign="top">

**[dnn-gpu-training-tinyimagenet](https://github.com/RafatMomin/dnn-gpu-training-tinyimagenet)**

CNN training and inference profiling on TinyImageNet with TensorFlow on NVIDIA GPUs — a 200-class
from-scratch training run through single-image and batched inference benchmarking. Co-authored
with Owen Parker.

`Python` · `TensorFlow` · `CUDA`

**Batched inference reaches 100+ img/sec, up from 6.7 img/sec single-image — profiled while training a from-scratch CNN across 3/10/100-epoch runs.**

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[cnn-inference-engine-fpga](https://github.com/RafatMomin/cnn-inference-engine-fpga)**

A C++ CNN inference engine with a tiled, cache-aware compute path and a fixed-point numeric core,
deployed unmodified on both an x86 host and a Zynq FPGA (ZedBoard) via Vitis.

`C++` · `Vitis` · `Zynq-7000`

**8×8 output-space tiling for cache reuse, running on both x86 and ZedBoard targets.**

</td>
<td width="50%" valign="top">

**[autonomous-robot-tm4c](https://github.com/RafatMomin/autonomous-robot-tm4c)**

Autonomous navigation firmware for a TM4C123G-driven iRobot Create 2, combining cliff/bump
sensing, IR and ultrasonic scanning, and UART-based control.

`Embedded C` · `TM4C123G`

**0° to 180° scan classification into human / teammate / debris by object width, driven entirely by onboard sensor fusion.**

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[smart-polling-voting-app](https://github.com/RafatMomin/smart-polling-voting-app)**

Android polling app with campus-geofenced eligibility and live results, backed by a modular
Spring Boot API. A 3-person team project — I built the geofencing/eligibility, signup + OTP, and
chatbot UI features on the Android side.

`Java` · `Android` · `Spring Boot`

**Client-side geofence eligibility check backed by a server-side WebSocket live-results broadcast.**

</td>
<td width="50%" valign="top">

**[Single_Cycle_Processor](https://github.com/RafatMomin/Single_Cycle_Processor)**

A 32-bit single-cycle MIPS processor in structural VHDL, supporting arithmetic, logic, memory, and
control-flow instructions. Team project with Tyler Kloser.

`VHDL` · `QuestaSim` · `MARS`

**Full single-cycle datapath verified against a hand-written MIPS test-program suite.**

</td>
</tr>
</table>

---

## Capability map

```mermaid
flowchart TB
    subgraph ARCH["Computer Architecture"]
        A1["Pipeline_Processor-<br/>Software-Hardware-<br/>Scheduled-5-Stage"]
        A2["Single_Cycle_Processor"]
        A3["vhdl_architecture_test"]
        A4["combinational-logic-test"]
    end

    subgraph EMBED["Embedded Systems"]
        E1["autonomous-robot-tm4c"]
        E2["Senior design:<br/>servo calibration<br/>platform (Raspberry Pi)"]
    end

    subgraph MLSYS["ML Systems and Acceleration"]
        M1["cnn-inference-engine-fpga"]
        M2["dnn-gpu-training-tinyimagenet"]
    end

    subgraph MLSEC["ML Security"]
        S1["ModelGuard (private)"]
    end
```

---

## Experience

| Role | Organization | Dates | |
|---|---|---|---|
| Embedded Systems Engineer, Senior Design | Trigger Interactive, Brookings SD | Jan 2026 – present | Closed-loop servo calibration platform on Raspberry Pi: PWM control, GPIO limit switches, real-time sensor feedback, JSON logging for traceability. |
| Undergraduate Researcher, Machine Learning Security | University of Akron (remote), advised by Dr. Debopriya Roy Dipta | 2026 – present | Data poisoning detection and model evaluation methods. See Research above. |
| Undergraduate Teaching Assistant | Dept. of Electrical and Computer Engineering, Iowa State University | May – Jul 2025 | Recitations and help hours for 40+ students in Theoretical Foundations of Computer Engineering; invited back after earning the top midterm and quiz marks in the class. |
| Engineering Intern, Product Management | Samsung R&D Institute Bangladesh | May – Aug 2024 | Feature validation and software testing; relayed technical findings between engineering and non-technical stakeholders. |

---

## Tech stack

**Hardware & HDL:** VHDL · Verilog · Vivado · Vitis · ModelSim · Quartus · Zynq-7000 · ZedBoard

**Embedded:** C · TM4C123G (Tiva C) · Raspberry Pi · GPIO/PWM/UART · real-time sensor feedback

**ML & Data:** Python · TensorFlow · scikit-learn · NumPy · pandas · CUDA · CNNs/DNNs · anomaly detection · fixed-point / quantized inference · experimental design

**Languages:** Python · C/C++ · VHDL · Verilog · Bash

**Tools:** Git · Linux · Jupyter · Vivado · Vitis · ModelSim · Quartus

---

<details>
<summary><b>Coursework</b></summary>
<br/>

Hardware Design for Machine Learning (CprE 487) · Machine Learning: A Signal Processing
Perspective (EE 425) · Fundamentals of Machine Learning for Engineering and Cybersecurity (CprE
325) · Computer Architecture · Embedded Systems · Operating Systems · Data Structures and
Algorithms · Digital Logic · Object-Oriented Programming

</details>

<details>
<summary><b>Leadership</b></summary>
<br/>

- **Team Leader, Programming Hero Community** — mentored 40+ new students in programming fundamentals.
- **Board Member, Bangladeshi Student Association at Iowa State** — 200+ member community.

</details>

<details>
<summary><b>Additional coursework projects</b></summary>
<br/>

| Repo | What it is |
|---|---|
| [vhdl_architecture_test](https://github.com/RafatMomin/vhdl_architecture_test) | VHDL testbenches and simulations for foundational computer architecture components — register files, multiplexers, decoders, extenders, a simplified MIPS datapath. |
| [combinational-logic-test](https://github.com/RafatMomin/combinational-logic-test) | VHDL implementations and testbenches for combinational logic circuits — multiplexers, complementors, adders. |
| [High-School-Projects](https://github.com/RafatMomin/High-School-Projects) | Collection of early C/C++ projects: a maze solver, a library management system, and more. |
| [ExpenseTracker](https://github.com/RafatMomin/ExpenseTracker) | Console-based expense tracker in C. |
| [Sorting-2D-Integer-Points](https://github.com/RafatMomin/Sorting-2D-Integer-Points) | Median-coordinate computation over a set of 2D integer points. |
| [Profit-Utilization-for-Internet-Service](https://github.com/RafatMomin/Profit-Utilization-for-Internet-Service) | Grid-based bandwidth allocation optimization for an ISP. |
| [Archived-Message-Reconstruction](https://github.com/RafatMomin/Archived-Message-Reconstruction) | Binary-tree-based message decoder. |
| [A-Stout-List](https://github.com/RafatMomin/A-Stout-List) | Custom linked-list implementation of the List/ListIterator interfaces. |

</details>

---

<p align="center">
<img src="https://github-readme-stats.vercel.app/api?username=RafatMomin&show_icons=true&theme=transparent&hide_border=true&title_color=2563EB&icon_color=2563EB&text_color=888888" alt="Rafat Momin's GitHub stats" height="165"/>
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=RafatMomin&layout=compact&theme=transparent&hide_border=true&title_color=2563EB&text_color=888888" alt="Rafat Momin's most-used languages" height="165"/>
</p>

<p align="center">
<img src="https://github-readme-streak-stats.herokuapp.com/?user=RafatMomin&theme=transparent&hide_border=true&ring=2563EB&fire=2563EB&currStreakLabel=2563EB" alt="Rafat Momin's GitHub contribution streak"/>
</p>

---

<div align="center">

Open to conversations about research collaboration, new-grad roles, or anything embedded/ML.
Reach me at **rafatmom@iastate.edu**.

</div>
