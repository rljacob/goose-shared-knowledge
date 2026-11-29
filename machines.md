# HPC Machine Information (Shared)

Machine-specific configurations, paths, toolchains, and preferences — shared knowledge used by both the `scientific-assistant` (E3SM/climate) and `swe-hpc-assistant` (software engineering/HPC) recipes.

Each machine entry has a common section (hostname, batch system, general notes) plus two domain-specific subsections so both assistants can find what's relevant to them without duplicating shared facts like scheduler type or node layout.

## Format

Document machine-specific details once here. Both assistants read this file and may update it — keep entries dated so it's clear which assistant/session added what.

---

## Machines

### compute-386-05 (ANL GCE Compute Node)

**Hostname:** `compute-386-05`

**Purpose:**
- Development, builds, and local small-scale MPI testing
- Code editing, analysis, and planning
- Profiling analysis (post-processing)

**Hardware (shared):**
- CPU: 2× Intel Xeon Gold 6130 @ 2.10GHz (Skylake-SP, stepping 4)
- Cores: 32 physical cores (16 per socket), 64 logical (HT enabled)
- NUMA: 2 nodes — node0: cores 0–15, 32–47; node1: cores 16–31, 48–63
- RAM: ~187 GiB
- L3 cache: 44 MiB (2× 22 MiB)
- AVX-512 support: yes (avx512f, avx512dq, avx512bw, avx512vl, avx512cd)
- Swap: ~2 GiB

**OS (shared):**
- Ubuntu 22.04.5 LTS (Jammy Jellyfish), kernel 5.15.0-187-generic

**File Locations (shared):**
- Home: `/home/jacob` (NFS via netapp-386-02a-user.cels.anl.gov, 75 TiB shared pool, 64 TiB avail)
- Scratch: `/scratch/jacob` (local HDD, 847 GiB total, **only ~25 GiB free — nearly full**)
- Project storage: `/nfs/gce/projects/` (NFS, various project allocations)
- Global scratch: `/nfs/gce/globalscratch` (10 TiB, 4.9 TiB avail)
- Climate project data: `/nfs/gce/projects/climate` (5 TiB, 1.9 TiB avail)
- Software stack: `/nfs/gce/software` (2 TiB)

**Batch System (shared):**
- No batch scheduler apparent (interactive compute node, not a login node for a cluster)
- Node appears to be a shared compute server within ANL GCE environment

**Quirks/Notes (shared):**
- Scratch (`/scratch`) is 97% full — avoid large temp files there
- InfiniBand not detected via `lsmod` — standard Ethernet networking likely
- Multiple users share this node (see `/home/` users: aavarca, cblakely, emconsta, jacob, mcashdollar, rjackson)

#### E3SM / Climate Science Details (scientific-assistant)
- Cannot run full E3SM cases (not a supported CIME machine, no batch scheduler)
- Climate project data accessible at `/nfs/gce/projects/climate`

#### Software Engineering / HPC Details (swe-hpc-assistant)
- Compilers: GCC 11.4.0 (`gcc`, `g++`, `gfortran`) — system default
- MPI: Open MPI 4.1.2 (`mpirun`, `mpicc`, `mpicxx`, `mpif90`)
- Key CPU flags: AVX-512 (avx512f/dq/bw/vl/cd), AVX2, FMA — use `-march=skylake-avx512` or `-march=native` to exploit
- Debuggers: `gdb` (system), `valgrind` (system)
- Profilers: `perf` (system)
- No Intel compilers, VTune, or TAU detected at time of recording
- Recommended compile flags for perf: `-O3 -march=native -funroll-loops`
- MPI launch: `mpirun` (Open MPI style); for NUMA-aware binding: `mpirun --bind-to core --map-by socket`

---

### Local Development Machine

**Hostname:** (to be recorded on first use)

**Purpose:**
- Code development
- Documentation / analysis / planning
- Local builds and small-scale tests
- Profiling analysis (post-processing)

