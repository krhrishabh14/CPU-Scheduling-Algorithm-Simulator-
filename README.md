# CPU Scheduling Algorithm Simulator

[![Python](https://img.shields.io/badge/Python-3.7+-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Status](https://img.shields.io/badge/Status-Active-brightgreen.svg)]()

A Python CLI simulator that implements and visualizes the core CPU scheduling algorithms taught in Operating Systems — built to actually *run* the scheduling logic with a console Gantt chart and full performance metrics for every workload.

## Table of Contents
- [Features](#features)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Usage](#usage)
- [CSV Format](#csv-format)
- [Algorithms Implemented](#algorithms-implemented)
- [System Design & Logic](#system-design--logic)
- [Metrics Explained](#metrics-explained)
- [Example Output](#example-output)
- [Roadmap](#roadmap)
- [Author](#author)
- [License](#license)

## Features
- **8 scheduling modes** across 6 algorithm families (preemptive and non-preemptive where applicable)
- **CSV batch input** or interactive manual entry
- **Console Gantt chart** renderer with aligned time markers
- **Full metrics:** per-process WT / TAT / RT, plus average WT, average TAT, average RT, throughput, and CPU utilization
- **Zero external dependencies** — pure Python standard library

## Project Structure
```text
CPU-Scheduling-Algorithm-Simulator-/
├── Scheduler.py          # Entry point / CLI — argument parsing, dispatch, output
├── fcfs.py               # First Come First Serve
├── sjf.py                # SJF (non-preemptive) + SRTF (preemptive)
├── priority.py           # Priority Scheduling (non-preemptive + preemptive)
├── round_robin.py        # Round Robin
├── mlq.py                # Multilevel Queue (fixed queue assignment)
├── mlfq.py               # Multilevel Feedback Queue (dynamic demotion)
├── gantt_chart.py        # Console Gantt chart renderer
├── metrics.py            # WT / TAT / RT + summary statistics
├── processes.csv         # Sample workload for testing
└── README.md

```

## Installation

Requires **Python 3.7+**, no external dependencies.

```bash
git clone [https://github.com/krhrishabh14/CPU-Scheduling-Algorithm-Simulator-.git](https://github.com/krhrishabh14/CPU-Scheduling-Algorithm-Simulator-.git)
cd CPU-Scheduling-Algorithm-Simulator-
python Scheduler.py --list

```

## Usage

```bash
# Discover all supported algorithms
python Scheduler.py --list

# Non-preemptive algorithms
python Scheduler.py --algo fcfs --file processes.csv
python Scheduler.py --algo sjf --file processes.csv
python Scheduler.py --algo priority --file processes.csv

# Preemptive variants
python Scheduler.py --algo sjf_p --file processes.csv
python Scheduler.py --algo priority_p --file processes.csv

# Round Robin / MLQ (require a time quantum)
python Scheduler.py --algo rr --quantum 4 --file processes.csv
python Scheduler.py --algo mlq --quantum 4 --file processes.csv

# MLFQ (per-level quantums, defaults to 4 8 12)
python Scheduler.py --algo mlfq --mlfq-quantums 4 8 12 --file processes.csv

# Manual entry instead of CSV
python Scheduler.py --algo fcfs --manual

# No --file given -> falls back to processes.csv automatically
python Scheduler.py --algo fcfs

```

## CSV Format

| Column | Required | Description |
| --- | --- | --- |
| `pid` | No | Process ID (auto-generated `P1`, `P2`... if omitted) |
| `arrival_time` | No | Time the process enters the ready queue (default `0`) |
| `burst_time` | Yes | Total CPU time required |
| `priority` | No | Lower number = higher priority (default `0`) |
| `queue` | No | Fixed queue level for MLQ / initial level for MLFQ (default `0`) |

```csv
pid,arrival_time,burst_time,priority,queue
P1,0,7,3,0
P2,1,5,1,0
P3,2,10,4,1
P4,3,3,2,0

```

*Headers are matched case-insensitively; `AT` / `BT` / `PR` / `Q` shorthand is also accepted.*

## Algorithms Implemented

| Flag | Algorithm | Preemptive | Selection Rule |
| --- | --- | --- | --- |
| `fcfs` | First Come First Serve | No | Earliest arrival |
| `sjf` | Shortest Job First | No | Smallest burst time among arrived processes |
| `sjf_p` | Shortest Remaining Time First (SRTF) | Yes | Smallest remaining time, re-evaluated every tick |
| `priority` | Priority Scheduling | No | Lowest priority number among arrived processes |
| `priority_p` | Priority Scheduling (Preemptive) | Yes | Lowest priority number, re-evaluated every tick |
| `rr` | Round Robin | Yes | FIFO queue, fixed time quantum per turn |
| `mlq` | Multilevel Queue | Yes | Strict priority across fixed, permanent queues |
| `mlfq` | Multilevel Feedback Queue | Yes | Strict priority across queues + dynamic demotion |

## System Design & Logic

* **Event-driven simulation** (`FCFS`, `SJF`, non-preemptive `Priority`) — the simulation clock jumps directly to each process's completion time.
* **Tick-driven simulation** (`SRTF`, preemptive `Priority`, `Round Robin`, `MLQ`, `MLFQ`) — the clock advances one time unit at a time, re-evaluating preemption on every tick.
* **Common output contract:** Every algorithm module returns:
```python
{
    "schedule": [(pid, start_time, end_time), ...],  # for the Gantt chart
    "processes": [Process, ...]                      # CT, TAT, WT, RT populated
}

```



## Metrics Explained

* **Waiting Time (WT)** = `Turnaround Time − Burst Time`
* **Turnaround Time (TAT)** = `Completion Time − Arrival Time`
* **Response Time (RT)** = `Time of first dispatch − Arrival Time`
* **Throughput** = `processes completed ÷ total elapsed time`
* **CPU Utilization** = `(total burst time ÷ total elapsed time) × 100`

## Example Output

```text
Gantt Chart:
      P1      P2       P3       P4     P5
  |---------|-----|----------|------|-------|
  0         8     12         21     26      32

Process Metrics:
   PID      AT      BT      CT     TAT      WT      RT
------------------------------------------------------
    P1       0       8       8       8       0       0
    P2       1       4      12      11       7       7
    ...

Summary:
  Average Waiting Time    : 11.40
  Average Turnaround Time : 17.80
  Average Response Time   : 11.40
  Throughput              : 0.1562 processes/unit time
  CPU Utilization         : 100.00%

```

## Roadmap

* [ ] Unit test suite (`pytest`) covering every algorithm against textbook Gantt charts
* [ ] `--compare` mode for side-by-side metrics comparison across all algorithms
* [ ] `--export csv/json` to save results for external analysis
* [ ] Colorized terminal Gantt chart (per-process ANSI colors)
* [ ] Aging support for Priority Scheduling to prevent starvation
* [ ] Multi-core / multi-CPU scheduling simulation

## Author

**Hrishabh Kumar** — B.Tech ECE (AKTU) | Systems, RTL & Embedded Engineering

* **GitHub:** [@krhrishabh14](https://github.com/krhrishabh14)
* **LinkedIn:** linkedin.com/in/hrishabh-kumar-01b941282

## License

This project is open-source and licensed under the **MIT License** — free to use, modify, and distribute.

```

```
