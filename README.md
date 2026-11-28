# LEACH vs APTEEN - WSN Assignment (P22EC7023, 2026-27), Paper #13

Team: Manu S D (4PS24EC411), Nishanth M R (4PS24EC412),
      Nithin Raj M (4PS24EC413), Rohith G (4PS24EC415)
Guide: Chaithra K, Assistant Professor, Dept. of ECE, P.E.S. College of Engineering, Mandya

MATLAB simulation comparing LEACH (proactive) with APTEEN (hybrid: threshold-based
reactive + periodic) in a 100-node wireless sensor network.

## Files
    leach_vs_apteen.m     main MATLAB code (one file, run this)
    results/              figures (PNG) and tables (CSV) written by the run

## Requirements (MATLAB)
MATLAB R2016b or newer. No toolboxes needed. MATLAB Online also works.

## How to run
1. Put leach_vs_apteen.m in a folder and make it MATLAB's current folder.
2. In the Command Window type:

       >> leach_vs_apteen

   Full experiment: 20 independent runs plus a count-time sweep, about 2-5 minutes.
3. Quick test (2 runs, 1500 rounds):

       >> leach_vs_apteen(2, 2026, 1500)

   Arguments: leach_vs_apteen(nRuns, baseSeed, maxRounds, outDir)
   Defaults:  nRuns = 20, baseSeed = 2026, maxRounds = 8000, outDir = 'results'

## What you will see
* Command Window: progress lines, then two tables - MAIN RESULTS (FND, HND, LND,
  packets, energy per report, staleness, delay) and APTEEN COUNT-TIME SWEEP.
* Four figure windows: alive nodes vs round, residual energy vs round,
  cumulative packets at the base station, FND/HND vs count time.
* The same tables and figures are saved in the results folder
  (summary_main.csv, summary_tc_sweep.csv, fig_alive.png, fig_energy.png,
  fig_throughput.png, fig_tc_sweep.png).

## Model summary
* 100 nodes, 100 m x 100 m field, base station at (50, 150) m, E0 = 0.5 J,
  data packet 4000 bits, control packet 200 bits.
* First-order radio model: E_elec = 50 nJ/bit, E_fs = 10 pJ/bit/m^2,
  E_mp = 0.0013 pJ/bit/m^4, E_DA = 5 nJ/bit/signal.
* CH election: standard LEACH threshold, p = 0.05, epoch reset every 1/p rounds.
* LEACH: every node reports every round; the CH aggregates and sends one packet to the BS.
* APTEEN: a node reports if (value >= HT and change since last report >= ST)
  or (rounds since last report >= TC). Defaults HT = 45 C, ST = 2 C, TC = 10 rounds.
  The CH broadcast carries 64 extra bits. A CH with no incoming data sends nothing.
* Sensed temperature: ambient ~30 C plus random hot-spot events (+25 C, 25 m radius).
* Metrics: FND / HND / LND (rounds at first / half / last node death), packets delivered,
  energy per report, staleness (mean rounds since the BS last heard from a node), and
  round delay D = (largest number of transmitting members in a cluster + 1) x slot time,
  slot = 4000 bit / 250 kbit/s = 16 ms (clusters work in parallel).
* Every run uses seed baseSeed + run index, so results are reproducible.

## Limitations
Idealised MAC (no collisions), no sensing energy, lossless links, static nodes.
Staleness measures periodic-data freshness, not event-detection delay.
If a run reaches maxRounds with nodes still alive, its LND is recorded as the cap.

## Code link
(Add your GitHub / Drive link here before submission.)
