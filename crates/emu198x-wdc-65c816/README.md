# emu198x-wdc-65c816

WDC 65C816.

The 16-bit 6502 inside the Super Nintendo's Ricoh 5A22, the Apple IIGS and
the SA-1. It is cycle-stepped rather than instruction-stepped: each `tick` is
one CPU cycle, internal cycles included, and the bus is a set of public pins
the machine services between ticks.

```rust
use emu198x_wdc_65c816::Wdc65c816;

let mut cpu = Wdc65c816::new();
let mut memory = vec![0u8; 1 << 24];
for _ in 0..1_000 {
    if cpu.bus_active() {
        if cpu.rw {
            cpu.data_in = memory[cpu.addr as usize];
        } else {
            memory[cpu.addr as usize] = cpu.data;
        }
    }
    cpu.tick();
}
```

`vda` and `vpa` say whether a cycle is an opcode fetch, an operand fetch, a
data access or an internal operation, which is what a 65C816 system needs to
time its bus. `vpb` and `mlb` mark vector reads and read-modify-write cycles.

The core is the CPU alone. The 5A22's DMA, multiply and divide units and
timers belong to the machine around it.

## Testing

The harness checks bus addresses, read/write direction, write data, VDA, VPA,
VPB, E, M, X and MLB, and the final registers and memory. CI runs the six
corrected `MVP`, `MVN`, `SBC (dp,X)` and `JSR (abs,X)` fixture files in strict
mode. Use the pinned
[SingleStepTests 65816 revision](https://github.com/SingleStepTests/65816/tree/307c63f5673c8c6b861c52f71ddb89212a227480)
for the full suite. From the workspace root, run:

```sh
git clone https://github.com/SingleStepTests/65816.git /tmp/65816-sst
git -C /tmp/65816-sst checkout --detach 307c63f5673c8c6b861c52f71ddb89212a227480
EMU198X_STRICT_FIXTURES=1 EMU198X_65816_SST_DIR=/tmp/65816-sst/v1 \
    cargo test --release --test single_step_tests -- --nocapture
```

A full run exercises 5,080,400 cases across 512 files. The four block-move
files contain 100 complete moves each.

## Provenance

The instruction sequences and the ALU are re-expressed from
[ares](https://github.com/ares-emulator/ares)'s `wdc65816` component (ISC
licence). Part of [Emu198x](https://github.com/emu198x/emu198x), a family of
cycle-accurate retro-computing emulator cores; versioned independently of the
suite.

Licensed GPL-2.0-or-later.
