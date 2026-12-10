# wdc-65c816

The WDC 65C816, the 16-bit 6502, as a Rust crate you can use on its own. It
is cycle-stepped, with a pin-level bus.

| Crate | Registry |
|---|---|
| [`emu198x-wdc-65c816`](https://github.com/emu198x/wdc-65c816/tree/main/crates/emu198x-wdc-65c816) | [crates.io](https://crates.io/crates/emu198x-wdc-65c816) |

Part of [Emu198x](https://emu198x.github.io/), a family of cycle-accurate
retro-computing emulators. The SNES uses it as the core of the Ricoh 5A22,
and the C64's SuperCPU uses it too. The 65C816 is also the CPU of the Apple
IIGS and the SA-1.

## What it models

This is the CPU alone. It models:

- **The instruction set:** native and emulation mode, with the M and X width
  flags, including the extra internal cycles the datasheet counts.
- **The pins:** each `tick` is one CPU cycle, internal cycles included. The
  bus is a set of public fields the machine services between ticks: `addr`
  (24 bits), `rw`, `data` and `data_in`. The status outputs `vda`, `vpa`,
  `vpb` and `mlb`, plus the E, M and X outputs, say what kind of cycle it is.
- **The inputs:** `rdy`, `irq`, `nmi`, `abort` and `res`.
- **Stopped states:** `WAI` and `STP`.

The core owns no memory. The machine around it supplies the bus, and the
5A22's DMA, multiply and divide units and timers belong to that machine.

It models a single 65C816 and makes no distinction between silicon
revisions. The source does not distinguish them, and I have not checked
whether any revision behaves differently.

## Using it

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

The [API documentation](https://docs.rs/emu198x-wdc-65c816) is on docs.rs.

## How it is checked

Each row is a group of tests in
[`tests/`](https://github.com/emu198x/wdc-65c816/tree/main/crates/emu198x-wdc-65c816/tests)
or in the crate's own unit tests.

| Area | Checked against |
|---|---|
| Every instruction, cycle by cycle: address, read or write, write data, VDA, VPA, VPB, E, M, X and MLB, then the final registers and memory | [SingleStepTests 65816](https://github.com/SingleStepTests/65816) |
| Reset, interrupts, `WAI` and `STP`, and the RDY and RES inputs | Unit tests in the crate; the file names no outside source |

The SingleStepTests corpus is 2.8 GB and is not committed. The full suite is
5,080,400 cases across 512 files. CI runs only six files, with the pinned
fixture revision, in strict mode: the corrected `MVP`, `MVN`, `SBC (dp,X)`
and `JSR (abs,X)` files, 20,400 cases in all. Without the corpus staged, the
test skips itself. To run the full suite against the pinned
[revision](https://github.com/SingleStepTests/65816/tree/307c63f5673c8c6b861c52f71ddb89212a227480):

```sh
git clone https://github.com/SingleStepTests/65816.git /tmp/65816-sst
git -C /tmp/65816-sst checkout --detach 307c63f5673c8c6b861c52f71ddb89212a227480
EMU198X_STRICT_FIXTURES=1 EMU198X_65816_SST_DIR=/tmp/65816-sst/v1 \
    cargo test --release --test single_step_tests -- --nocapture
```

The instruction sequences and the ALU are re-expressed from ares's
`wdc65816` component. The address an internal cycle presents, and the bus
status of every cycle, follow the SingleStepTests corpus.

No test here compares the crate with a recording from real hardware.

## Known accuracy bugs

Every Emu198x chip shares one issue tracker, in the
[emulator's repository](https://github.com/emu198x/emu198x/issues?q=is%3Aissue%20is%3Aopen%20label%3Achip%3Awdc-65c816),
where this chip's issues carry the `chip:wdc-65c816` label. This list was
last checked against it on 10 December 2026.

No accuracy bugs are open against this chip.

## Uncertainties

Nothing is recorded as uncertain.

## Not modelled

- **The rest of the machine.** The 5A22's DMA, multiply and divide units and
  timers belong to the machine around the CPU. The crate does not provide
  them.

## Reporting a difference from real hardware

Open an issue on
[emu198x/emu198x](https://github.com/emu198x/emu198x/issues/new/choose),
whether you use this crate on its own or inside the emulator. This
repository takes pull requests but not issues, so that every report is in
one place and nobody has to know which chip is at fault before filing.

The most useful reports name the machine and CPU revision, include the
program or instruction sequence, and say what real hardware does and how you
know: a manual page, a recording, or a test from a suite.

## Contributing

See the [contributing guide](https://github.com/emu198x/.github/blob/main/CONTRIBUTING.md).
A fix should cite the hardware source it follows and come with a test that
fails without it.

## Releases and licence

The crate is versioned on its own and bumps only when it changes; see the
[changelog](https://github.com/emu198x/wdc-65c816/blob/main/crates/emu198x-wdc-65c816/CHANGELOG.md).
Releases go through release-plz: merging its release pull request tags the
crate and publishes it.

Licensed GPL-2.0-or-later.
