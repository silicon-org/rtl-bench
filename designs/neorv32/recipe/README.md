# NEORV32 recipe

Sources are copied unmodified from `stnolting/neorv32` at commit
`cae866608c89e65bb417379e63b53f12b842d3a3`.

- `variants/default/synth.f`: all 54 files of upstream `rtl/file_list_core.f`,
  in the same order, analyzed into library `neorv32`, for top entity
  `neorv32_top`.
- `variants/default/sim.f`: the simulation files of upstream `sim/`
  (`jtag_dmi_pkg.vhd`, `psram_model.vhd`, `sim_uart_rx.vhd`, `xbus_fmem.vhd`,
  `xbus_gateway.vhd`, `xbus_memory.vhd`, `neorv32_tb.vhd`), analyzed into
  library `neorv32` after `synth.f`.
- `sim/hello_world.hex`: built from upstream `sw/example/hello_world` using the
  `riscv32-none-elf-` toolchain and `$RISCV_NEWLIB_RV32IMC` from `nix develop`:

  ```bash
  make -C sw/example/hello_world \
    RISCV_PREFIX=riscv32-none-elf- \
    MARCH=rv32imc_zicsr_zifencei MABI=ilp32 \
    USER_FLAGS="-DUART0_SIM_MODE -nostdlib -Wl,--gc-sections -Wl,--defsym,__neorv32_rom_size=16k -Wl,--defsym,__neorv32_ram_size=8k -L$RISCV_NEWLIB_RV32IMC" \
    LD_LIBS="-lc" hex
  ```