**General Notes:**
- Use for code editing, planning, and static analysis
- Transfer to HPC for actual experiment runs or large-scale performance work

#### E3SM / Climate Science Details (scientific-assistant)
- E3SM path: /Users/jacob/E3SM
- Cannot run cases (not a supported machine)
- [2026-11-29] UXarray MCP server installed: `uv tool install --python 3.12 uxarray-mcp` (v2026.11.1, uxarray 2026.11.0) -> `/Users/jacob/.local/bin/uxarray-mcp`; goose global extension `uxarray` (`uxarray-mcp serve`) exists in config.yaml but is DISABLED by default (user choice 2026-11-29); the scientific-assistant recipe supplies the uxarray extension instead. Local-only (no Globus Compute endpoint yet). `uxarray-mcp doctor` passes. Upgrade: `uv tool upgrade uxarray-mcp`.
  - [2026-11-29] Laptop has `uxarray-mcp[hpc]` installed; endpoint `chrysalis` (UUID 80b5aba7-0952-4f0e-b0bf-a7646405a431, prefix `/lcrc/`, default) registered in `~/.config/uxarray-mcp/config.yaml`. Check with `uxarray-mcp doctor --endpoint chrysalis`.
- [2026-11-29] Agent SSH to Chrysalis (Duo MFA) works ONLY by reusing the user's open Warp session socket: `ssh -o BatchMode=yes -o ControlMaster=no -o ControlPath=~/.ssh/<warp-session-id> chrysalis.lcrc.anl.gov` (find id via `ps aux | grep 'ControlPath=~/.ssh/'`). The `~/.ssh/connections/` sockets are only for the proxy host.

#### Software Engineering / HPC Details (swe-hpc-assistant)
- Compilers available: (to be recorded)
- Debuggers/profilers available locally: (to be recorded)

---

### HPC Machines

#### Chrysalis (ANL LCRC) — uxarray-mcp Globus Compute endpoint
- [2026-11-29] Login node chrlogin1; Slurm account `e3sm` (only assoc); partitions compute (default, 2d), debug (4h), priority (7d). No tmux on login nodes; use `hc` (herdr-core) for long-lived processes, not screen. Modules: `miniforge3/25.3.1`. pixi in ~/.pixi/bin.
- uxarray-mcp repo clone: `/lcrc/group/e3sm/jacob/uxarray-mcp-server` (v2026.11.1). Worker conda env `~/.conda/envs/uxarray` (py3.12.16, uxarray 2026.11.0, uxarray-mcp --no-deps, globus-compute-endpoint 4.22.0).
- Endpoint profile `~/.globus_compute/uxarray`, ID 80b5aba7-0952-4f0e-b0bf-a7646405a431. Workers = SlurmProvider (account e3sm, partition debug, 1 node, 1h walltime, max_blocks 1, init_blocks 0, SrunLauncher); login-node variant saved as `user_config_template.yaml.j2.localprovider`. Verified 2026-11-29: doctor passed, worker on chr-0494 (Slurm job 1336569), cold round trip ~34 s.
- GOTCHA: repo `scripts/endpoint.sh configure` writes `engine:` into config.yaml; globus-compute-endpoint >=4.x refuses that. Fix: config.yaml has only `display_name`; engine/provider block lives in `user_config_template.yaml.j2` (hand-written, fixed worker_init activating conda env `uxarray`, ignores submit-time requirements). Re-running `endpoint.sh configure` will break it again.
- Daemon runs under **hc** (herdr-core 0.1.16, `~/.local/bin/hc`; herdr 0.9.5 also installed) as terminal named `uxarray-endpoint` (user preference: hc/herdr, NOT screen/tmux). Status: `hc ls`, `hc read --lines 50 uxarray-endpoint`, `globus-compute-endpoint list` (in conda env uxarray after `module load miniforge3`).
- Start: `cd /lcrc/group/e3sm/jacob/uxarray-mcp-server && hc run --bg --name uxarray-endpoint --no-parent --outlive-parent --label service=uxarray-mcp "CONDA_ENV=uxarray MODULES=miniforge3 bash -l ./scripts/endpoint.sh _do_start"`
- Public web dir: `/lcrc/group/e3sm/public_html/jacob/` (mode 2775) → https://web.lcrc.anl.gov/public/e3sm/jacob/. Laptop helper `uxarray-publish FILE.png [--name X.png]` copies files there via the endpoint.
- Restart: `globus-compute-endpoint stop uxarray; rm -f ~/.globus_compute/uxarray/daemon.pid; hc kill uxarray-endpoint; hc rm uxarray-endpoint;` then Start. hc core is per login node (chrlogin1) — reconnect to the same login node to manage it.

