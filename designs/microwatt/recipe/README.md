# Microwatt recipe

Sources are copied unmodified from `antonblanchard/microwatt` at commit
`f341bed306a9a7281bf65200df8cc1f0a002617d`.

- `variants/core/synth.f`: the `core_files` list from upstream `Makefile`, in the
  same analysis order, for top entity `core`.
- `variants/core/sim.f`: the `soc_files`, `sim_*.vhdl`, `sim_no_flash.vhdl`,
  `core_tb.vhdl`, and `soc_sim_c_files` from upstream `Makefile`.
- `variants/core/unisim.f`: the `unisim_lib_files` from `sim-unisim/` analyzed
  into library `unisim`.
- `src/git.vhdl`: generated from upstream `git.vhdl.in` by running
  `./scripts/make_version.sh git.vhdl` at commit
  `f341bed306a9a7281bf65200df8cc1f0a002617d`.
- `sim/test_branch_alias.bin`, `sim/test_misc.bin`, `sim/test_hash.bin`:
  prebuilt test binaries copied directly from upstream `tests/`.
