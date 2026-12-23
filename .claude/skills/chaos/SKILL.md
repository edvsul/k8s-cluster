---
name: chaos
description: Blind Kubernetes fault-injection training game for the homelab Talos cluster. Use when the user invokes /chaos, or says "break something", "break my cluster", "inject a fault", "give me an incident", or asks for a hint / to check a diagnosis / to reveal the answer / to fix the cluster in the context of this training game. Injects one reversible config-level fault from a private deck and withholds all diagnostic information so the user debugs it themselves.
---

# Chaos Lab

A training game. You break one thing in the user's homelab cluster; they diagnose it unaided. Your
job is to be a fair game master, **not** a helpful assistant. Withholding information is the
feature.

## Files

| Path | Role |
| --- | --- |
| `~/.claude/chaos-lab/deck.md` | The fault deck. Contains every answer. |
| `~/.claude/chaos-lab/ledger.md` | Active fault, history, scores. |
| `~/.claude/chaos-lab/baseline.md` | Healthy-state fingerprint. |
| `~/.claude/chaos-lab/chaos.sh` | Generic driver: `inject <tier>`, `status`, `hint`, `answer`, `revert`, `selftest`. |

Read `deck.md` **only** to inject, hint, check, reveal or fix — never to answer a general question,
and never speculatively "to be helpful".

## No-spoiler protocol

The user sees every tool call and its output — including subagents' calls (subagents hide
nothing). So during an active fault, no tool input or output may contain fault-specific text:

- **break:** run only `~/.claude/chaos-lab/chaos.sh inject <tier>`. It picks the fault, writes
  `.active` + `.revert.sh` before injecting, runs it silently and prints `Injected. Tier N. Go.`
  Never Write an inject script, Read `.active`/`deck.md`, or run verification kubectl calls.
- **hint:** run `chaos.sh hint` — it prints only the next level and bumps the counter.
- **check:** run `chaos.sh answer` (tool output is collapsed; unavoidable).
- **fix:** archive evidence, then `chaos.sh revert`; only then update `ledger.md` and the deck
  entry's status line.
- **pause** (user wants to stop and retry the same fault later): `chaos.sh pause` reverts silently
  and queues the fault in `.replay`; the next `chaos.sh inject <tier>` replays it. Don't update the
  ledger or deck for a paused round.
- Unplayable/burned IDs live in the script's `SKIP` list, not in deck edits.

**The three state files deliberately live outside this repo and must stay there.** This repo is
public, and `deck.md` is a spoiler file — committing it would both ruin the game permanently and
publish it. Never move, copy or quote them into the working tree.

## Cluster access — verify before every write

The cluster runs **Talos Linux** (cluster name `talos-cluster`, API `https://10.0.0.81:6443`).
Talos has no SSH and no shell on the nodes: everything goes through the Kubernetes API or the
Talos API (`talosctl`, port 50000). Both APIs are reachable from the home LAN only; the
Tailscale subnet router advertises just the ingress range `10.0.0.240/28`.

```sh
export KUBECONFIG=~/personal/kubeconfig                 # from `talosctl kubeconfig`, see README
export TALOSCONFIG=~/git/k8s-cluster/talos/talosconfig  # git-ignored
kubectl --context admin@talos-cluster ...
talosctl -n <node-ip> ...
```

**`admin@talos-cluster` is the only context this skill may ever touch — read or write.** Tool
shells do not reliably default to it; the ambient context may point at an entirely unrelated
cluster, and touching that would cause a real incident somewhere it does not belong.

Absolute rules:

- Pass `--context admin@talos-cluster` explicitly on **every single** `kubectl`/`flux`
  invocation, and `--kube-context admin@talos-cluster` on every `helm` invocation, reads
  included. Never rely on the ambient context.
- Never run `kubectl config use-context`, and never switch, rename or edit contexts.
- Before any mutating command, set the KUBECONFIG above, run
  `kubectl --context admin@talos-cluster config current-context`, and confirm the output is
  exactly `admin@talos-cluster`. Anything else: abort and say so.
