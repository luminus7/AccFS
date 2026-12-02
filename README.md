<div align="center">

# AccFS

### An Accelerator-Aware File System for Non-Volatile Memory

**ACM SIGOPS Annual Technical Conference (ATC 2026)**

Sangjin Lee · Taehwan Ahn · Yongseok Son

[Systems and Storage Laboratory (SysLab)](https://sites.google.com/view/syslab-cau) · Chung-Ang University

[**Paper (ACM DL)**](https://doi.org/10.1145/3828523.3857130) · [**Paper PDF**](materials/paper.pdf) · [**Slides**](materials/slides.pdf) · [**Poster**](materials/poster.pdf) · [**Artifact Guide**](ARTIFACT.md) · [**Citation**](#citation)

</div>

> **Work in progress:** Local paper, slides and poster PDFs are labeled dummy placeholders. The artifact guide uses `XXXXX` for details that still need to be confirmed. The artifact has not yet been validated for reproducibility.

## Overview

AccFS is a non-volatile memory (NVM) file system designed to efficiently exploit on-chip hardware accelerators such as Intel Data Streaming Accelerator (DSA). Instead of naively offloading fine-grained file-system requests, AccFS restructures the persistence path to generate accelerator-friendly requests and coordinates work between CPU cores and DSA.

<p align="center">
  <img src="materials/architecture.svg" width="850" alt="Conceptual illustration of the three AccFS design ideas">
</p>

*Conceptual illustration; refer to the paper for the actual architecture.*

## Key designs

- **Opportunistic staging (temporal coalescing):** Decouples space allocation from persistence to coalesce fine-grained requests in DRAM.
- **Localized space management (spatial coalescing):** Preserves inode-local placement to form larger, contiguous persistence requests.
- **Acceleration coordination:** Schedules data movement and integrity-protection operations across CPU cores and DSA.

## Repository structure

```text
AccFS/
├── linux-6.6.38/             # Modified Linux kernel and DSA setup
├── module_nova-fortis/       # AccFS module (NOVA-derived source)
├── mkfs-nova.sh              # Initialize and mount
├── insert-nova.sh            # Mount existing file system
├── end_nova.sh               # Unmount and disable DSA
├── inner-*.sh                # Module and mount helpers
├── materials/
│   ├── paper.pdf             # Dummy
│   ├── slides.pdf            # Dummy
│   ├── poster.pdf            # Dummy
│   └── architecture.svg      # Conceptual diagram
├── ARTIFACT.md               # Build and evaluation guide
└── README.md
```

## Artifact evaluation

See [ARTIFACT.md](ARTIFACT.md) for detailed instructions and outstanding reproduction steps.

| Step | Instructions |
| --- | --- |
| 1 | [Hardware and software requirements](ARTIFACT.md#requirements) |
| 2 | [Build and install the kernel](ARTIFACT.md#1-build-and-install-the-kernel) |
| 3 | [Configure PMem and Intel DSA](ARTIFACT.md#2-configure-pmem-and-intel-dsa) |
| 4 | [Build and mount AccFS](ARTIFACT.md#3-build-and-mount-accfs) |
| 5 | [Run benchmarks](ARTIFACT.md#5-run-benchmarks) |
| 6 | [Reproduce paper figures](ARTIFACT.md#6-reproduce-paper-figures) |

## Citation

If you use AccFS in your research, please cite our paper.

```bibtex
@inproceedings{accfs-atc26,
  author    = {Lee, Sangjin and Ahn, Taehwan and Son, Yongseok},
  title     = {{AccFS}: An Accelerator-Aware File System for Non-Volatile Memory},
  booktitle = {ACM SIGOPS Annual Technical Conference (ATC '26)},
  year      = {2026},
  doi       = {10.1145/3828523.3857130}
}
```

## Contact

[SysLab](https://sites.google.com/view/syslab-cau) · [Original repository](https://github.com/syslab-CAU/AccFS) · [Issues](https://github.com/luminus7/AccFS/issues)
