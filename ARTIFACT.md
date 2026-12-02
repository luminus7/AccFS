# AccFS Artifact Guide

This guide documents the source build and experimental workflow. Commands are derived from the checked-in source and scripts unless labeled otherwise. They have not been executed as part of this documentation update.

**XXXXX** denotes an unresolved detail to be filled in before artifact release. Do not execute a placeholder as a command.

## Requirements

| Component | Configuration |
| --- | --- |
| CPU | Intel Xeon with DSA support; exact evaluation configuration: XXXXX |
| CPU cores / NUMA | XXXXX |
| DRAM | XXXXX |
| Persistent memory | Intel Optane DC persistent memory; capacity and namespace configuration: XXXXX |
| DSA | Script configures eight devices and eight dedicated kernel work queues per device (64 total) |
| OS distribution | XXXXX |
| Kernel | Modified Linux 6.6.38 (included) |
| Kernel build dependencies | Compiler, make, binutils, flex, bison, libssl and libelf development packages; distribution-specific installation: XXXXX |
| PMem tools | ndctl, ipmctl; versions: XXXXX |
| DSA tools | accel-config; version: XXXXX |
| Benchmarks | fio, Filebench, YCSB/RocksDB; exact versions: XXXXX |

Use a dedicated test machine. The existing scripts can replace an installed kernel module, change kernel settings, reconfigure DSA and destroy data on the target PMem device.

## 1. Build and install the kernel

Clone the repository:

```bash
git clone https://github.com/luminus7/AccFS.git
cd AccFS
cd linux-6.6.38
```

Several kernel configurations are available, including `config-6.6.38dsa-240820`, `config-6.6.38dsa`, and `config-6.6.38-odin_dsa`. The exact evaluation configuration remains XXXXX.

After confirming the configuration, use the standard kernel build workflow:

```bash
# Replace XXXXX with the confirmed configuration filename.
cp XXXXX .config
make olddefconfig
make -j "$(nproc)"
make -j "$(nproc)" modules
sudo make -j "$(nproc)" modules_install INSTALL_MOD_STRIP=1
sudo make -j "$(nproc)" install
```

Reboot into the installed kernel and verify:

```bash
uname -r
```

The tree also contains `sysganda_compile.sh`, `sysganda_insmod.sh`, and `start_idxd.sh` for custom IDXD driver setup. Confirm the required driver and loading order: XXXXX.

## 2. Configure PMem and Intel DSA

### PMem

Inspect the available persistent memory and identify a disposable namespace.

```bash
sudo ndctl list
lsblk
```

Namespace creation, interleaving and fsdax configuration used for evaluation:

```bash
# XXXXX
```

The existing mount scripts hard-code `/dev/pmem0` and `/mnt/test`. Review and adjust these paths for the test machine.

### Intel DSA

The existing `linux-6.6.38/init_64_dwq_max_transfer.sh` script configures dedicated kernel work queues with queue size 16, maximum batch size 32, and maximum transfer size 268435456 bytes.

On the dedicated evaluation machine, after verifying device IDs and loading the appropriate driver:

```bash
sudo bash linux-6.6.38/init_64_dwq_max_transfer.sh
sudo accel-config list
```

The original script reconfigures all eight DSA devices; do not run it on a machine where other workloads use them. Exact BIOS, NUMA and driver prerequisites: XXXXX.

## 3. Build and mount AccFS

### Build the file-system module

After booting the matching kernel:

```bash
cd module_nova-fortis
make -j "$(nproc)"
cd ..
```

The module is named `nova.ko`. The supplied `compile-cp.sh` copies it into the running kernel's module directory. Confirm the correct build configuration and module dependencies: XXXXX.

### Initialize and mount

**WARNING: mounting with the init option destroys existing contents of the target PMem file system.**

The existing `mkfs-nova.sh` wrapper configures DSA, disables ASLR, invokes `set_numa_online.sh` and calls `inner-mkfs.sh`. The NUMA helper is missing from the repository at the time of writing. Do not run the wrapper until the helper and environment have been checked.

The checked-in inner script replaces the installed NOVA module and uses:

```bash
sudo mkdir -p /mnt/test
# Install the matching nova.ko first: XXXXX
sudo modprobe nova metadata_csum=1 data_csum=1 data_parity=1
sudo mount -t NOVA -o init,data_cow /dev/pmem0 /mnt/test
findmnt --mountpoint /mnt/test
```

This is the mount configuration present in the current script, not yet a validated reproduction recipe.

For an existing file system, the `inner-insert.sh` script omits the `init` mount option. The exact AccFS design/scheduler configuration for the paper: XXXXX.

## 4. Unmount and clean up

After all benchmarks finish:

```bash
sudo umount /mnt/test
sudo rmmod nova
sudo bash linux-6.6.38/disable_all.sh
```

Confirm that no other workload uses the DSA devices before disabling them. Restore any modified system settings, including ASLR if it was changed. Exact cleanup and reset procedures between experiments: XXXXX.

## 5. Run benchmarks

Benchmark scripts are not present in the current repository root. Add the original scripts before artifact release. The following sections describe the intended structure, not confirmed experiment recipes.

### fio: microbenchmarks

- I/O pattern and block sizes: XXXXX
- Thread counts, file size and direct I/O settings: XXXXX
- fsync frequency and run duration: XXXXX

```bash
# XXXXX
```

Collect throughput, latency percentiles and CPU utilization as required by the corresponding figure.

### Filebench: macrobenchmarks

- Workload profiles and thread counts: XXXXX
- Run duration and initial file-system state: XXXXX

```bash
# XXXXX
```

### RocksDB with YCSB: application benchmark

- RocksDB and YCSB versions: XXXXX
- Workload configurations, record and operation counts: XXXXX
- Load and run commands: XXXXX

```bash
# Load: XXXXX
# Run: XXXXX
```

### Baseline file systems

Baseline repositories, versions, kernel builds, integrity settings and mount options: XXXXX.

## 6. Reproduce paper figures

Fill in the exact figure/table numbers and configurations from the final published paper.

| Experiment | Figure/table | Script | Expected output |
| --- | --- | --- | --- |
| DSA characterization | XXXXX | XXXXX | CPU/DSA throughput and latency |
| Microbenchmark evaluation | XXXXX | XXXXX | Throughput, latency, CPU utilization |
| Application evaluation | XXXXX | XXXXX | Application-specific performance |
| Design breakdown / sensitivity | XXXXX | XXXXX | Per-configuration measurements |
| Additional experiments | XXXXX | XXXXX | XXXXX |

Use consistent hardware, NUMA placement, PMem configuration, file-system state, workload parameters and integrity settings when comparing systems. Number of repetitions, statistics, raw-data format and plot generation scripts: XXXXX.

## 7. Troubleshooting

| Issue | Check |
| --- | --- |
| Module build fails | Verify the running kernel and its build directory match the source. |
| DSA initialization fails | Check device IDs, driver state, existing work queues and accel-config permissions. |
| Mount fails | Verify the PMem namespace, module load status and kernel logs. |
| NUMA helper missing | Supply the original set_numa_online.sh or document the exact equivalent setup: XXXXX. |
| Results differ from the paper | Verify exact benchmark settings, baseline versions and hardware configuration: XXXXX. |

## Artifact completion checklist

- [ ] Confirm final paper and replace dummy materials PDFs.
- [ ] Confirm hardware, software and kernel configuration.
- [ ] Supply missing NUMA helper and benchmark scripts.
- [ ] Document baseline setup and exact figure commands.
- [ ] Supply raw results and plotting scripts.
- [ ] Validate the complete workflow on a clean evaluation machine.
