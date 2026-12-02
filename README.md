<a href="https://rafatmomin.github.io">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
    <img src="assets/hero-light.svg" width="100%" alt="Rafat Momin. Computer Engineer, Software Developer, Systems and ML Security Researcher. B.S. Computer Engineering, Iowa State University, December 2026. Available January 2027, open to relocation.">
  </picture>
</a>

<p align="center">
  <a href="https://rafatmomin.github.io"><b>Portfolio</b></a>&nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://www.linkedin.com/in/rafatmomin"><b>LinkedIn</b></a>&nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="mailto:rafatmom@iastate.edu"><b>rafatmom@iastate.edu</b></a>&nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://github.com/RafatMomin?tab=repositories"><b>Repositories</b></a>
</p>

I build software that has to hold up under real conditions: video pipelines that adapt when the
network doesn't cooperate, telemetry that explains *why* playback broke, and firmware that talks to
real hardware. Alongside that, I study how machine-learning systems fail under attack, and where
the defenses quietly stop working.

> **Looking for** full-time roles in **software, backend, embedded systems and security engineering**
> starting January 2027. Also open to graduate research in trustworthy ML. Happy to relocate.

<br>

## Selected Engineering Work

### StreamForge &nbsp;<sub>adaptive bitrate video streaming</sub>

<a href="https://github.com/RafatMomin/streamforge"><img src="https://raw.githubusercontent.com/RafatMomin/streamforge/main/docs/images/demo.gif" width="100%" alt="StreamForge player: the Sintel trailer starts on a throttled ~500 kbps link at low quality, then ABR climbs to 1080p when bandwidth returns"></a>

Upload a video, get adaptive **HLS and MPEG-DASH** streaming out: transcoding pipeline, ABR player
and network-throttling tests, end to end.

<table>
<tr>
<td width="50%" valign="top">

**Problem.** Serve one video to viewers on very different networks without freezing. That takes a
bitrate ladder whose renditions are keyframe-aligned, so the player can switch quality at any
segment boundary.

**Built.** Async FastAPI service, Celery + Redis workers running a single-decode FFmpeg ladder
(360p to 1080p), one CMAF segment set shared by both HLS and DASH manifests, and a React player
wrapping hls.js and dash.js with live ABR telemetry.

<sub>`Python` `FastAPI` `Celery` `Redis` `FFmpeg` `PostgreSQL` `S3` `React` `TypeScript` `Docker` `Playwright`</sub>

</td>
<td width="50%" valign="top">

**Measured**

- 60 s 1080p source to a 4-rendition ladder in **11.35 s (5.3× realtime)**, median of 5 runs
- Throttled 20 Mbps → 1.5 Mbps → 400 kbps → 20 Mbps: dash.js decided to recover **0.7 s** after bandwidth returned, with **1 stall** over the whole run
- **179 automated tests** (pytest, Vitest, Playwright) with **93%** backend line coverage

