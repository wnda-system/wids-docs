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
| [edge/summary.html](edge/summary.html) | Edge sensor overview: status of detectors A, B, LightGBM and C, performance, next steps |
| [edge/performance.html](edge/performance.html) | Edge sensor performance with A + B + LightGBM: CPU, RAM, disk, the RAM growth and its fix |

Code lives in [wids-edge](https://github.com/wnda-system/wids-edge) (branch `poc-mo`, `POC_Mo/mo_app`).
