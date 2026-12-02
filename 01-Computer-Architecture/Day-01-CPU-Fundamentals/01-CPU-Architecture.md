# Day 1 — Topic 1: CPU Architecture Fundamentals

## Learning objectives
- Understand modern CPU components and instruction execution.
- Distinguish packages, physical cores and logical CPUs.
- Calculate execution time, IPC, CPI and throughput.
- Inspect CPU topology and utilization using OS tools and Python.

## 1. What is a CPU?
A central processing unit is a programmable electronic circuit that executes instructions, performs arithmetic and logic, and moves data. The basic instruction lifecycle is fetch, decode and execute. Modern out-of-order processors extend this with branch prediction, register renaming, scheduling, speculative execution and retirement.

## 2. Modern CPU architecture

```mermaid
flowchart TD
 B[Branch prediction] --> F[Fetch / L1 instruction cache]
 F --> D[Decode]
 D --> R[Rename and allocation]
 R --> S[Scheduler / issue queue]
 S --> A[ALU]
 S --> P[FPU]
 S --> V[SIMD]
 S --> L[Load / store]
 A --> T[Retirement / reorder buffer]
 P --> T
 V --> T
 L --> T
 L <--> C[L1 data cache]
 C <--> H[L2 / L3 cache]
 H <--> M[Main memory]
```

This is a conceptual diagram, not an exact implementation of any particular processor. The reorder buffer tracks in-flight operations from allocation through retirement; the diagram simplifies those relationships.

| Component | Function | Performance relevance |
|---|---|---|
| Program counter | Tracks instruction address | Instruction flow |
| Decoder | Interprets instructions | Decode throughput |
| Branch predictor | Predicts control flow | Pipeline efficiency |
| Registers | Hold working operands | Fast operand access |
| ALU | Integer arithmetic and logic | Integer performance |
| FPU | Floating-point operations | Scientific workloads |
| SIMD | Vector operations | Data parallelism |
| Scheduler | Issues ready operations | Execution parallelism |
| Load/store unit | Handles memory operations | Memory performance |
| Reorder buffer | Tracks in-flight operations | Out-of-order execution and retirement |
| Cache | Holds copies of instructions and data | Access latency |
| MMU | Translates virtual addresses | Translation overhead |

## 3. Factory analogy

| Factory | CPU equivalent |
|---|---|
| Production order | Instruction |
| Production manager | Control logic |
| Raw materials | Input data |
| Assembly workers | Execution units |
| Nearby storage | Cache |
| Main warehouse | DRAM |
| Production line | Pipeline |
| Quality approval | Retirement |
| Production rate | Instruction throughput |

Fast workers cannot maintain production if materials are unavailable. Similarly, higher CPU frequency may offer little benefit when a workload is waiting for memory.

## 4. Package versus core versus thread

```mermaid
flowchart TD
 P[CPU package] --> C0[Core 0]
 P --> C1[Core 1]
 P --> C2[Core 2]
 P --> C3[Core 3]
 C0 --> T0[Thread 0]
 C0 --> T1[Thread 1]
 C1 --> T2[Thread 2]
 C1 --> T3[Thread 3]
 C2 --> T4[Thread 4]
 C2 --> T5[Thread 5]
 C3 --> T6[Thread 6]
 C3 --> T7[Thread 7]
 P --> H[Shared cache / interconnect]
```

A physical core contains execution resources. Simultaneous multithreading (SMT) allows multiple hardware threads to share a core's resources. Eight logical CPUs do not necessarily deliver the performance of eight physical cores. This example assumes two hardware threads per core; actual topology varies.

## 5. CPU performance equation

For an idealized single-thread workload with average frequency and CPI:

$$T = \\frac{N \\times CPI}{f} = \\frac{N}{IPC \\times f}$$

- N: retired instruction count
- CPI: cycles per retired instruction
- IPC: retired instructions per cycle
- f: average clock frequency in Hz
- T: CPU execution time in seconds (not necessarily wall-clock time)

IPC = 1/CPI when both use the same instruction and cycle counts. Throughput = IPC × frequency. Total cycles = instruction count × CPI.

### Worked example

| Parameter | CPU A | CPU B |
|---|---:|---:|
| Instructions | 6 billion | 6 billion |
| Frequency | 3 GHz | 4 GHz |
| IPC | 2.0 | 1.2 |
| Instructions/s | 6 billion | 4.8 billion |
| Execution time | 1 s | 1.25 s |

CPU A delivers 25% higher instruction throughput and takes 20% less time. Higher frequency alone does not guarantee better performance.

