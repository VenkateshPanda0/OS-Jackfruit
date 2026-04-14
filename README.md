## 1. Team Information

- Name: Venkatesh Panda
  SRN: PES1UG24CS524

- Name: Vaibhava L
  SRN: PES1UG24CS512
    




## 2. Build, Load, and Run Instructions

### Prerequisites

* Ubuntu 22.04 / 24.04 (VM or bare metal, not WSL)
* `gcc`, `make`, `build-essential`
* Matching Linux kernel headers

Install dependencies:

```bash
sudo apt update
sudo apt install build-essential linux-headers-$(uname -r)
```

---

### Build the Project

```bash
make clean
make
```

This builds:

* `engine` (user-space runtime)
* `monitor.ko` (kernel module)
* workload binaries (`cpu_hog`, `memory_hog`, `io_pulse`)

---

### Setup Root Filesystem

```bash
mkdir rootfs-base
cd rootfs-base
wget https://dl-cdn.alpinelinux.org/alpine/v3.21/releases/x86_64/alpine-minirootfs-3.21.2-x86_64.tar.gz
sudo tar -xzf alpine-minirootfs-3.21.2-x86_64.tar.gz
cd ..
```

Copy workload binaries into the rootfs:

```bash
cp cpu_hog rootfs-base/
cp memory_hog rootfs-base/
cp io_pulse rootfs-base/
```

---

### Create Container Root Filesystems

```bash
cp -a ./rootfs-base ./rootfs-alpha
cp -a ./rootfs-base ./rootfs-beta
```

---

### Load Kernel Module

```bash
sudo insmod monitor.ko
```

Verify device:

```bash
ls -l /dev/container_monitor
```

---

### Start Supervisor

```bash
sudo ./engine supervisor ./rootfs-base
```

> Run this in a separate terminal and keep it running.

---

### Run Containers

In another terminal:

```bash
sudo ./engine run c1 ./rootfs-base "/cpu_hog 5"
```

Start background containers:

```bash
sudo ./engine start alpha ./rootfs-base "/cpu_hog 10"
sudo ./engine start beta ./rootfs-base "/io_pulse 5 200"
```

---

### Monitor Containers

```bash
sudo ./engine ps
```

View logs:

```bash
cat logs/alpha.log
```

---

### Memory Limit Test

```bash
sudo ./engine run m1 ./rootfs-base "/memory_hog 8 500" --soft-mib 20 --hard-mib 30
```

Check kernel logs:

```bash
sudo dmesg | grep container_monitor
```

---

### Stop Containers

```bash
sudo ./engine stop alpha
sudo ./engine stop beta
```

---

### Cleanup

Stop the supervisor (Ctrl + C), then run:

```bash
sudo pkill -9 engine
sudo rmmod monitor
```






## 3. Demo with Screenshots

### Multi-container supervision

Two containers running simultaneously under a single supervisor process.

![Multi Container](images/images_multi.png)

---

### Metadata tracking

Output of the ps command showing container ID, PID, and state.

![Metadata](images/images_multi.png)

---

### Bounded-buffer logging

Container output captured through the logging pipeline and written to per-container log files.

![Logging](images/images_log.png)

---

### CLI and IPC

CLI command interacting with the supervisor via UNIX domain socket.

![CLI IPC](images/images_multi.png)

---

### Soft-limit warning

Kernel log showing a soft memory limit warning triggered for a container.

![Soft Limit](images/images_memory.png)

---

### Hard-limit enforcement

Kernel log showing container termination after exceeding the hard memory limit.

![Hard Limit](images/images_memory.png)

---

### Scheduling experiment

Comparison of CPU-bound and I/O-bound workloads.

![Scheduling](images/images_sched.png)

---

### Clean teardown

All containers and supervisor processes terminated, and kernel module unloaded.

![Cleanup](images/images_cleanup.png)






## 4. Engineering Analysis

### Namespace Isolation

Linux namespaces provide isolation of system resources. In this project, PID, UTS, and mount namespaces are used during container creation via `clone()`.

* **PID namespace** ensures each container has its own process hierarchy.
* **UTS namespace** allows each container to have a separate hostname.
* **Mount namespace** isolates filesystem views.

This enables lightweight containerization where processes inside the container are isolated from the host and other containers.

---

### Process Lifecycle Management

Containers are created using the `clone()` system call with namespace flags. The supervisor is responsible for:

* Spawning container processes
* Tracking metadata (PID, state, ID)
* Reaping child processes using `waitpid()`

This prevents zombie processes and ensures proper cleanup of terminated containers.

---

### Memory Management and Enforcement