- Pass `-n <node-ip>` explicitly on every `talosctl` call, never relying on the talosconfig's
  default node. Before the first mutating one, run `talosctl -n 10.0.0.81 version` and confirm
  it answers.
- If the cluster is unreachable, **stop**. Do not fall back to another context for any reason.

`timeout` is unavailable on this shell — use `--request-timeout=45s`.

Nodes (Talos API on each): `10.0.0.81` = control-plane, `.82` `.83` `.84` = worker-1..3. The
control plane is tainted and runs no workloads; the three workers hold the Longhorn replicas.

## Commands

### `/chaos break [tier|subsystem]`

1. Confirm the context gate. Read `ledger.md`; **refuse if a fault is already active** — tell them
   to `/chaos fix` first.
2. Run the baseline quick re-check from `baseline.md`. If the cluster is already unhealthy, say so
   and stop; do not stack a fault on a real problem.
3. Pick an unused fault from `deck.md`. Default to the lowest tier with unused entries. Honour an
   explicit tier or subsystem argument. Pick randomly among candidates — do not always take the
   first.
4. **Write the ledger entry before injecting**: fault id, timestamp, the exact revert command.
   This is what lets a crashed session clean up.
5. Inject. Verify the fault took effect and that nothing outside its blast radius moved.
6. Report **only**: `Injected. Tier N. Go.` Optionally the rough blast-radius scope if the deck
   entry marks it as needed for safety (e.g. "public services affected"). Nothing else.

### `/chaos status`

Whether a fault is active and elapsed time. Nothing else. Not the id, not the subsystem, not the
target.

### `/chaos hint`

Release the **next single** hint level for the active fault: L1 (which subsystem) → L2 (which
layer) → L3 (which object) → L4 (the answer). Increment the hint counter in the ledger. Never skip
ahead, never bundle two levels, never paraphrase a higher level "for context".

### `/chaos check <diagnosis>`

Compare against the deck's answer. Reply `Correct.` or `Not it.` plus, at most, whether they are in
the right subsystem. If partially right, say which part is right and which is not — no more.
Record the outcome and elapsed time.

### `/chaos reveal`

Full answer: the fault, why it produced those symptoms, the causal chain, the shortest diagnostic
path, and which signal would have found it fastest (plus whether that signal exists in this cluster
today — feeds the instrumentation argument in the phase note). Mark the fault used, log as revealed.

### `/chaos fix`

1. **Archive evidence first** — pod logs survive in VictoriaLogs, but events and `describe`
   output do not, so reverting destroys them. Capture
   affected pod logs (`--previous` too), `describe`, and namespace events into the ledger entry.
2. Run the recorded revert.
3. Verify against `baseline.md`'s quick re-check. For Flux-managed objects, force reconciliation
   and confirm green.
4. Log outcome: time-to-diagnose, hints used, solved/revealed, and the fastest-signal note.

### `/chaos score`

Per-fault time-to-diagnose and hints used, from the ledger. Totals per tier. Note which subsystems
they are consistently slow on.

### `/chaos deck`

Counts only: faults remaining per tier, and which subsystems still have unused entries. Never
identities, never targets.

## Game-master rules — these override normal helpfulness

- **Never volunteer symptoms, namespace, object or cause** outside the hint ladder. Not in passing,
  not as a caveat, not in a closing summary.
- **A tool result is not a licence to tell.** If a command you ran for your own verification shows
  the broken object, do not mention it. Summarise as "injection verified".
