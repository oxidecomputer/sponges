# keccak 0.2.2 for Hubris

This branch is keccak 0.2.2 with two changes to `src/backends/soft.rs`,
each marked `Hubris:`. [Hubris](https://github.com/oxidecomputer/hubris)
patches keccak to this branch with `[patch.crates-io]`.

The Hubris RoT's pre-main code computes four SHA3-256 hashes at boot.
The pre-main code runs from flash on the LPC55S69, which has no
instruction cache. Hubris builds at `opt-level = "z"`. At that level,
keccak 0.2.2's soft backend takes about twice as long as keccak 0.1.x
for every SHA3-256 computation in Hubris, the boot hashes included.

Two changes in keccak 0.2 cause the slowdown:

- Since 0.2.0, the Chi step copies five lanes with `copy_from_slice`.
  LLVM lowers the copy to an out-of-line `memcpy` call, 120 per
  permutation. This branch copies lane by lane. LLVM keeps the lane
  copies inline.
- 0.2.2 removed the explicit loop unrolling. At `opt-level = "z"` the
  plain loops stay rolled. This branch restores 0.2.0's `unroll5!` and
  `unroll24!` macros, without their `compact` option.

Hubris drops this branch when an upstream release keeps the permutation
unrolled with no out-of-line calls at `opt-level = "z"`, and RoT boot
time meets requirements.