#### [Machine Name - To Be Added]

**Hostname:**

**Account/Project:**

**Batch System (shared):**
- Type: (SLURM, PBS, etc.)
- Typical wait times:
- Node/core layout (cores per node, NUMA domains, GPUs per node):
- Typical node allocation:

**File Locations (shared):**
- Scratch space:
- Archive/persistent storage:

**Quirks/Notes (shared):**
- Special module requirements:
- Known issues:

#### E3SM / Climate Science Details (scientific-assistant)
- Machine name in CIME:
- Compiler preferences:
- Queue/partition preferences:
- E3SM checkout:
- Case directory:
- Archive location:
- Default compsets:
- Default resolutions:
- Typical run lengths:
- Performance tips (E3SM-specific):

#### Software Engineering / HPC Details (swe-hpc-assistant)
- 2026-11-15 on `chrlogin1.lcrc.anl.gov`: RHEL 8.10 kernel 4.18; `/soft` is a symlink to `/gpfs/fs1/soft/chrysalis`, and `/soft/climate` resolves to `/gpfs/fs1/home/software/climate` and is writable by jacob. Loaded default stack was Intel 20.0.4 + OpenMPI 4.1.6, with GCC 9.3.0 wrappers available; a separate Spack-latest Python 3.11.7 is first on PATH. Flux-core release v0.91.0 source was cloned under `/soft/climate/src/flux-core`. System RPM development dependencies needed by the official RHEL script are mostly absent (pkgconfig, zeromq4-devel, jansson-devel, lz4-devel, libarchive-devel, hwloc-devel, sqlite-devel, Python cffi/ply). No root/yum installation was attempted.
- Compilers available (e.g., Intel, GNU, Cray, NVHPC):
- Default/recommended compiler + version:
- Key optimization flags used:
- MPI implementation (e.g., Cray MPICH, OpenMPI, MVAPICH) + version:
- Launch command (e.g., srun, aprun, mpirun):
- Profilers available (e.g., perf, VTune, TAU, HPCToolkit, nsight):
- Debuggers available (e.g., DDT, TotalView, gdb, cuda-gdb):
- Known compiler bugs or workarounds:
- Performance tips (general/engineering):

---

## Sync Strategy

**Current Approach:** GitHub-based sync, shared across both assistants' sessions.

**Setup:**
- Git repository: (to be added - your GitHub URL for shared-knowledge)
- Sync script: `~/.config/goose/shared-knowledge/sync-knowledge.sh`
- Goose installed: Local ✓, HPC (to be installed)

**Sync Commands:**
```bash
# Before work - get latest
cd ~/.config/goose/shared-knowledge
./sync-knowledge.sh

# After work - push updates
./sync-knowledge.sh
```

**Workflow:**
1. Local: Plan work with either assistant → sync
2. HPC: Pull sync → run experiments/code/profiling → use Goose to document → sync
3. Local: Pull sync → both assistants now know about HPC results
4. Both assistants can read and update this shared file
5. Git keeps everything synchronized

**Automation:**
- Manual sync: Run `./sync-knowledge.sh` before/after work
- Optional cron: Can set up hourly sync on HPC
- Git hooks: Can auto-push on commit

---

## Cross-Machine Workflows

### Code Development → Testing → Production

