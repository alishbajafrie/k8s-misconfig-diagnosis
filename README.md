# k8s-misconfig-diagnosis

Diagnosing Kubernetes deployment misconfigurations in a microservice app by combining logs with cluster state.

A small app runs on a local k3s cluster (k3d). I inject common misconfigurations one at a time, collect logs, events and object state, and compare two ways of finding the broken setting:

- **Rules**: match a runtime symptom (log pattern, event, pod status) and cross-check it against the live config to point at the exact field, e.g. `deployment/orders:containers[orders].env.REDIS_HOST`.
- **Learned model**: logistic regression on TF-IDF of normalised log/event templates plus pod state counts. It only sees runtime behaviour, not the config.

Most fault classes have two variants: "a" breaks a setting in one service, "b" breaks the same kind of setting in a different service or field. Training on "a" and testing on "b" shows whether the diagnosis generalises.

## App

```
loadgen -> frontend -> orders -> postgres
                          |
                          +----> redis (cache)
```

`frontend`, `orders` and `loadgen` share one Python image (`app/`) and log JSON to stdout. loadgen logs status and latency for every request, which is used as the user-facing symptom.

## Faults

| ID | Misconfiguration | Variant a | Variant b | Expected symptom |
|---|---|---|---|---|
| F00 | none (baseline) | - | - | - |
| F01 | Service targetPort != containerPort | orders Service | - | connection refused |
| F02 | wrong hostname in env var | orders REDIS_HOST | frontend ORDERS_URL | DNS resolution errors |
| F03 | wrong DB password in Secret | orders-db | - | auth failure, CrashLoopBackOff |
| F04 | memory limit too low | orders | frontend | OOMKilled |
| F05 | readiness probe wrong path | orders | frontend | pod never Ready |
| F06 | liveness probe wrong port | orders | - | repeated restarts |
| F07 | image tag does not exist | orders | frontend | ImagePullBackOff |
| F08 | Service selector != pod labels | orders Service | frontend Service | no endpoints |
| F09 | NetworkPolicy blocks DB | postgres | - | DB connection refused (k3s mostly rejects) |
| F10 | CPU limit too low | orders | frontend | high latency, probe timeouts |
| F11 | wrong port in a client setting | orders REDIS_PORT | frontend ORDERS_URL | connection timeouts, pods stay healthy |

Commands and ground truth for each fault are in `faults/faults.yaml`. App Deployments use `strategy: Recreate` so a bad config replaces the healthy pod instead of being hidden behind it during a rolling update.

## Setup (WSL2, Ubuntu 24.04)

Docker, kubectl and k3d:

```bash
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker $USER      # log out and back in afterwards
curl -LO https://dl.k8s.io/release/v1.31.0/bin/linux/amd64/kubectl
sudo install kubectl /usr/local/bin/kubectl && rm kubectl
curl -s https://raw.githubusercontent.com/k3d-io/k3d/main/install.sh | bash
```

Python environment:

```bash
sudo apt install -y python3-venv
python3 -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
pytest -q
```

Cluster and baseline:

```bash
k3d cluster create confdiag --agents 1
docker build -t demo-app:v1 app/
k3d image import demo-app:v1 -c confdiag
kubectl apply -f k8s/base/
kubectl -n demo wait --for=condition=available deployment --all --timeout=240s
kubectl -n demo logs deploy/loadgen --tail=5
```

I used an 8 GB / 4 CPU WSL2 VM (`.wslconfig`).

## Usage

```bash
confdiag list                                        # faults and ground truth
confdiag collect --fault F02 --variant a --runs 1    # one run
confdiag diagnose data/raw/F02-a/<run-id>            # diagnose one run
confdiag collect --all --runs 5                      # full dataset
confdiag evaluate                                    # metrics and plots in results/
```

Each run resets the namespace, waits for the baseline, injects the fault, observes for 120 s and saves a snapshot to `data/raw/<fault>-<variant>/<run-id>/`. A run takes about 4 minutes. Fault order is shuffled in each round.

Development runs (used while writing rules and features) are kept separate from the runs used for evaluation:

```bash
confdiag collect --all --runs 2 --data-dir data/dev
confdiag collect --all --runs 5
```

For v0.2 I froze the code first (tag `v0.2-eval`) and then collected the test runs in ten blocks of one run per scenario, with a different shuffle seed per block:

