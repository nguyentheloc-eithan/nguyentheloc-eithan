<img src="./m2-2.png" width="100%" alt="Illustration of Nguyen The Loc at his desk" />

# Nguyen The Loc (Eithan)

**Software Engineer: Full-Stack, Embedded Systems, AIoT**

<img align="right" alt="Illustration of Nguyen The Loc working at a C-UAS console" width="400" src="./s2.png" />

I build systems that run from the device to the dashboard: embedded hardware, the backend services behind it, and the web and mobile apps people use to operate it.

My work covers:

- Command and control (C2) platforms for counter-drone defense
- Distributed and multi-tenant backends
- Web and mobile applications
- IoT, RF and hardware integration
- Computer vision and AIoT

[LinkedIn](https://www.linkedin.com/in/loc-nguyen-the-87a98120b/)

<br clear="all" />

## Current Work

**C-UAS Command and Control**<br />
Software platforms for Counter-Unmanned Aircraft Systems, integrating multiple device types and real-time data streams.<br />
<sub>Go (Echo), React, Next.js, TypeScript, PostgreSQL, SQLite, SAPIENT, gRPC, MQTT, REST, SSE</sub>

**AIoT and Embedded Systems**<br />
Sensors, actuators and computer vision, connected to cloud and backend services.<br />
<sub>C, C++, Python, OpenCV, M5Stack, MQTT</sub>

## Measured Results

From my computer vision lab, [cv-playground](https://github.com/nguyentheloc-eithan/cv-playground). Each result links to how it was measured, including what does not work yet.

| Result | How |
| --- | --- |
| **7x faster drone detection**<br />About 315 ms to 41-46 ms per full-HD image | Moved the C++ service from CPU to the Apple GPU and Neural Engine. Times include HTTP and JPEG decoding. [Benchmark](https://github.com/nguyentheloc-eithan/cv-playground/blob/main/cores/object-detection/models/benchmarks/README.md) |
| **45% fewer false positives in the iPhone model**<br />31 to 17, with the same recall | Compared four Core ML exports by input size and precision, scored on a Mac with a 514-frame test set. [Benchmark](https://github.com/nguyentheloc-eithan/cv-playground/blob/main/cores/object-detection/models/benchmarks/README.md) |
| **12 of 13 staged falls caught**<br />3 false alarms in 19 daily activities | Tuned the fall rule on half of a public dataset, then scored it once on clips kept aside. [Evaluation](https://github.com/nguyentheloc-eithan/cv-playground/blob/main/docs/content/pond-guard/training-and-evaluation.md) |
| **0 invented values**<br />across 23 device documents | Tested the rule-based document reader against hand-written answers, and against a local LLM. [Comparison](https://github.com/nguyentheloc-eithan/cv-playground/blob/main/docs/content/device-hub/model-comparison.md) |

## Architecture

Four products share four AI engines. Each engine is its own service with a documented HTTP contract, so a model can be replaced without changing the product.

```mermaid
flowchart LR
    UAV["<b>UAV Defense</b><br/>web console"]
    IOS["<b>UAV Defense for iPhone</b><br/>Swift, fully on the device"]
    POND["<b>Pond Guard</b><br/>web and Flutter app"]
    SOL["<b>Solavis</b><br/>web and Flutter app"]
    HUB["<b>Device Hub</b><br/>web"]

    OD["<b>Object detection</b><br/>C++, ONNX Runtime"]
    PE["<b>Pose estimation</b><br/>Python, YOLO26"]
    FR["<b>Face recognition</b><br/>Python, OpenCV"]
    DA["<b>Document analysis</b><br/>Python, optional local LLM"]

    IOS -. "Core ML export" .- OD
    UAV -- HTTP --> OD
    POND -- HTTP --> OD
    POND -- HTTP --> PE
    SOL -- HTTP --> FR
    HUB -- HTTP --> DA
```

Engine source: [object detection](https://github.com/nguyentheloc-eithan/cv-playground/tree/main/cores/object-detection), [pose estimation](https://github.com/nguyentheloc-eithan/cv-playground/tree/main/cores/pose-estimation), [face recognition](https://github.com/nguyentheloc-eithan/cv-playground/tree/main/cores/face-recognition), [document analysis](https://github.com/nguyentheloc-eithan/cv-playground/tree/main/cores/document-analysis). The repository has more than 350 automated tests in Python, C++, Swift and Dart.

## Selected Projects

### [UAV Defense](https://github.com/nguyentheloc-eithan/cv-playground/tree/main/apps/uav-defense)

Detects drones in images and video, and tells them apart from birds, airplanes and helicopters.

- Benchmarked five pretrained detectors and chose the strongest on small, distant drones
- Runs two models on every iPhone camera frame, with no server, so video never leaves the phone
- Confirms a drone over several frames before it raises the alarm

<sub>C++, Swift, Python, CMake, YOLO26, ONNX Runtime, Core ML | Status: early development</sub>

### [Solavis](https://github.com/nguyentheloc-eithan/cv-playground/tree/main/apps/solavis)

A gate camera and face register, designed from the solar-powered enclosure to the cloud backend, web and mobile apps.

<table>
<tr>
<td width="50%"><img src="https://raw.githubusercontent.com/nguyentheloc-eithan/cv-playground/main/apps/solavis/project-info-porfolio/assets/3d/3d-exploded.png" alt="Exploded design render of the Solavis solar gate camera" /></td>
<td width="50%"><img src="https://raw.githubusercontent.com/nguyentheloc-eithan/cv-playground/main/apps/solavis/project-info-porfolio/assets/customer-app/06-reports-light.png" alt="Solavis web app, visitor reports with demo data" /></td>
</tr>
<tr>
<td align="center"><sub>Camera design render, generated from code</sub></td>
<td align="center"><sub>Web app with demo data</sub></td>
</tr>
</table>

- Multi-tenant backend with role-based access and a tamper-evident security log
- Detects when a camera is tilted, turned or covered, then locks it and alerts the owner
- Sends uncertain face matches to a person, and permanently deletes face data on request

<sub>Python, FastAPI, Flutter, Docker, SQLite | Status: software MVP tested with a simulated camera, hardware designed but not built</sub>

### [Pond Guard](https://github.com/nguyentheloc-eithan/cv-playground/tree/main/apps/pond-guard)

A garden pond safety monitor designed for one ordinary IP camera. It raises an alarm when a person falls, or when anything drops into the water.

- Combines body pose, water segmentation, object detection and motion rules
- Sends alarms to the web, the app and Telegram
- Runs inside the home network

<sub>Python, Flask, Flutter, OpenCV, RTSP | Status: first version, running on uploaded video</sub>

### [Device Hub](https://github.com/nguyentheloc-eithan/cv-playground/tree/main/apps/device-hub)

Reads a datasheet, register map or API spec, then reports how well the device can be integrated, what is missing and what to do next.

- Links every fact to the page it came from
- Suggests which driver to write first, and automations across devices
- Keeps documents on the computer

<sub>Python, Flask, JavaScript, Modbus, MQTT, OpenAPI, W3C WoT | Status: first version, reads documents only</sub>

## Technical Skills

| Area | Technologies |
| --- | --- |
| Languages | Go, Python, C++, C, TypeScript, JavaScript, Dart, Swift |
| Web and mobile | React, Next.js, Tailwind CSS, Flutter, Electron |
| Backend and data | Node.js, Echo, FastAPI, Flask, PostgreSQL, SQLite, MongoDB, Supabase |
| Embedded | M5Stack, sensors and actuators |
| Protocols | SAPIENT, gRPC, MQTT, REST, SSE, RTSP |
| AI and vision | OpenCV, TensorFlow, ONNX Runtime, Core ML, YOLO26 |
| Tools | Linux, Docker, CMake, Postman |
