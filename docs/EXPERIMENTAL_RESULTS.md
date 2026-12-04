# Quantum experimental training results

Reported December 4, 2026 training receipts: two-qubit IBM Kingston, two-qubit IBM Fez and eight-qubit IBM Kingston. Each experiment contains 81 circuits at 1,000 shots per circuit, totaling 243 circuits and 243,000 competition shots. Calibration experiments are excluded from this count.

## Eight-qubit Kingston: ordinary XY4 vs coupling-aware candidate

| Idle interval (microseconds) | Relative bit-error reduction | Ordinary XY4 all-zero recoveries / 3000 | Candidate recoveries / 3000 |
|---:|---:|---:|---:|
| 20 | 43.61% | 1722 | 2017 |
| 60 | 64.78% | 244 | 1164 |
| 100 | 63.42% | 17 | 707 |

Unweighted mean relative bit-error reduction: 57.27%. At 100 microseconds the all-zero recovery ratio is 707/17 = 41.59. This is not a speedup or general computational fidelity metric.

## Two-qubit 100-microsecond comparison

| Backend | Ordinary XY4 all-zero recovery | Best retrospective candidate |
|---|---:|---:|
| Kingston | 46.27% | 69.73% |
| Fez | 35.27% | 54.90% |

Candidate selection and evaluation used training data; retrospective best results are exploratory. No frozen independent holdout is claimed. Provider receipt authentication and resource accounting remain incomplete.