## 6. Practical lab: identify CPU architecture

### Windows PowerShell

```powershell
Get-CimInstance Win32_Processor | Select-Object Name, Manufacturer, NumberOfCores, NumberOfLogicalProcessors, MaxClockSpeed, L2CacheSize, L3CacheSize
```

### Linux / WSL

```bash
lscpu
lscpu -C
lscpu -e
cat /proc/cpuinfo
nproc
```

WSL may expose virtualized rather than complete physical topology. `nproc` reports processing units available to the current process.

### Python CPU information tool

Save as `code/cpu_info.py` if you want to run it separately.

```python
import platform
import os
import psutil


def get_cpu_info():
    print('=' * 50)
    print('CPU ARCHITECTURE INFORMATION')
    print('=' * 50)
    print(f'Operating System : {platform.system()}')
    print(f'Architecture     : {platform.machine()}')
    print(f'Processor        : {platform.processor()}')
    print(f'Physical Cores   : {psutil.cpu_count(logical=False)}')
    print(f'Logical CPUs     : {os.cpu_count()}')
    frequency = psutil.cpu_freq()
    if frequency:
        print(f'Reported Frequency: {frequency.current:.2f} MHz')
        print(f'Maximum Frequency : {frequency.max:.2f} MHz')
    print(f'CPU Utilization   : {psutil.cpu_percent(interval=1):.2f}%')
    print('\nPer Logical CPU Utilization:')
    for index, usage in enumerate(psutil.cpu_percent(interval=1, percpu=True)):
        print(f'CPU {index:02d}: {usage:.2f}%')


if __name__ == '__main__':
    get_cpu_info()
```

Install and run from the Day 1 directory:

```powershell
python -m pip install psutil
python code/cpu_info.py
```

Reported frequency is OS-dependent and may not represent instantaneous physical core frequency. The two utilization samples cover different intervals. This program does not measure hardware PMU counters.

### Record your observations

| Metric | Measured value |
|---|---|
| Processor model | Pending |
| Architecture | Pending |
| Physical cores | Pending |
| Logical CPUs | Pending |
| Reported frequency | Pending |
| Cache configuration | Pending |
| CPU utilization | Pending |

## 7. Learning resources

### Books
- Hennessy and Patterson, *Computer Architecture: A Quantitative Approach*, Chapter 1 (chapter numbering may vary by edition).
- Patterson and Hennessy, *Computer Organization and Design*.
- Brendan Gregg, *Systems Performance: Enterprise and the Cloud*.

### Courses and documentation
- [MIT Computation Structures](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/)
- [CMU Computer Architecture](https://www.ece.cmu.edu/~ece447/)
- [Onur Mutlu lectures](https://www.youtube.com/@OnurMutluLectures)
- [Intel Software Developer Manuals](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html)
- [Arm Developer Documentation](https://developer.arm.com/documentation)
- [Brendan Gregg Linux Performance](https://www.brendangregg.com/linuxperf.html)
- [psutil documentation](https://psutil.readthedocs.io/)

## 8. Knowledge assessment

1. A processor has eight physical cores and 16 logical CPUs, uniformly distributed. How many hardware threads per core?
2. Which component performs integer arithmetic?
3. A 3 GHz processor achieves IPC 2. What is its instruction throughput?
4. A workload executes 12 billion instructions at 3 GHz and CPI 0.5. What is its execution time?
5. Why might a memory-latency bottleneck limit the benefit of higher CPU frequency?

<details>
<summary>Answers</summary>

1. Two.
2. ALU.
3. Six billion instructions per second.
4. Two seconds.
5. The CPU spends time waiting for data; raising core frequency does not proportionally reduce memory latency in seconds.

</details>

### Advanced interview scenario

| Parameter | System A | System B |
|---|---:|---:|
| Average frequency | 3.0 GHz | 3.5 GHz |
| IPC | 2.0 | 1.5 |
| LLC MPKI | 8 | 25 |
| Memory latency | 80 ns | 115 ns |

Why might System B perform worse on the same SPEC CPU workload despite higher frequency? How would you investigate using hardware performance counters? Consider instruction counts, cache misses, memory stalls, bandwidth and NUMA locality. These figures are illustrative, not measured results.

## 9. Learning status
- [ ] Theory completed
- [ ] Practical experiment completed
- [ ] Results documented
- [ ] Knowledge assessment completed

Next topic: Instruction execution lifecycle — fetch, decode, rename, dispatch, issue, execute, writeback and retirement.