```bash
confdiag collect --all --runs 1 --seed 11 --data-dir data/test-v0.2   # ... up to --seed 20
confdiag evaluate --data-dir data/test-v0.2 --out-dir results/v0.2
```

Checking that the NetworkPolicy is enforced (F09):

```bash
kubectl apply -f faults/manifests/deny-postgres.yaml
kubectl -n demo exec deploy/frontend -- python -c "import socket; socket.create_connection(('postgres', 5432), timeout=3)"
kubectl -n demo delete networkpolicy deny-postgres
```

The second command should fail. On k3s it usually fails with "Connection refused" (the policy rejects), not a timeout.

## Evaluation

`confdiag evaluate` runs these experiments:

1. Rules on all runs: fault accuracy and localisation accuracy (exact config field).
2. Learned model, stratified k-fold on variant a, with three feature sets: logs only, Kubernetes state only, both.
3. Learned model trained on variant a and tested on variant b, and (from v0.2) trained on variant b and tested on variant a. For b to a, training uses all b runs plus the F00 baseline, and testing uses the a runs of faults that have a b variant.

From v0.2 the learned model also gives a ranked list of faults, so I report top-3 accuracy and MRR. Every accuracy has a 95% Wilson interval.

Outputs: `summary.md`, `metrics.json`, `per_run.csv`, confusion matrices and `top_features.json` in the output folder.

## Results (v0.2)

Code: tag `v0.2-eval`. 190 runs (19 scenarios x 10), collected in ten blocks after the code freeze and evaluated once. Several blocks were paused part way and finished later by running only the missing scenarios, so every scenario still has exactly 10 runs.

| Experiment | Method | n | Accuracy [95% CI] | Macro-F1 | Top-3 | MRR | Localisation |
|---|---|---|---|---|---|---|---|
| All runs | Rules | 190 | 1.000 [0.980, 1.000] | 1.000 | - | - | 1.000 |
| 5-fold CV, variant a | Logs only | 120 | 0.808 [0.729, 0.869] | 0.802 | 0.983 | 0.885 | - |
| 5-fold CV, variant a | K8s state only | 120 | 0.717 [0.630, 0.790] | 0.682 | 0.917 | 0.824 | - |
| 5-fold CV, variant a | Logs + K8s | 120 | 1.000 [0.969, 1.000] | 1.000 | 1.000 | 1.000 | - |
| Train a, test b | Logs only | 70 | 0.471 [0.359, 0.587] | 0.335 | 0.643 | 0.593 | - |
| Train a, test b | K8s state only | 70 | 0.714 [0.600, 0.807] | 0.625 | 0.857 | 0.798 | - |
| Train a, test b | Logs + K8s | 70 | 0.900 [0.808, 0.951] | 0.808 | 1.000 | 0.950 | - |
| Train a, test b | Rules | 70 | 1.000 [0.948, 1.000] | 1.000 | - | - | 1.000 |
| Train b, test a | Logs only | 70 | 0.286 [0.193, 0.401] | 0.184 | 0.700 | 0.527 | - |
| Train b, test a | K8s state only | 70 | 0.857 [0.757, 0.921] | 0.810 | 1.000 | 0.905 | - |
| Train b, test a | Logs + K8s | 70 | 0.929 [0.843, 0.969] | 0.924 | 1.000 | 0.964 | - |
| Train b, test a | Rules | 70 | 1.000 [0.948, 1.000] | 1.000 | - | - | 1.000 |

Per fault in the transfer experiments (10 runs each):

| Fault | a to b: K8s only | a to b: Logs + K8s | b to a: K8s only | b to a: Logs + K8s | Rules (a and b) |
|---|---|---|---|---|---|
| F02 wrong hostname | 0/10 (all F01) | 3/10 (rest F01) | 0/10 (all F11) | 10/10 | 20/20 |
| F04 memory limit | 10/10 | 10/10 | 10/10 | 10/10 | 20/20 |
| F05 readiness probe path | 10/10 | 10/10 | 10/10 | 10/10 | 20/20 |
| F07 image tag | 10/10 | 10/10 | 10/10 | 10/10 | 20/20 |
| F08 Service selector | 10/10 | 10/10 | 10/10 | 5/10 (rest F11) | 20/20 |
| F10 CPU limit | 10/10 | 10/10 | 10/10 | 10/10 | 20/20 |
| F11 wrong client port | 0/10 (all F01) | 10/10 | 10/10 | 10/10 | 20/20 |