**Development (Local):**
1. Edit code
2. Commit changes
3. Plan experiment or optimization with the relevant assistant

**Testing (HPC):**
1. Sync code and shared knowledge
2. Create test case / small-scale run or profiling job
3. Run and verify
4. Update shared knowledge with results

**Production (HPC):**
1. Create production case / full-scale run
2. Submit long run
3. Monitor progress
4. Document outcomes

---

## Machine-Specific Learning

### [Machine Name] Performance Notes
- To be populated

### [Machine Name] Common Issues
- To be populated

---

## GCP HPC Reference Architecture: MPI+GPU E3SM/SCREAM (Kokkos)

### Software Engineering / HPC Details
- **GPU VM family**: A3-Mega/A3-Ultra (8x H100, NVLink intra-node) preferred for Kokkos/CUDA + multi-node MPI (SCREAM dycore is memory-bandwidth bound). A2 (A100) is the fallback tier if H100 quota unavailable. G2 (L4) not suitable — no NVLink, no GPUDirect-RDMA multi-node fabric, inference-oriented.
- **Orchestration**: Cluster Toolkit (formerly HPC Toolkit) + Slurm-GCP recommended over GKE+GPU node pools for traditional MPI/batch codes like E3SM — preserves sbatch/srun semantics E3SM's cime/case.submit scripts expect. Cluster Toolkit ships ready A3-mega+TCPXO+Slurm-GCP blueprints. GKE viable only if team has existing k8s ops investment (needs MPI-operator/Kubeflow-MPI, less mature TCPX integration in pods).
- **Networking**: GPUDirect-RDMA via TCPX (A3-High) / TCPXO (A3-Mega/Ultra) for near-NVLink inter-node GPU comm; requires NCCL TCPX plugin + specific Cluster Toolkit blueprint OS image/driver versions. Compact placement policies mandatory to colocate VMs on same physical switch/block. Enable Tier-1 networking (gVNIC, up to 200+ Gbps) alongside TCPXO. Use a dedicated rail-optimized VPC subnet for compute, separate from management/login subnet.
- **Storage layering**: local NVMe SSD (per-node scratch, ephemeral) → Google Cloud Managed Lustre or DDN EXAScaler (shared active-run parallel filesystem, mounted login+compute) → GCS (long-term archival/output, lifecycle-tiered Standard→Nearline/Coldline). Filestore only for home dirs/config, not high-throughput model I/O.
- **Pipeline components**: login/head node (CPU) → Slurm controller (Cluster Toolkit-deployed) → GPU compute partition (A3-Mega, TCPXO, compact-placed, autoscaled) → shared Lustre PFS → GCS archive → post-processing/viz node or Cloud Batch job (NCO/CDO/E3SM diagnostics).
- **Identity/networking**: dedicated VPC, private cluster (no public IPs on compute/controller), IAP for SSH to login node + OS Login for IAM-based key mgmt, least-privilege service accounts (compute SA scoped to Lustre/Filestore/specific GCS buckets; separate controller SA for Slurm-GCP resume/suspend instance mgmt), internal-only firewall rules for MPI/NCCL ports.

**Follow-up:** No live GCP cluster provisioned yet as of this entry — this is a planning/architecture-diagram reference, not a verified deployment. Revisit with actual quota, region, and Cluster Toolkit blueprint version once implementation begins.

---

## Update History

### [2026-08-28] Added GCP HPC reference architecture for MPI+GPU E3SM/SCREAM
Captured GPU VM family recommendation (A3-Mega/H100 primary, A2 fallback, G2 not suitable), Cluster Toolkit+Slurm-GCP vs GKE tradeoffs, TCPX/TCPXO+compact placement+Tier-1 networking notes, storage layering (NVMe scratch/Managed Lustre/GCS archive), end-to-end pipeline components, and VPC/IAP/service-account identity considerations. Planning-stage reference for an architecture diagram, not yet a deployed/verified cluster.

