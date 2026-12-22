# Rebase: 610.43.03 -> 620.73.04

The upstream patch chain (pearlfortune `0014`+`0015`, jdowning100 `0016`,
this repo `0017`) is pinned to NVIDIA open kernel module **610.43.03**.
`patches/620.73.04/` contains the same chain rebased onto **620.73.04**,
vendored in-tree (no upstream download needed for that driver):

| Vendored patch | Replaces | Layer |
| --- | --- | --- |
| `0100-6207304-cmp90hx-stockflow-cumulative.patch` | pearlfortune 0014 (squashed 0001-0014 chain) | compute unlock (V67 chain), rejoin9 gates, FLR suppression, multigpu state |
| `0101-6207304-cmp90hx-stockflow-serialized-start.patch` | pearlfortune 0015 | serialized multi-GPU start (nv.c) |
| `0102-6207304-cmp90hx-rejoin16-rebased.patch` | jdowning100 0016 | PCIe Gen2 speed-path writes, V67 write-refill |
| `0103-6207304-cmp90hx-gen2-retrain-retry.patch` | this repo 0017 | multi-round link retrain |

`install.sh` picks the right chain automatically from
`modinfo -F version nvidia`.

## What actually moved in 620 (and how it was resolved)

1. **`kernel_gsp_frts_tu102.c` was deleted.** Host-side FWSEC/FRTS execution
   moved into the `kvbios*` path. The 0014 hunks in that file were pure
   `FRTS_DIAG` debug prints (rejoin9) -> **dropped**, no functional loss.

2. **Scrubber prep was HAL-ified.** 610 had a static
   `_kgspPrepareScrubberImageIfNeeded` in `kernel_gsp.c`; 620 runs
   `kgspPrepareScrubberImageIfNeeded_TU102` in `kernel_gsp_tu102.c`. The
   rejoin9 `SCRUBBER_UNSUPPORTED_SKIP` workaround was **ported to the HAL
   body** (the `CMP90_PC_EXACT_PCI_*` defines are duplicated locally there).

3. **`_kgspBootGspRm` gained TDISP/TSM handling** (`bWpr2Up`,
   `bTdispTsmGspRmBoot`, `kbifCheckResetStatus_HAL` on failure). The CMP90
   "continue past WPR2 already-up gate" bypass now lives **inside the
   non-TDISP else-branch**, so TDISP boot keeps its 620 behavior.

4. **Field renames:** `KernelGsp->pWprMeta` -> `pWprMetaV1`,
   `pWprMetaDescriptor` -> `pWprMetaV1Descriptor` throughout the patched
   code.

5. **rejoin16's FWSEC replay (booter) had to be rewritten.** 610 used
   `pKernelGsp->pFwsecUcode` + `kgspPrepareForFwsecFrts_HAL` +
   `kgspExecuteFwsec_HAL` (all removed in 620). The rebased 0102 instead
   calls the native 620 one-shot path:
   `kvbiosExecuteFwsecFrtsCmd_HAL(pGpu, GPU_GET_KERNEL_VBIOS(pGpu),
   pWprMetaV1->frtsOffset)` guarded by `kgspGetFrtsSize_HAL() > 0`.

## Method

Per layer (0014 / 0015 / 0016 / 0017), each touched file was 3-way merged
(`git merge-file`) with base = the 610 stage, ours = the 620 tree. Only 5
hunks needed manual resolution (listed above); everything else auto-merged.

## Status

* [x] Rebased series applies cleanly to a pristine 620.73.04 tree,
      round-trips identical to the hand-merged tree.
* [x] `make modules` builds against Ubuntu `7.0.0-56-generic` with
      `nvidia.ko` version `620.73.04`, vermagic matching; `strings`
      contains `CMP90_STOCKFLOW_REJOIN9/12/16` markers.
* [ ] **Runtime verification on the card not yet done**: run
      `install.sh`, `systemctl start cmp90hx-gen2.service`, then
      `verify.sh` (and `verify.sh --bench`). The 2-mask set
      (`0x00823800`, `0x00088fe8`) was derived for 610 GSP behavior —
      re-confirm read-backs on 620 before trusting Gen2.