![Rules, v0.2](results/v0.2/confusion_rules.png)
![Logs + K8s, 5-fold CV, v0.2](results/v0.2/confusion_cv_logs+k8s.png)

### What changed from v0.1

- F09 rule: it now fires when a client is refused or times out on a Service that still has ready endpoints, and a NetworkPolicy selects that Service's pods without allowing the client. This works for both drop and reject. All 10 F09 runs were correct (v0.1: 3/5).
- New fault F11, a wrong port in a client setting. I wrote its rule from two F11-a dev runs only and did not collect F11-b before the freeze, so F11-b (10/10) is the one fair generalisation test of the rules.
- 10 runs per scenario instead of 5, b to a transfer, top-3/MRR and confidence intervals.

### Notes

Logs and pod state still complement each other: on services seen in training, logs alone got 0.81, pod state 0.72, both 1.00.

With both signals the model carried over in both directions (0.90 and 0.93), and the right answer was always in its top 3. Logs alone did not (0.47 and 0.29). Training on b is worst for logs, because when frontend is the broken service it usually logs nothing.

F02-b still looks like F01: healthy pods and 502s. The combined model got 3/10. The frontend's DNS error ("Failed to resolve 'order'") is worded differently from the Redis DNS error it saw in training.

F11-b also looks like F01 from the pod side (K8s only 0/10), but with logs it was 10/10. F01 gives "connection refused" on port 5000, F11-b gives a connect timeout on port 5001. On k3s a connection to a port the Service does not have is dropped, not refused.

F08-a was the surprise in b to a: 5/10 with both signals, but 10/10 with pod state only, so the logs made it worse. When frontend's Service selector is wrong (F08-b, training), the error only shows up at loadgen and no app logs anything. When orders' selector is wrong (F08-a), frontend logs the same "connection refused" as in F01. The model never saw that message for F08, so it guessed F11 half the time. Where a fault sits in the call chain decides which service logs it.

In my F11-a dev runs, a wrong REDIS_PORT gave users 502s (92 of 221 requests), unlike a wrong REDIS_HOST (F02-a, all 200s). orders waits 1 s for Redis twice per request before falling back to Postgres, and frontend gives up after 2 s. A fallback only hides a failure if the failure is fast.

## Results (v0.1)

Code: tag `v0.1-eval`. 85 runs (17 scenarios x 5), collected in 5 shuffled rounds on my laptop (WSL2, 8 GB). I wrote and tuned the rules and features on a separate set of 34 dev runs, which are not included here.

| Experiment | Method | n | Accuracy | Macro-F1 | Localisation |
|---|---|---|---|---|---|
| All runs | Rules | 85 | 0.976 (83/85) | 0.969 | 0.975 (78/80) |
| 5-fold CV, variant a | Logs only | 55 | 0.782 | 0.770 | - |
| 5-fold CV, variant a | K8s state only | 55 | 0.818 | 0.816 | - |
| 5-fold CV, variant a | Logs + K8s | 55 | 1.000 | 1.000 | - |
| Train a, test b | Logs only | 30 | 0.367 | 0.217 | - |
| Train a, test b | K8s state only | 30 | 0.833 | 0.714 | - |
| Train a, test b | Logs + K8s | 30 | 0.900 | 0.796 | - |
| Train a, test b | Rules | 30 | 1.000 | 1.000 | 1.000 |

Localisation means the exact config field was named (fault runs only).

Variant b, per fault (all b variants break frontend):

| Fault | Logs only | K8s only | Logs + K8s | Rules |
|---|---|---|---|---|
| F02 wrong hostname (ORDERS_URL) | 1/5 | 0/5 | 2/5 | 5/5 |
| F04 memory limit | 0/5 | 5/5 | 5/5 | 5/5 |
| F05 readiness probe path | 5/5 | 5/5 | 5/5 | 5/5 |
| F07 image tag | 0/5 | 5/5 | 5/5 | 5/5 |
| F08 Service selector | 5/5 | 5/5 | 5/5 | 5/5 |
| F10 CPU limit | 0/5 | 5/5 | 5/5 | 5/5 |

![Rules](docs/figures/confusion_rules.png)
![Logs + K8s, 5-fold CV](docs/figures/confusion_cv.png)

