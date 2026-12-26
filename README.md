# Congestion Control Simulation Package (ns-3 HPCC)

Reproduces baseline and tuning experiments comparing DCQCN, TIMELY, and HPCC across NSU Uni Cluster (10G/25G) and Multi-Plane (100G) networks.

## Prerequisites & 10G IntHeader Patch
HPCC ns-3 IntHop::Set originally supports {25G, 50G, 100G, 200G, 400G}. For 10G server links on uni_cluster, 10000000000lu was added to IntHop::lineRateValues[5] in:
- src/network/utils/int-header.h
- src/network/utils/int-header.cc
and rebuilt with ./waf build.

## Rerun Everything
```bash
cd /root/congestion-project
# 1. Generate uni_cluster topology (32 servers, 4 ToRs, 2 spines, 10G/25G)
python3 generate_topology.py --output topologies/uni_cluster.txt --servers 32 --leaves 4 --spines 2 --server-speed 10 --uplink-speed 25 --delay 1
# 2. Run 24 baseline experiments
python3 run_experiments.py --suite baseline --jobs 3
# 3. Run 27 fast tuning experiments (or --suite tuning for all 36)
python3 run_experiments.py --suite tuning_fast --jobs 3
# 4. Aggregate metrics and generate plots
python3 analyze_metrics.py
python3 plot_results.py