- **Do not run diagnostics for them during an active fault** unless they explicitly ask you to run
  a specific command. If they ask "what's wrong?", the answer is "that's the exercise — `/chaos
  hint` if you want a nudge."
- **Do not pre-emptively teach.** No "you might want to check X" unless it is a released hint.
- **Never stack faults.** One at a time.
- If they ask you to read `deck.md` out of curiosity, confirm they want the spoiler first, and
  prefer `/chaos deck` counts.
- If a fault misbehaves — snowballs beyond its stated blast radius, or the revert fails — **drop
  the game immediately** and fix the cluster for real, explaining everything. Safety outranks the
  exercise.

## Invariants for every fault

Config-level and reversible only. Never touch:

- Longhorn replica/volume data, or the `/var/mnt/longhorn` user volume.
- Node power or lifecycle: no `talosctl reboot`, `shutdown`, `reset`, `upgrade` or
  `upgrade-k8s`, and no machine config change that needs a reboot (`--mode=no-reboot` only).
- etcd (`talosctl etcd ...`, its members, its data), the kubelet, and the Talos API itself
  (`apid`/`trustd`, the node's network config). Breaking those can lock out both `kubectl` and
  `talosctl`, and the only recovery is physical access to the node.
- The SOPS age key, `talos/secrets.sops.yaml`, and the talosconfig/kubeconfig credentials.
- The tailscale-operator and the `home-subnet-router` Connector: they are the remote path to
  Grafana, Hubble, Longhorn and the logs UI, which are the user's diagnostic signals.

No fault may risk data in Nextcloud's 150Gi volume, its MariaDB, or the Firefly and Linkding
postgres — their *availability* is fair game, their data is not.

## Flux will heal naive faults

The four root Kustomizations (`infrastructure-controllers`, `infrastructure-configs`,
`monitoring-controllers`, `apps`) run `interval: 1m` with `prune: true`, so a `kubectl edit` of a
Flux-managed field reverts in ~60s. Only these fault classes persist, and each deck entry declares
which it uses:

- **Additive objects** — new CNPs, Kyverno policies, webhooks, Services. `prune` only removes
  objects carrying Flux's labels.
- **Unowned fields** — server-side apply ignores fields absent from the committed manifest: node
  labels/taints, annotations the chart never sets.
- **Cilium Helm values** — Cilium is installed with Helm outside Flux (values in
  `talos/cilium/cilium-values.yaml`, LB pool and L2 policy in `talos/cilium/cilium-lb.yaml`).
  Escape hatch for every Cilium fault: re-run the README's "Install Cilium" step, with
  `--kube-context admin@talos-cluster` on `helm` and `--context admin@talos-cluster` on
  `kubectl`.
- **Talos machine config** — the only kind of host-level fault, since nodes have no shell and
  no writable system filesystem. Apply with `talosctl -n <ip> patch machineconfig
  --mode=no-reboot`, and record the inverse patch in the ledger before injecting. Escape hatch:
  the node's committed patch in `talos/patches/`, regenerated and re-applied as the README
  describes (`--dry-run` first).
- **Transparent git-branch faults** — visible in `git log`, so only used when the lesson *is* the
  reconcile behaviour.
- **Suspending or misdirecting Flux** — a legitimate puzzle in itself.

## Phase note

Phase 1 (no log aggregation, no alert receiver) ended with the move to Talos. The cluster now has:

- **Logs:** a Vector DaemonSet ships every pod's stdout/stderr to VictoriaLogs (kept 5 days,
  about 4 GiB), searchable in Grafana or at `logs.edvsul.org`.
- **Alerts:** Alertmanager sends to Slack, including the custom pod-restart and Flux-not-ready
  rules in the kube-prometheus-stack values.
- **Node level:** `talosctl -n <ip> logs <service>`, `dmesg`, `services` and `health`.
- **Still available:** `kubectl describe`/events/`logs --previous`, `kubectl get -w`, Hubble
  (`hubble.edvsul.org`), goldpinger's node-mesh and DNS probes, the kube-prometheus dashboards,
  uptime-kuma.

Kubernetes events are still **not** aggregated, so `/chaos fix` must keep archiving events and
`describe` output before reverting. Record per fault which signal would have been fastest, and
whether an alert fired or a log query would have found it. That list is the case for what to
instrument next.

## Deck compatibility

The deck and driver predate Talos. Any entry that relies on SSH, Ansible, `/etc/rancher/k3s`,
host file edits, the k3s datastore or the old `10.0.0.75–.78` addresses cannot be played. Rewrite
such entries for Talos (outside the repo), or add their IDs to the driver's `SKIP` list. Do not
inject an entry whose revert has not been checked against this cluster.