[Repository](https://github.com/RafatMomin/streamforge) · [ABR test results](https://github.com/RafatMomin/streamforge#abr-test-results) · [Architecture](https://github.com/RafatMomin/streamforge/blob/main/docs/ARCHITECTURE.md)

</td>
</tr>
</table>

### StreamPulse &nbsp;<sub>real-time video quality-of-experience analytics · built with <a href="https://github.com/konokuzzaman">@konokuzzaman</a></sub>

<a href="https://github.com/RafatMomin/streampulse"><img src="https://raw.githubusercontent.com/RafatMomin/streampulse/main/docs/images/dashboard-tour.gif" width="100%" alt="StreamPulse dashboard tour: live overview, explore, sessions, alerts and demo player"></a>

The system a streaming team opens when viewers start complaining: player telemetry in, QoE metrics
and scoped alerts out.

<table>
<tr>
<td width="50%" valign="top">

**Problem.** Answer *"is anyone having a bad time right now, and why?"* by turning raw playback
events into startup time, rebuffering ratio and error metrics, then alerting on the specific CDN,
device or player version that broke.

**Built.** TypeScript player SDK and viewer simulator, FastAPI ingest over batched HTTP and
WebSocket, idempotent writes into TimescaleDB, a sessionizer and hysteresis-based alert engine,
plus React and Grafana dashboards.

<sub>`Python` `FastAPI` `WebSocket` `PostgreSQL` `TimescaleDB` `React` `TypeScript` `Grafana` `Locust` `Docker`</sub>

</td>
<td width="50%" valign="top">

**Measured**

- **~3,000 events/s** ingest at **p95 290 ms** on a single API process, zero failures
- 24-hour aggregate query over 2.59 M events: **192 ms → 3.6 ms (54×)** with continuous aggregates
- Scored against injected-fault ground truth: a CDN outage detected in **66 s** and correctly scoped to the failing CDN

[Repository](https://github.com/RafatMomin/streampulse) · [Benchmarks](https://github.com/RafatMomin/streampulse#-measured-results) · [Design decisions](https://github.com/RafatMomin/streampulse/tree/main/docs/adr)

</td>
</tr>
</table>

### Automated Servo Calibration Platform &nbsp;<sub>industry-sponsored senior design · 2026</sub>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/servo-system-dark.svg">
  <img src="assets/servo-system-light.svg" width="100%" alt="System overview: Flask operator UI, Python calibration controller on a Raspberry Pi, PWM to the servo, GPIO limit switches, I2C sensors, diagnostics and JSON logs">
</picture>

A Raspberry Pi 5 platform that calibrates servos automatically for an industry prototype. Python
drives a **PCA9685** PWM controller over **I2C**, reads **GPIO** limit switches and **Hall-effect**
sensor feedback, and sweeps servo endpoints across **500–2500 µs** pulse widths. A **Flask** interface
and a JSON configuration and logging pipeline handle device control, monitoring and diagnostics. Built
with a multidisciplinary team, turning client requirements into tested procedures.

<sub>`Python` `Flask` `Raspberry Pi 5` `PCA9685` `I2C` `PWM` `GPIO` · Source is client-owned and not public.</sub>

### More engineering

<table>
<tr>
<td width="50%" valign="top">

**[Pipelined MIPS Processor](https://github.com/RafatMomin/Pipeline_Processor-Software-Hardware-Scheduled-5-Stage)**<br>
<sub>VHDL · ModelSim · team of two</sub>

Two 32-bit, 5-stage MIPS datapaths in structural VHDL: one relying on compiler-inserted NOPs, one with
hardware hazard detection and forwarding.

Synthesized at **58.04 MHz** (software-scheduled) and **53.27 MHz** (hardware-scheduled), benchmarked
on three MIPS programs.

</td>
<td width="50%" valign="top">

**[Autonomous Rover Firmware](https://github.com/RafatMomin/autonomous-robot-tm4c)**<br>
<sub>Embedded C · TM4C123G · iRobot Create 2</sub>

Firmware for a TM4C123G driving an iRobot Create 2: cliff and bump sensing, IR and ultrasonic
scanning, servo sweeps and UART control.

A 0–180° sensor sweep classifies each object by its measured physical width, all on the
microcontroller.

</td>
</tr>
<tr>
<td colspan="2" valign="top">

**[Smart Polling & Voting App](https://github.com/RafatMomin/smart-polling-voting-app)**<br>
<sub>Java · Android · Spring Boot · WebSocket · team project</sub>

Android polling app with campus-geofenced eligibility and live results from a Spring Boot backend.
I built Android features including the geofencing eligibility check, signup with OTP verification and
the chatbot UI.

[Demo video](https://www.youtube.com/watch?v=RlSfbTIuS_M)

</td>
</tr>
</table>

<br>

## Experience

| Role | Focus |
|---|---|
| **Undergraduate Teaching Assistant, Digital Logic** · Iowa State University<br><sub>Oct 2026 – present</sub> | Debug student combinational, finite-state-machine and sequential control designs, explain the fixes, and give feedback on correctness and design trade-offs. |
| **Embedded Systems Engineer, Senior Design** · Trigger Interactive (client project)<br><sub>Jan 2026 – present</sub> | The servo calibration platform above: embedded control and repeatable test infrastructure on Raspberry Pi 5, hardware/software debugging, and refining sensor placement and calibration accuracy with a multidisciplinary team. |
| **Undergraduate Researcher, ML Security** · University of Akron (remote collaboration)<br><sub>2026 – present</sub> | Data-poisoning attacks and detection methods for ML models. See [Research](#research--experimental-systems). |
| **Undergraduate Teaching Assistant, Computer Engineering** · Iowa State University<br><sub>May – Jul 2025</sub> | Led recitations and office hours for about 40 students: Verilog and Quartus exercises, RTL simulation debugging, digital logic problem-solving. |
| **Engineering Intern, Product Management / Technical Validation** · Samsung R&D Institute Bangladesh<br><sub>May – Aug 2024</sub> | Reviewed requirements, validated system-level features and debugged integration issues with cross-functional teams; documented findings and constraints for engineering reviews. |

<br>

## Research & Experimental Systems

I'm interested in what makes ML systems trustworthy in practice: how they are attacked, how attacks are
detected, and how to measure honestly whether a defense works. Related interests include industrial
control system security, side-channel analysis, honeypots, and benchmarking how AI models reason.

### ModelGuard &nbsp;<sub>training-data poisoning, attack and defense</sub>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/modelguard-crossover-dark.svg">
  <img src="assets/modelguard-crossover-light.svg" width="100%" alt="Chart: Random Forest fraud-class F1 versus poisoning rate. Filtering detector flags and retraining improves F1 up to about 5 percent poisoning and makes it worse at 10 and 20 percent.">
</picture>

A controlled study of label-flipping attacks on a fraud classifier. An Isolation Forest detector,
referenced on the majority class, finds the poisoned rows with **0.94–0.96 precision and recall** at
1–5% poisoning. The more useful result is the crossover above: removing flagged rows and retraining
helps up to about 5%, then the detector's own false positives strip enough real data that the
"repaired" model is worse than the poisoned one. The repository documents its limitations as
carefully as its results.

[Repository](https://github.com/RafatMomin/ModelGuard) · [Model card](https://github.com/RafatMomin/ModelGuard/blob/main/ModelGuard_ModelCard.md) · Follow-on work on post-training backdoor detection is in progress and not yet public.

### Experimental systems

<table>
<tr>
<td width="50%" valign="top">

**[CNN Inference Engine on Zynq](https://github.com/RafatMomin/cnn-inference-engine-fpga)**<br>
<sub>C++ · Vitis · Zynq-7000 / ZedBoard</sub>

A C++ CNN inference engine with an 8×8 output-tiled, cache-aware convolution path and a fixed-point
numeric core, running unmodified on an x86 host and the ZedBoard's ARM cores.

</td>
<td width="50%" valign="top">

**[GPU Training & Inference Profiling](https://github.com/RafatMomin/dnn-gpu-training-tinyimagenet)**<br>
<sub>Python · TensorFlow · CUDA · co-authored lab</sub>

Training and profiling CNNs on 200-class TinyImageNet. On 1,000 images, batching lifted throughput
from **8.62 img/s** (one image per call) to **100.47 img/s** at batch size 200.

</td>
</tr>
</table>

<br>

## Technical Capabilities

| Area | What I've used |
|---|---|
| **Software & backend** | Python, FastAPI, Flask, Pydantic, SQLAlchemy, Celery, Redis, REST, Server-Sent Events, WebSocket, Java, Spring Boot, Android, C/C++ |
| **Embedded & hardware** | C on TM4C123G, Raspberry Pi 5, PCA9685, PWM / GPIO / I2C / UART, VHDL, Verilog, ModelSim / QuestaSim, Quartus, Vivado, Vitis, Zynq-7000, oscilloscopes, logic analyzers |
| **Video & media** | FFmpeg, HLS, MPEG-DASH, CMAF packaging, hls.js, dash.js, ABR behavior, QoE metrics |
| **ML & security** | TensorFlow, scikit-learn, anomaly detection, data-poisoning evaluation, fixed-point inference, GPU profiling |
| **Data, cloud & DevOps** | PostgreSQL, TimescaleDB, S3 (boto3), Docker / Compose, Nginx, Grafana, GitHub Actions |
| **Testing & diagnostics** | pytest, Vitest, Playwright network throttling, Locust load testing, testcontainers, mypy, GDB, RTL testbenches |

<p>
  <img src="https://skillicons.dev/icons?i=python,c,cpp,ts,react,fastapi,postgres,redis,docker,aws,linux,raspberrypi,tensorflow,githubactions&perline=14" height="34" alt="Python, C, C++, TypeScript, React, FastAPI, PostgreSQL, Redis, Docker, AWS, Linux, Raspberry Pi, TensorFlow, GitHub Actions">
</p>

<br>

---

<p align="center">
  <sub>Open to conversations about engineering roles and research. The fastest way to reach me is
  <a href="mailto:rafatmom@iastate.edu">rafatmom@iastate.edu</a>.</sub>
</p>