### Notes

On services seen in training, logs alone got 0.78 and pod state 0.82. Using both got every run right.

Logs did not transfer to a different service. When frontend itself is broken (OOMKilled, missing image, CPU-starved) it logs very little, so the only log signal is loadgen failing to connect. The logs-only model labelled all of these F08. Pod state (OOMKilled, ImagePullBackOff, probe failures) looks the same whichever service is broken, so that part transferred.

F02-b was the hardest case. The frontend pod stays healthy and users get 502s, which from the pod side looks exactly like F01 (wrong targetPort), so K8s-only predicted F01 in all 5 runs. The log text is different (DNS failure vs connection refused), but in training the DNS error only came from the orders Redis client, not from frontend's HTTP client. The rules got it right because they pull the hostname out of the error and check that no Service with that name exists.

The rules missed F09 in 2 of 5 runs. I assumed a NetworkPolicy would drop packets and orders would log DB timeouts. On k3s the policy mostly rejects the connection, so orders logs "Connection refused", the same as a stopped database. Timeout lines per F09 run: 3, 2, 0, 0, 3. The three correct runs only worked because of a few unrelated timeouts. In the other two, the rules reported the readiness probe failure (orders /ready returns 503 when the DB is unreachable) as the cause.

With a wrong REDIS_HOST (F02-a) users still got HTTP 200, since orders falls back to Postgres. Only the logs show that anything is wrong.

### Changes made on the dev runs

- Start Postgres and Redis before the apps. Otherwise orders crash-looped at startup and the healthy baseline had restarts.
- DNS rule: inside the cluster the error is "No address associated with hostname", not "Name or service not known".
- Only count Warning events. Normal rollout events (ScalingReplicaSet, SuccessfulCreate, ...) showed how a fault was injected, not what it was. Dev K8s-only CV went from 0.91 to 0.73 after removing them.
- Mask access-log timestamps. The month name had become a feature.

## Related work

This project follows the idea in Falconf (Y. Kim, S. Suneja, Y. Choi, Y.-W. Kwon and B. Tak, ICDCS 2026, https://doi.org/10.1109/2575-8411.2026.00050). Falconf injects one contextual misconfiguration at a time into Spark, Hadoop and ZooKeeper, turns the failure logs into log-template sequences, and trains a two-stage transformer that ranks the likely misconfigured parameters. It uses logs only, needs a model per software, and its accuracy dropped on a newer Spark version when the log wording and the order of operations changed.

My project is much smaller and looks at a different layer: Kubernetes deployment config (Services, env vars, Secrets, probes, resource limits, image tags, NetworkPolicy) in a microservice app, where the broken setting and the symptom are often in different services. It adds pod state and Kubernetes events next to the logs, tests whether diagnosis carries over to a different service, and includes silent degradation cases. The learned model is a simple bag-of-templates classifier (TF-IDF and logistic regression) that ignores log order. I do not claim anything new over Falconf.

## Limitations

- One small app and one fault at a time.
- Faults are chosen by hand, so the distribution is not realistic.
- The rules read live config and the learned model does not, so they are not a like-for-like comparison.
- CPU-related faults are sensitive to load on the host.
- Most rules were written while looking at dev runs from all scenarios, including the b variants. So the rules score on variant b is not the same kind of generalisation test as the learned model, which never saw b. F11 is the exception (rule written from F11-a only).
- The v0.2 F09 rule was designed after seeing the v0.1 test failure. It was only scored on new runs, but the idea came from test data.
- The test sets are still small (10 runs per scenario; 70 per transfer direction), so one run changes accuracy by about 1.4 points.
- Two of the faults (F01 and F08-a) produce identical app logs, so they can only be told apart from Kubernetes state.

## Next steps

- More faults whose rules are written from variant a only, so the rules get a fair test on b.
- Two simultaneous faults.
- Log template mining (e.g. Drain) instead of regex normalisation.
- Ranking candidate config fields (top-k localisation).

## How this was built

I used an AI assistant for much of the code and for guidance. I set up the cluster, ran all the experiments and checked the results myself.

## Layout

```
app/                demo services and Dockerfile
k8s/base/           baseline manifests
faults/             fault catalogue and extra manifests
src/confdiag/       collector, parser, features, rules, model, evaluation
tests/              unit tests and an offline simulator
```