### [2026-08-19] Recorded compute-386-05 (ANL GCE)
Recorded hostname, hardware (2× Xeon Gold 6130, 32 cores, 64 logical, 187 GiB RAM, AVX-512), OS (Ubuntu 22.04.5), compilers (GCC 11.4.0, Open MPI 4.1.2), storage layout, and notable quirks (scratch 97% full, no batch scheduler, no IB).

### [2026-08-19] Consolidated from per-recipe machines.md files
Merged `scientific-assistant/knowledge/machines.md` and `swe-hpc-assistant/knowledge/machines.md` into this shared file. Both recipes now reference this file instead of maintaining separate copies.

### [2026-07-26] Original scientific-assistant Machine Knowledge File
Created to handle multi-machine workflows (climate/E3SM focus).

### [2026-08-19] Original swe-hpc-assistant Machine Knowledge File
Created as part of swe-hpc-assistant scaffolding (SWE/HPC engineering focus).

**Next Steps:**
- Add specific HPC machine details on first use
- Document sync strategy
- Record machine-specific preferences for both domains

### [2026-11-18] Chrysalis build verification
- On `chrlogin1`, `SMS_Ld1.ne4pg2_oQU480.F1850.chrysalis_intel` built successfully with Intel classic + OpenMPI using `create_test --no-run`; the case is under `/lcrc/group/e3sm/jacob/scratch/chrys/SMS_Ld1.ne4pg2_oQU480.F1850.chrysalis_intel.goose_F1850_20261118`.

### [2026-11-23] Chrysalis gnu coupled BG test
- `ERS_Vmct_Ld3.ne30pg2_r05_IcoswISC30E3r5_gis4to40.BGWCYCL1850.chrysalis_gnu.allactive-landiceBG` on commit 8c677b2a8d: SHAREDLIB_BUILD 147 s, MODEL_BUILD 262 s, submitted fine via create_test (create_test exits after submit; use `--wait` to block).
- Same test re-laid out to NTASKS=512,NTHRDS=1,ROOTPE=0 (8 nodes at 64 MPI/node) via xmlchange + `case.setup --reset` + `case.build`; incremental rebuild took 68 s. Default PE layout for this test is 2752 PEs / 51 nodes.
- Chrysalis queues (config_batch.xml): `debug` max 4 h / 20 nodes (create_test default for short tests), `compute` max 48 h / 492 nodes; Slurm also has `priority` (7 d). To change test wallclock: `./xmlchange --subgroup case.test JOB_QUEUE=compute,JOB_WALLCLOCK_TIME=08:00:00`. 8-node compute job started immediately on 2026-11-23.
- IGELM_MLI landiceIG ERS_Ld3 at 128x1 on chrysalis_gnu: build 228 s, run 4 min on 2 nodes in `debug` (default 31:40 wallclock is plenty).

## Chrysalis (LCRC, ANL) — chrlogin1.lcrc.anl.gov
### E3SM / Climate Science Details
- E3SM group space: /lcrc/group/e3sm2 (~3.04 PB, per-user ac.<name>/ dirs); ncdu index files at /lcrc/group/e3sm2/ncdu<Date> (ncdu 2.9.1 at /home/jacob/bin/ncdu)
- Login node: Python 3.14, ~1 TB RAM
- Public web space: anything under /lcrc/group/e3sm/public_html/diagnostic_output/ is served over HTTP at https://web.lcrc.anl.gov/public/e3sm/diagnostic_output/ (same relative path). zppy/E3SM Diags/MPAS-Analysis web output goes here; curated v3 diagnostics are in diagnostics_archive/production/.
- E3SM grid/mesh files (2026-11-29): /lcrc/group/e3sm/public_html/inputdata/share/meshes/ (web: https://web.lcrc.anl.gov/public/e3sm/inputdata/share/meshes/). Subdirs: homme/ (ne*np4/pg2 .g and SCRIP), mpas/{ocean,sea-ice,unified}/, rof/, eul/. Used as grid files for UXarray analysis.
