<div align="center">

# 🖥️ CPU Scheduler & Deadlock Detector
### ⏱️ Who gets the CPU next? 🔒 And what happens when everyone's stuck?

![Python](https://img.shields.io/badge/Python-3.7%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![OS](https://img.shields.io/badge/Operating_Systems-simulator-2c3e50?style=for-the-badge)

![Scheduling](https://img.shields.io/badge/scheduling-preemptive_priority_%2B_RR-e67e22?style=flat-square)
![Aging](https://img.shields.io/badge/aging-every_10_ticks-9b59b6?style=flat-square)
![Deadlock](https://img.shields.io/badge/deadlock-detect_%2B_recover-e74c3c?style=flat-square)
![No dependencies](https://img.shields.io/badge/dependencies-none-27ae60?style=flat-square)

**A tick-by-tick operating-system simulator: processes compete for the CPU, wait on I/O, grab and release resources, and when they deadlock, the simulator finds out and picks a victim.**

</div>

---

## 📊 See a real run

<p align="center">
  <img src="docs/gantt.png" alt="Gantt chart of the CPU timeline from a real run" width="100%">
</p>

This chart is drawn from the simulator's own Gantt output for the supplied `workload.txt`. You can see Round Robin slicing at **8 ticks**, **P0** jumping back in after I/O because of its higher priority, and **P4** (priority 18) finally getting the CPU once **aging** has lifted it.

---

## ✨ Features

| | Feature | Details |
| :---: | --- | --- |
| 🏆 | **Preemptive priority scheduling** | Priorities from **0** (highest) to **20** (lowest); a higher-priority arrival preempts the running process |
| 🔄 | **Round Robin** | Among ready processes at the same priority, with an **8-tick** quantum |
| 👴 | **Aging** | A ready process gains one priority level after every **10** waiting ticks, so nobody starves |
| 💾 | **I/O** | CPU bursts and I/O waits overlap; priority resets to its base value after I/O |
| 🔑 | **Resources** | Requests, releases, and blocking when instances aren't available |
| 🔍 | **Deadlock detection** | Uses available resources, current allocations, and pending requests |
| 🪓 | **Recovery** | Terminates the deadlocked process with the lowest current priority (ties: highest PID); its resources are released automatically |
| 📈 | **Reports** | Event log, text Gantt timeline, average waiting time, average turnaround time, deadlock report |

---

## 🚀 Run it

Python 3.7+, standard library only. From the repository root:

```sh
python scheduler.py
```

It reads `workload.txt`; edit that file to try a different workload.

### 🎬 What the event log looks like

```
[T=000] P0 scheduled (prio=0)
[T=010] AGING: P1 priority improved 2 -> 1
[T=015] P0 -> IO for 2 (ends at 17)
[T=017] PREEMPTION: Ready P0 (prio=0) preempts RUNNING P1
[T=035] Quantum Expired for P2
[T=053] P2 acquired R2x1
[T=058] P2 released R2x1
...
FINAL SYSTEM REPORT
  Average Waiting Time: 124.00
  Average Turnaround Time: 185.00

DEADLOCK REPORT
No deadlocks detected during simulation.
```

---

## ✍️ Writing a workload

The first line declares the resources as `[resource_id, total_instances]`. Every other line is one process:

```text
PID ARRIVAL_TIME PRIORITY CPU{commands} IO{duration} CPU{commands} ...
```

Inside a `CPU{...}` block:

| Command | Meaning |
| --- | --- |
| `10` | ⚙️ run on the CPU for 10 ticks |
| `R[1,2]` | 🔑 request 2 instances of resource 1 |
| `F[1,2]` | 🔓 free 2 instances of resource 1 |

**Example:**

```text
[1,10], [2,10]
1 0 2 CPU{10, R[1,1], 5, F[1,1]} IO{2} CPU{8}
```

Process 1 arrives at time 0 with priority 2, runs 10 ticks, takes one instance of resource 1, runs 5 more ticks, releases it, waits 2 ticks for I/O, then runs 8 more ticks.

⚠️ Use unique PIDs, declared resource IDs, priorities from 0 to 20, positive CPU durations, and valid releases. The parser doesn't fully validate these.

---

## 📏 How the numbers are measured

- ⏳ **Waiting time** counts time in READY queues only (not I/O, not resource-blocked time).
- 🔁 **Turnaround time** is finish time minus arrival time.
- ➗ Averages include processes terminated during deadlock recovery.

The supplied workload requests one instance at a time from pools of ten, with matching releases, so it's a **no-deadlock** example. To see recovery in action, write a workload where processes hold one resource and wait for another.

### 🚧 Limits

The simulator stops after **100,000 ticks**. That cutoff is silent, and unfinished processes count zero turnaround time, so averages from a run that hits the limit aren't completed-run statistics.

---

## 📁 Files

| File | Purpose |
| --- | --- |
| 🧠 `scheduler.py` | Input parser, process model, scheduler, resource management, reports |
| 📋 `workload.txt` | Supplied five-process workload with two resource types |
| 📊 `docs/gantt.png` | Gantt chart from a real run of `workload.txt` |

---

<div align="center">

**⚙️ Fair share for every process. Leave a ⭐ if it helped you understand scheduling!**

</div>