A custom kernel module monitors memory usage of container processes by inspecting their Resident Set Size (RSS).

* When memory usage exceeds the **soft limit**, a warning is logged.
* When it exceeds the **hard limit**, the process is terminated using a kernel signal.

This demonstrates how the kernel enforces resource limits and manages process memory.

---

### Inter-Process Communication (IPC)

Two IPC mechanisms are used:

1. **UNIX domain socket**

   * Used for communication between CLI and supervisor
   * Handles commands like `start`, `stop`, and `ps`

2. **Pipe-based logging system**

   * Container stdout/stderr is redirected to a pipe
   * A logging thread consumes data from a bounded buffer and writes to files

This separation ensures efficient control and logging without blocking execution.

---

### Scheduling Behavior

Different workloads highlight Linux scheduling behavior:

* `cpu_hog` is CPU-bound and continuously consumes CPU cycles
* `io_pulse` is I/O-bound and periodically sleeps

The scheduler allocates CPU time differently, favoring responsiveness for I/O-bound processes while maintaining throughput for CPU-bound processes.

This demonstrates fairness and time-sharing in the Linux scheduler.






## 5. Design Decisions and Tradeoffs

### Namespace Isolation

* **Design choice:** Use `clone()` with PID, UTS, and mount namespaces to create isolated containers.
* **Tradeoff:** Manual setup of isolation (mounts, `/proc`, hostname) increases implementation complexity compared to using higher-level tools like Docker.
* **Justification:** Provides fine-grained control and deeper understanding of how Linux namespaces work internally.

---

### Supervisor Architecture

* **Design choice:** Single, long-running supervisor process to manage all containers.
* **Tradeoff:** Centralized design can become a bottleneck and a single point of failure.
* **Justification:** Simplifies lifecycle management, metadata tracking, and coordination across containers for this project scope.

---

### IPC and Logging

* **Design choice:** Use a UNIX domain socket for control-plane IPC and a pipe + bounded buffer with a logging thread for data-plane logging.
* **Tradeoff:** Requires synchronization (mutexes/condition variables) and adds concurrency complexity.
* **Justification:** Decouples producers (containers) from the consumer (logger), prevents blocking, and ensures scalable, ordered log handling.

---

### Kernel Memory Monitor

* **Design choice:** Implement a custom kernel module using `ioctl` to register processes and enforce memory limits.
* **Tradeoff:** Higher development effort and potential kernel instability compared to using cgroups.
* **Justification:** Exposes low-level kernel mechanisms (RSS inspection, signals) and demonstrates user–kernel interaction explicitly.

---

### Scheduling Experiments

* **Design choice:** Use synthetic workloads (`cpu_hog` and `io_pulse`) to model CPU-bound and I/O-bound behavior.
* **Tradeoff:** Less representative of complex real-world applications.
* **Justification:** Provides controlled, repeatable experiments that clearly illustrate scheduler decisions and differences in process behavior.








## 6. Scheduler Experiment Results

### Workloads Used

| Workload | Type      | Behavior                          |
| -------- | --------- | --------------------------------- |
| cpu_hog  | CPU-bound | Continuous computation, no sleep  |
| io_pulse | I/O-bound | Periodic writes with sleep delays |

---

### Experiment Setup

Two workloads were executed inside containers:

```bash
sudo ./engine run cpu ./rootfs-base "/cpu_hog 5"
sudo ./engine run io ./rootfs-base "/io_pulse 5 200"
```

Logs were collected from:

```bash
cat logs/cpu.log
cat logs/io.log
```

---

### Observations

* `cpu_hog` produces continuous output with minimal delay between lines.
* `io_pulse` produces output at intervals due to `usleep()` calls.
* CPU-bound workload consumes processor time aggressively.
* I/O-bound workload frequently yields the CPU.

---

### Sample Output Comparison

```
cpu_hog:
cpu_hog alive elapsed=1 ...
cpu_hog alive elapsed=2 ...
cpu_hog alive elapsed=3 ...

io_pulse:
io_pulse wrote iteration=1
io_pulse wrote iteration=2
io_pulse wrote iteration=3
```

---

### Analysis

The Linux scheduler differentiates between CPU-bound and I/O-bound processes:

* CPU-bound processes utilize full time slices and maximize throughput.
* I/O-bound processes relinquish CPU voluntarily during sleep, improving responsiveness.
* The scheduler balances fairness by allowing I/O-bound processes to resume quickly after sleep.

---

### Conclusion

The experiment demonstrates that Linux scheduling:

* Prioritizes responsiveness for I/O-bound tasks
* Maintains high CPU utilization for compute-heavy tasks
* Achieves a balance between fairness and efficiency

