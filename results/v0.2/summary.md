# Results (190 runs)

| Experiment | Method | n | Accuracy [95% CI] | Macro-F1 | Top-3 | MRR | Localisation |
|---|---|---|---|---|---|---|---|
| All runs | Rules | 190 | 1.0 [0.9802, 1.0] | 1.0 | - | - | 1.0 |
| CV variant a (5-fold) | Learned: logs_only | 120 | 0.8083 [0.7288, 0.8688] | 0.8024 | 0.9833 | 0.8847 | - |
| CV variant a (5-fold) | Learned: k8s_only | 120 | 0.7167 [0.6303, 0.7896] | 0.6822 | 0.9167 | 0.8236 | - |
| CV variant a (5-fold) | Learned: logs+k8s | 120 | 1.0 [0.969, 1.0] | 1.0 | 1.0 | 1.0 | - |
| Train a, test b | Learned: logs_only | 70 | 0.4714 [0.359, 0.5868] | 0.3346 | 0.6429 | 0.593 | - |
| Train a, test b | Learned: k8s_only | 70 | 0.7143 [0.5995, 0.8068] | 0.625 | 0.8571 | 0.7976 | - |
| Train a, test b | Learned: logs+k8s | 70 | 0.9 [0.8077, 0.9507] | 0.8077 | 1.0 | 0.95 | - |
| Train a, test b | Rules | 70 | 1.0 [0.948, 1.0] | 1.0 | - | - | 1.0 |
| Train b, test a | Learned: logs_only | 70 | 0.2857 [0.1932, 0.4005] | 0.1837 | 0.7 | 0.5269 | - |
| Train b, test a | Learned: k8s_only | 70 | 0.8571 [0.7566, 0.9205] | 0.8095 | 1.0 | 0.9048 | - |
| Train b, test a | Learned: logs+k8s | 70 | 0.9286 [0.8434, 0.9691] | 0.9238 | 1.0 | 0.9643 | - |
| Train b, test a | Rules | 70 | 1.0 [0.948, 1.0] | 1.0 | - | - | 1.0 |

Rules give one answer, so they have no top-3 or MRR. CI = 95% Wilson interval for accuracy.
