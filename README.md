# wids-docs

Documents for the WIDS project (wnda-system): design notes, data flows and
evaluation reports. Every page is a self-contained HTML file.

When GitHub Pages is enabled (Settings → Pages → Deploy from branch `main`, folder `/`),
the pages render at `https://wnda-system.github.io/wids-docs/`.

| Page | What it covers |
|---|---|
| [detector-a/flow.html](detector-a/flow.html) | Data flow of detector A (unsupervised): live scoring, hourly retrain, Brain Power |
| [detector-a/models.html](detector-a/models.html) | How each model works: the ensemble in use and the close alternatives |
| [detector-a/model-comparison.html](detector-a/model-comparison.html) | How the unsupervised model was chosen: test design and results |
| [detector-a/performance-anomalies.html](detector-a/performance-anomalies.html) | Can detector A flag Wi-Fi performance anomalies? Real-data check and simulated injection results |
| [detector-a/complexity.html](detector-a/complexity.html) | Performance and complexity of the unsupervised pipeline: capture, live scoring, hourly retrain; the ARP seed bottleneck |
| [edge/summary.html](edge/summary.html) | Edge sensor overview: status of detectors A, B, LightGBM and C, performance, next steps |
| [edge/live-performance.html](edge/live-performance.html) | Real-world performance on the sensor: decision lag, lost seconds, alerts per day, CPU/RAM, before and after the ARP seed fix |
| [edge/performance.html](edge/performance.html) | Edge sensor performance with A + B + LightGBM: CPU, RAM, disk, the RAM growth and its fix |
| [edge/test-plan.html](edge/test-plan.html) | Test plan for 7 attack types and 5 performance anomaly types on the edge sensor |

Code lives in [wids-edge](https://github.com/wnda-system/wids-edge) (branch `poc-mo`, `POC_Mo/mo_app`).
