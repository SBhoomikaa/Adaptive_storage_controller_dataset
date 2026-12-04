# Dataset: I/O Workload Runs for Adaptive Scheduler Switching

This folder holds the data we collected to train a Hidden Markov Model (HMM). The model picks the best Linux I/O scheduler for the workload that is running right now.

The work builds on the Stony Brook report *Towards Machine Learning-Based I/O Scheduling* (FSL-25-07).

---

## 1. What is in this dataset

| File | What it holds | One row is... |
|---|---|---|
| `run_results.csv` | The result of each full fio run (speed, delay, and so on) | One fio run |
| `window_features.csv` | Numbers taken from short time slices (windows) inside each run | One time window |

---

## 2. How the data was collected

- A Python script (`collect.py`) runs fio, a common disk test tool, many times.
- Each run uses a different workload shape and a different I/O scheduler.
- The script writes the two CSV files listed above.
- Tests ran inside a virtual machine (VM) on a separate test disk, `sdb`, so the system disk was not touched.
- Read-ahead was left on and the page cache was used, because real programs use the cache.

---

## 3. Machine used for collection

These are the specs of the computer that hosted the VM.

| Part | Detail |
|---|---|
| Computer | Dell Inspiron 16 5630 |
| CPU | 13th Gen Intel Core i7-1360P |
| CPU layout | 12 cores per socket, 2 threads per core, 16 logical CPUs, 1 socket |
| Memory (RAM) | About 15 GiB total |
| Storage | KIOXIA KBG50ZNS512G NVMe SSD, 512 GB (about 476.9 GiB) |
| Root file system | ext4 on `/dev/nvme0n1p5` |
| Operating system | Ubuntu 24.04.1 LTS |
| Kernel | 7.0.0-44-generic |
| Test tool | fio 3.36 |

---

## 4. Known limits

- Data comes from one machine and one disk type.
- Tests ran in a VM, so the host can add some noise to the timings.
- Speeds on a laptop SSD will differ from other drives. A model trained on this data may need new data to work well on a different disk.

---

## 5. How to reproduce

1. Make sure fio 3.36 (or newer) is installed.
2. Point the script at a spare test disk. **Warning:** raw tests can erase data on that disk.
3. Run `collect.py`.
4. The script writes `run_results.csv` and `window_features.csv`.

---

## 6. License

The data in this folder is shared under the
[Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/) license.
You may share and adapt it, even for commercial use, as long as you give credit.

The code in this repo (such as `collect.py`) is covered by the license in the main `LICENSE` file.