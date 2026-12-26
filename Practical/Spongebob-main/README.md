<div align="center">

<img src="assets/mascot.png" alt="Spongebob hammering away at a broken network simulation" width="420">

<img src="assets/logo.png" alt="Spongebob" width="640">

<img src="assets/subtitle.svg" alt="Network Impairment Simulator and Visualizer" width="640">

<img src="assets/core-live.svg" alt="Delay, jitter, packet loss" width="760">

</div>

<img src="assets/divider-live.svg" alt="" width="100%">

## What it is

**Spongebob** is a terminal tool for **Network Impairment Simulation: Delay, Jitter, and Packet Loss.**

You build a deliberately broken network path, send a flow of packets through it, and watch what the damage does. It measures **latency, jitter, packet loss, and throughput**, points at the hop that is causing trouble, animates the whole thing, and has a narrator that jokes about your network.

Everything else in this project (the visualizer, the narrator, Diagnose mode, export) sits on top of those three core ideas:

- **Delay:** every packet waits a set time at each hop.
- **Jitter:** that wait varies randomly from packet to packet.
- **Packet loss:** some packets are thrown away.

There is **no AI inside the software**. Everything is rules, math, and handwritten jokes.

<img src="assets/divider-live.svg" alt="" width="100%">

## Install

Spongebob needs **Python 3.11 or newer**. The easiest way is [pipx](https://pipx.pypa.io/), which installs command-line tools in their own isolated environment:

```
pipx install spongebob-cli
```

Then start it by typing:

```
spongebob
```

**No pipx yet?**

```
py -m pip install pipx
py -m pipx ensurepath
```

Close and reopen the terminal afterwards. If your default Python is older than 3.11, install a newer one from python.org and use it explicitly, for example `py -3.12 -m pipx install spongebob-cli`.

**Update or remove:**

```
pipx upgrade spongebob-cli
pipx uninstall spongebob-cli
```

**Run from source:**

```
git clone https://github.com/venkataramavinaybandla-crypto/Spongebob.git
cd Spongebob
pipx install .
```

The package is called `spongebob-cli` on PyPI, and the command you type is `spongebob`.

<img src="assets/divider-live.svg" alt="" width="100%">

## Quick start

```
spongebob                              # open the menu
spongebob scenarios                    # list the built-in scenarios
spongebob run tunnel-burst             # run a built-in scenario
spongebob run my-network.toml          # run your own scenario file
spongebob diagnose example.com         # probe a real host (asks you to confirm first)
spongebob --version
spongebob --help
```

<img src="assets/divider-live.svg" alt="" width="100%">

## The screens

| Screen | What it does |
|---|---|
| **Menu** | Pick Simulate, Visualize, Diagnose, Settings, or Quit. Keys: `s`, `v`, `d`, `n` (narrator on/off), `q`. |
| **Simulate** | Set **delay, jitter, and loss for every hop** (client, router, isp, server), plus the optional extras: bandwidth cap, queue limit, bursty loss. Run it, then read the metrics, findings, and narrator lines. |
| **Visualize** | A separate full-screen animation of the run. Packets flow along a pipe, drops shatter, a bandwidth cap narrows the pipe, and a diagnostic pulse sweeps the path and **stalls on the worst problem**. |
| **Diagnose** | Probe a real host and get the same metrics, findings, and animation. |
| **Settings** | Narrator on or off, and an optional plugin folder. Nothing is saved between sessions. |

**Visualize controls:** `Space` pause or resume, `+` and `-` change speed (0.25x to 8x), `R` restart, `P` run the diagnostic pulse, `Esc` go back.

<img src="assets/divider-live.svg" alt="" width="100%">

## Reading the numbers

- **Latency (delay):** how long a packet takes to arrive. Lower is better.
- **Jitter:** how much that time wobbles from packet to packet. Calls and games hate jitter even when the average delay is fine. See [Jitter outputs](#jitter-outputs) below, because "jitter" can mean more than one number.
- **Packet loss:** the share of packets that never arrived. Even a few percent hurts.
- **Throughput:** how much data actually got through per second.
- **Reordered:** packets that arrived out of order, which jitter can cause.

**Findings** turn those numbers into plain statements such as high delay, high jitter, packet loss, burst loss, bandwidth choke, or reordering. Each one is pinned to the hop that caused it and colored by severity.

| Finding | Warns at | Critical at |
|---|---|---|
| High delay (one-way) | over 150 ms | over 400 ms |
| High jitter (delay wobble at one hop) | over 30 ms | over 75 ms |
| Packet loss (at one hop) | over 1% | over 5% |
| Burst loss (consecutive packets lost) | 3 in a row | 8 in a row |
| Reordering | over 1% of packets | over 5% of packets |

<img src="assets/divider-live.svg" alt="" width="100%">

## Jitter outputs

Jitter is the easiest of the three core ideas to get wrong, so it gets its own section. The standards body that defined delay variation points out that "jitter" is used in different ways by different groups of people [2], so Spongebob reports it three separate ways and says which is which.

| What it is | Where you see it | How to read it |
|---|---|---|
| **Smoothed jitter estimate** | `jitter_ms` in `spongebob run`, the metrics panel, and exports | The RTP-style running estimate: after every packet it moves one sixteenth of the way toward the latest change in delay, in order of arrival [1]. It is a snapshot at the end of the run, so it wobbles a little. |
| **Mean absolute delay change** | `jitter_mean_abs_ms` in JSON exports | The plain average of "how much did the delay change from the previous packet". Steadier, and easy to check by hand. |
| **Per-hop wobble** | The `HIGH_JITTER` finding | The spread of the delay that one hop adds, so the blame lands on a hop instead of the whole path. Warns at 30 ms, critical at 75 ms. |

A real run, straight from `spongebob run crowded-wifi`:

```
sent=120 delivered=118 lost=2 loss_pct=1.7%
latency_ms: min=36.40 avg=101.44 max=173.85 p95=161.34
jitter_ms=41.41 reordered=77 throughput=45.86 kbps
[CRITICAL] REORDERING hop=path value=65.25 (threshold=5.00)
[WARN] HIGH_JITTER hop=router value=35.80 (threshold=30.00)
[WARN] PACKET_LOSS hop=router value=1.67 (threshold=1.00)
[Wobbles the Sea Cucumber] The metronome at router is tipsy: 35.8 ms jitter!
```

Read it like this: the router adds a wide spread of delay (the finding names the router), the whole path shows a smoothed jitter of 41 ms, and so much wobble that 65% of deliveries overtook another packet.

<div align="center">

<img src="assets/jitter-outputs.svg" alt="Three charts. Left: measured mean change in delay follows the theory line of two thirds of the configured jitter from 0 to 80 milliseconds. Middle: latency histogram for 20 milliseconds of jitter is flat between 80 and 120 milliseconds, as a uniform distribution should be. Right: packets arrive out of order only when the send interval is below 40 milliseconds." width="100%">

</div>

**Three things worth knowing:**

1. **The simple rule.** With jitter of plus or minus J ms on one hop, every packet's delay lands somewhere in a window of width 2J, evenly spread. The average change between neighbouring packets is then **2J/3**. Set J to 20 and you should see about 13.3 ms. You do (see [Proofs](#proofs)).
2. **Overtaking.** Jitter only reorders packets when the gap between sends is shorter than the delay window. With J = 20 the window is 40 ms: send a packet every 40 ms or slower and nothing overtakes, send faster and the `REORDERING` finding appears. Linux `netem` documents the same behaviour: large jitter reorders packets [10].
3. **Choosing the interval.** To measure pure jitter, use a send interval larger than 2J. To watch reordering happen, use a smaller one.

<img src="assets/divider-live.svg" alt="" width="100%">

## Proofs

A simulator is only useful if its numbers are true. These runs use the published `spongebob-cli` package, fixed seeds, and 20,000 packets, and compare the measured values with what probability theory predicts. **Reproduce all of them** with one script:

```
python -m venv .venv
.venv\Scripts\activate            # on macOS/Linux: source .venv/bin/activate
pip install spongebob-cli
python proofs/jitter_proof.py
```

**1. Jitter follows theory.** One hop with uniform jitter of plus or minus J, base delay 100 ms, one packet every 250 ms (so nothing overtakes).

| Configured J (ms) | Latency range (ms) | Mean abs delay change | Theory 2J/3 | Error | Smoothed estimate |
|---|---|---|---|---|---|
| 0 | 100.0 to 100.0 | 0.000 | 0.000 | n/a | 0.00 |
| 5 | 95.0 to 105.0 | 3.331 | 3.333 | -0.06% | 3.17 |
| 10 | 90.0 to 110.0 | 6.663 | 6.667 | -0.06% | 6.35 |
| 20 | 80.0 to 120.0 | 13.326 | 13.333 | -0.06% | 12.69 |
| 40 | 60.0 to 140.0 | 26.651 | 26.667 | -0.06% | 25.38 |
| 80 | 20.0 to 180.0 | 53.302 | 53.333 | -0.06% | 50.76 |

The latency never leaves the window set by the configured jitter, and the average change matches theory to within 0.1%.

**2. Overtaking depends on the send interval** (J = 20 ms, so overtaking can only start below 2J = 40 ms):

| Interval (ms) | Out of order | Smoothed estimate | Mean abs change (arrival order) | `REORDERING` finding |
|---|---|---|---|---|
| 5 | 53.5% | 11.55 | 14.29 | yes |
| 10 | 34.0% | 11.55 | 14.50 | yes |
| 20 | 12.5% | 12.47 | 13.93 | yes |
| 40 | 0.0% | 12.69 | 13.33 | no |
| 100 | 0.0% | 12.69 | 13.33 | no |
| 250 | 0.0% | 12.69 | 13.33 | no |

Overtaking appears exactly where theory says it can start, and once packets overtake, the measured jitter drifts away from the clean 13.33 ms value. That is why the section above tells you to pick the interval on purpose.

**3. The smoothed estimate is implemented correctly.** An independent re-implementation of the RFC 3550 formula, written separately from Spongebob's meter, gives **12.690308**, the same as Spongebob's **12.690308** to six decimals. Averaged over the whole run the estimate is 13.333, equal to theory. The final value alone can sit a few percent off because it is a snapshot of a moving average.

**4. The normal jitter model.** With a standard deviation of 10 ms: measured latency spread 9.98 ms; mean absolute change 11.213 ms against the theoretical 2σ/√π = 11.284 ms (-0.62%).

**5. Jitter adds up across hops.** Four hops, each with plus or minus 5 ms: measured spread 5.788 ms against theory √(4 × 25/3) = 5.774 ms (+0.26%). Every latency stayed inside 80 to 120 ms.

**6. Delay and loss are exact.** Hop delays of 5, 60, 15, and 20 ms with 5% loss at the router: minimum, average, and maximum latency are all **100.0 ms**. Loss measured **5.04%** against a configured 5%, inside the 95% interval of plus or minus 0.30. All 1,008 lost packets were charged to the `router`, the hop that was configured to drop them.

**7. Burst loss follows the Gilbert-Elliott model.** With a 0.05 chance of entering the bad state and 0.25 of leaving it: loss measured **16.70%** against the theoretical 16.67%, and the mean burst was **4.08** packets against the theoretical 4.00, over 1,639 bursts (the longest was 28).

**Software checks:**

- **127 automated tests** pass on the release commit, and the CI workflow runs them on **Python 3.11 and 3.12**.
- The published package was installed from PyPI into a **clean Python 3.12 environment**: `spongebob --version` printed `0.3.2` and the built-in scenarios ran.
- The same seed always gives the same result.

**What these do not prove:**

- They show that Spongebob **implements its model faithfully**, not that real networks behave like the model. Real delay is often correlated, and measurement studies find that simple loss models do not fit every path [8][9].
- Everything uses one fixed seed per row, so the tables show one run each. Change the seed and the last digits will move.
- Diagnose is a measurement of a real host, so it carries the limits listed in its own section.

<img src="assets/divider-live.svg" alt="" width="100%">

## Literature review

Spongebob stands on well-established networking measurement work. This is the background that each part of the tool relies on.

### How jitter, delay, and loss are defined

- **Delay and loss as measured quantities.** The IETF's IP Performance Metrics work defines one-way delay and one-way packet loss as quantities you can measure and report [3]. Spongebob's latency and loss figures follow the same idea: delay is measured per packet from send to arrival, and a packet that never arrives is lost.
- **Delay variation.** RFC 3393 defines IP packet delay variation as the difference in one-way delay between selected packets, and notes that the word "jitter" is used inconsistently [2]. That is the reason Spongebob reports more than one jitter number.
- **The RTP jitter estimator.** RFC 3550 defines interarrival jitter as a running estimate that moves one sixteenth of the way toward each new delay change, computed in order of arrival [1]. Spongebob's smoothed estimate uses exactly that formula.
- **How much delay is too much.** ITU-T G.114 gives guidance on one-way delay: up to about 150 ms is acceptable for most applications, and 400 ms is the upper bound for general network planning, although highly interactive tasks can suffer at much lower delays [4]. Spongebob's `HIGH_DELAY` thresholds (150 ms and 400 ms) come from these two numbers.

### How loss behaves in bursts

- Real losses tend to cluster. E. N. Gilbert modelled a burst-noise channel with two states, a good one and a bad one [5], and E. O. Elliott extended the idea [6]. The Gilbert-Elliott model has since been applied to packet loss in real-time Internet services [7].
- Measurements of real Internet paths support the idea that loss depends on what happened just before. Yajnik and colleagues analysed 128 hours of loss traces and found that a simple model fits some stretches, while others need models with longer memory [9]. Bolot's early study measured delay and loss on a real path with periodic probes [8].
- Spongebob offers both kinds: independent random loss, and the two-state Gilbert-Elliott model for bursts. Proof 7 shows it produces the loss rate and burst length the model predicts. The two-state model is a simplification, as [9] cautions.

### Existing tools

- **netem.** The Linux `netem` queue discipline, written by Stephen Hemminger, adds delay, jitter, loss, duplication, and reordering to real packets leaving a network interface [10]. Its documentation also notes it is limited by the kernel's timer granularity. It is the standard way to degrade a real link.
- **Mininet.** Mininet creates virtual networks on a single machine using lightweight OS-level virtualization, so unmodified applications can run on them [11].

### Where Spongebob fits

| | netem [10] | Mininet [11] | Spongebob |
|---|---|---|---|
| Works on | Real traffic on a Linux interface | Emulated hosts and switches on Linux | A packet-level model in plain Python |
| Needs | Linux and elevated privileges | Linux | Python 3.11 or newer on any system |
| Clock | Real time, limited by the kernel timer | Real time | Virtual time, so delays are exact and repeatable |
| Strength | Testing real applications | Prototyping whole networks | Learning, repeatable experiments, and seeing the damage |
| Main limit | Cannot run without a Linux kernel | Heavier setup | Simulates packets, does not carry real application traffic |

Spongebob is not a replacement for either tool. It is meant for understanding and demonstrating how delay, jitter, and loss behave: runs are reproducible, every number can be checked against theory, and a built-in visualizer and analyzer explain what went wrong and where.

### References

1. H. Schulzrinne, S. Casner, R. Frederick, V. Jacobson, "RTP: A Transport Protocol for Real-Time Applications," RFC 3550, IETF, July 2003.
2. C. Demichelis, P. Chimento, "IP Packet Delay Variation Metric for IP Performance Metrics (IPPM)," RFC 3393, IETF, November 2002.
3. G. Almes, S. Kalidindi, M. Zekauskas, "A One-way Delay Metric for IPPM," RFC 2679, and "A One-way Packet Loss Metric for IPPM," RFC 2680, IETF, September 1999.
4. ITU-T Recommendation G.114, "One-way transmission time," May 2003.
5. E. N. Gilbert, "Capacity of a Burst-Noise Channel," *Bell System Technical Journal*, vol. 39, no. 5, pp. 1253-1265, 1960. doi:10.1002/j.1538-7305.1960.tb03959.x
6. E. O. Elliott, "Estimates of Error Rates for Codes on Burst-Noise Channels," *Bell System Technical Journal*, vol. 42, no. 5, pp. 1977-1997, 1963. doi:10.1002/j.1538-7305.1963.tb00955.x
7. G. Hasslinger, O. Hohlfeld, "The Gilbert-Elliott Model for Packet Loss in Real Time Services on the Internet," *Proc. MMB*, 2008.
8. J.-C. Bolot, "End-to-end packet delay and loss behavior in the Internet," *Proc. ACM SIGCOMM '93*, pp. 289-298, 1993.
9. M. Yajnik, S. Moon, J. Kurose, D. Towsley, "Measurement and modelling of the temporal dependence in packet loss," *Proc. IEEE INFOCOM '99*, pp. 345-352, 1999. doi:10.1109/INFCOM.1999.749301
10. S. Hemminger, "Network Emulation with NetEm," Open Source Development Lab, April 2005, and the `tc-netem(8)` manual page.
11. B. Lantz, B. Heller, N. McKeown, "A network in a laptop: rapid prototyping for software-defined networks," *Proc. ACM HotNets-IX*, 2010. doi:10.1145/1868447.1868466

<img src="assets/divider-live.svg" alt="" width="100%">

## Scenarios

A scenario is a saved impairment setup. Spongebob ships with six:

| Name | What it models |
|---|---|
| `control-line` | A clean path with no impairments. Your baseline: it should report no findings. |
| `crowded-wifi` | An evening of busy Wi-Fi: heavy jitter and mild loss at one hop. |
| `tunnel-burst` | A train in a tunnel: packets lost in **bursts**. |
| `long-haul-orbit` | A very long path: high delay, little jitter. |
| `overloaded-uplink` | A bandwidth cap and a small queue that overflows. |
| `flaky-last-mile` | The final stretch drops random packets. |

Run one with `spongebob run <name>`, add `--seed N` to change the randomness, or load one from the Simulate screen.

Write your own as a small TOML file:

```toml
[scenario]
name = "my-network"
description = "A slow, shaky link"

[flow]
packets = 200
interval_ms = 20
size_bytes = 512
seed = 42

[[hop]]
name = "client"
delay_ms = 5
jitter_ms = 1
loss_pct = 0

[[hop]]
name = "isp"
delay_ms = 60
jitter_ms = 25
loss_pct = 3
```

Unknown or misspelled keys are **rejected with a clear message**, so a typo never silently runs with no jitter.

<img src="assets/divider-live.svg" alt="" width="100%">

## Diagnose mode

Diagnose measures a real host. It times TCP connections (and optionally the DNS lookup) to the target you type in.

```
spongebob diagnose example.com --port 443 --count 20 --interval-ms 200 --dns
```

- It shows exactly which host it will contact and **asks you to confirm every run**.
- It contacts **only** the single host and port you typed. It is not a port scanner: one port, one target, at most 200 probes, at least 100 ms between them.
- Results flow through the same meter, analyzer, narrator, and visualizer as a simulation.

**Honest limits:**

- Times are **round-trip**, not one-way.
- A TCP connection timeout is treated as lost, so **timeouts approximate packet loss**, they are not exact loss.
- Refused or unreachable connections are reported as "could not probe" and are **not** counted as loss.
- Throughput shows as n/a, and bandwidth and reordering findings are not available, because probes carry no data.

<img src="assets/divider-live.svg" alt="" width="100%">

## Export

Nothing is written unless you ask. Add `--export <path>` to `run` or `diagnose`, or use the Export button on a results screen. The format follows the file extension:

| Extension | You get |
|---|---|
| `.json` | Settings, metrics (including both jitter numbers), and findings (and every packet event with `--events`). |
| `.csv` | One row per packet: sequence, time, outcome, latency, and where and why it dropped. |
| `.md` | A readable report, including a **configured vs measured** table for delay, jitter, and loss. |

```
spongebob run tunnel-burst --export report.md
spongebob diagnose example.com --export-downloads md
```

Other options: `--events`, `--no-narrator`, and `--force` to overwrite an existing file. Without `--force` Spongebob refuses to overwrite. Diagnose can suggest a file in your **Downloads** folder, shows you the exact path first, and writes only after you confirm. Reports contain no timestamps, so the same inputs give identical files. Diagnose reports include the host you typed, so share them with care.

<img src="assets/divider-live.svg" alt="" width="100%">

## Plugins

Plugins are **data only**. A plugin is a folder containing a `plugin.toml` and data files. Spongebob **never imports or runs anything** from a plugin.

| Kind | Adds |
|---|---|
| `scenarios` | Extra scenarios, listed as `<plugin>/<scenario>`. |
| `jokes` | More narrator lines. They are added to the built-in ones and never replace them. |
| `theme` | Your own colors, checked for readable contrast. |

```toml
name = "my-pack"
version = "1.0"
kind = "scenarios"
description = "My extra scenarios"
```

Plugins load **only when you point at them**: `spongebob --plugins <folder>`, or the plugin folder setting in the app. To check a folder without running anything, use `spongebob plugins <folder>`. Spongebob never scans your computer for plugins. Packs are size-limited, unknown keys are rejected, and joke lines containing terminal escape codes are refused.

<img src="assets/divider-live.svg" alt="" width="100%">

## Outcome

Spongebob delivers what the brief asked for: a simulator that injects **delay, jitter, and packet loss** into a network flow, measures what actually happened, and reports it. The [proofs](#proofs) above show that the measured values match what was injected and what theory predicts. Around that core you choose how to break the network, and you get numbers, findings, an animation, a joke, and a report back.

<img src="assets/outcome.svg" alt="Chart of choices and results. You choose delay, jitter, packet loss, bandwidth cap, a scenario, or a real host. Spongebob's engine, meter and analyzer produce metrics, findings pinned to a hop, an animated visualizer, narrator lines, and an exported report." width="100%">

<img src="assets/divider-live.svg" alt="" width="100%">

## Privacy

- **No telemetry, no analytics, no update checks.**
- **Simulate makes zero network calls.**
- **Diagnose contacts only the host you typed**, after you confirm, and it keeps no history.
- Files are **read only from paths you type**, and **written only when you export**.
- Plugins are data-only and never executed.
- The only third-party runtime dependency is **Textual**, pinned to an exact version.

The source is small enough to audit. See [PRIVACY.md](PRIVACY.md) for the full statement. This is "as private as practical", not a claim of absolute privacy: Diagnose, by nature, sends probes to the host you choose.

<img src="assets/divider-live.svg" alt="" width="100%">

## Roadmap

- **Time-varying scenarios:** impairments that change during a run, like a train entering a tunnel.

<img src="assets/divider-live.svg" alt="" width="100%">

<img src="assets/details.svg" alt="Team 23. Subject: Computer Networks and Network Programming. Creator: Vinay Bandla (2520030437). Teammate: Revu Rohith Varma (2520030070). Guide: S. Madhavi." width="100%">

<img src="assets/footer.svg" alt="" width="100%">
