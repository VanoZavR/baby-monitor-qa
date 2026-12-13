# baby-monitor-qa
QA portfolio for an IoT monitoring system: test cases, bug reports, API testing and test results.

# Baby Monitor — QA Portfolio

![QA](https://img.shields.io/badge/QA-Manual_Testing-2E7D32)
![Postman](https://img.shields.io/badge/API-Postman-FF6C37?logo=postman&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-iOS-555555)
![IoT](https://img.shields.io/badge/IoT-ESP32-blue)
![Status](https://img.shields.io/badge/Status-In_Progress-orange)

## About

This repository documents quality assurance activities
for a personal IoT baby monitoring system.

The project combines an ESP32-S3 device, a FastAPI
backend and a React Native mobile application.

The purpose of this portfolio is to demonstrate
practical software testing skills using a real
client-server system.

## System Architecture

```mermaid
flowchart LR
    A[ESP32-S3] --> B[FastAPI Backend]
    B --> C[Mobile Application]
    C --> B
    B --> A
    D[Postman] --> B
```

## Testing Scope

- Functional testing
- API testing
- Integration testing
- Mobile testing on iOS
- Exploratory testing
- Positive and negative testing
- Connection stability testing
- Defect investigation
- Retesting and regression checks

## Tools & Technologies

| Area | Tools |
|---|---|
| API Testing | Postman, Swagger |
| Backend | Python, FastAPI |
| Mobile | React Native, Expo, iOS |
| Embedded | ESP32-S3, Arduino IDE |
| Protocols | HTTP, HTTPS, WebSocket |
| Log Analysis | Serial Monitor, Render, Expo |
| Version Control | Git, GitHub |


## Portfolio Contents

| Section | Status |
|---|---|
| [Product Requirements](docs/requirements.md) | Draft |
| Test Plan | Planned |
| Test Checklists | Planned |
| Test Cases | Planned |
| [BM-001 — Audio Packet Loss](bug-reports/BM-001-audio-packet-loss.md) | Open / Needs retest |
| Postman Collection | Planned |
| Test Execution Reports | Planned |
| Automated API Tests | Planned |

## Documentation Language

The project overview is written in English.

QA documentation is maintained in Russian,
with English technical terminology where applicable.


## Historical Baseline Results

An earlier video-only baseline produced the
following results during development:

| Metric | Result |
|---|---|
| Successful uploads | 259 / 260 |
| Upload success rate | 99.62% |
| Average HTTP operation time | 384 ms |
| Video frame rate | Approx. 2.6 FPS |

These measurements describe an earlier baseline,
not the current experimental implementation.

## Project Status

Active development and testing.

Test documentation is being prepared from real
development observations and test executions.

## Privacy & Security

- No real Wi-Fi credentials
- No production access tokens
- No private video or audio recordings
- No personal or confidential test data
- Local or isolated test environments are preferred

## Related Projects

- [Baby Monitor Backend](https://github.com/VanoZavR/ecs)
- [QR Code Generator](https://github.com/VanoZavR/qr-generator)

## Author

Ivan Gauzer

QA Engineer candidate with a professional
engineering background.

[GitHub Profile](https://github.com/VanoZavR)
