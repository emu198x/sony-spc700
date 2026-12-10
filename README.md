# sony-spc700

The Sony SPC700 (S-SMP), the Super Nintendo's sound CPU, as a Rust crate you
can use on its own, with a pin-level bus.

| Crate | Registry |
|---|---|
| [`emu198x-sony-spc700`](https://github.com/emu198x/sony-spc700/tree/main/crates/emu198x-sony-spc700) | [crates.io](https://crates.io/crates/emu198x-sony-spc700) |

Part of [Emu198x](https://emu198x.github.io/), a family of cycle-accurate
retro-computing emulators. The SNES machines use it.

## What it models

This is the CPU alone, not the whole sound module. It models:

- **The instruction set:** every opcode, with its bus cycles in the order the
  chip performs them, including the idle cycles in multiplies, divides,
  branches and stack work.
- **The pins:** each `tick()` is one CPU cycle. The CPU drives `addr`, `data`,
  `rw`, `idle` and `sync`. The host performs the access and puts read data on
  `data_in`. There is no bus trait and no callback.
- **Halting:** `SLEEP` and `STOP` stop the CPU, and the register state records
  which.
- **Reset:** the host loads PC from the IPL ROM's reset vector with
  `reset_to`.

The IPL ROM, the three timers and the `$F0`-`$FF` I/O registers belong to the
host, not the CPU.

It models a single SPC700 and makes no distinction between chip revisions.
The source does not distinguish them, and I have not checked whether any
revision behaves differently.

## Using it

```rust
use emu198x_sony_spc700::{BusCycle, Spc700};

let mut ram = [0u8; 0x10000];
let mut cpu = Spc700::new();
cpu.reset_to(0x0200);

for _ in 0..16 {
    cpu.tick();
    match cpu.bus_cycle() {
        BusCycle::Read(addr) => cpu.data_in = ram[usize::from(addr)],
        BusCycle::Write(addr, data) => ram[usize::from(addr)] = data,
        BusCycle::Idle => {}
    }
}
```

The [API documentation](https://docs.rs/emu198x-sony-spc700) is on docs.rs.

## How it is checked

Each row is a test in
[`tests/`](https://github.com/emu198x/sony-spc700/tree/main/crates/emu198x-sony-spc700/tests)
or in the crate's own unit tests.

| Area | Checked against |
|---|---|
| Every opcode: bus cycles, registers and RAM afterwards | [SingleStepTests/spc700](https://github.com/SingleStepTests/spc700) |
| The pin contract, and a few instructions run as a host would run them | Unit tests; the file names no outside source |

The SingleStepTests corpus is 97 MB and is not committed. If it is not
staged, the test skips itself and reports that it did, so a run that shows
the test passing may not have used the corpus.

The instruction bodies follow ares's SPC700, re-expressed in Rust. The
crate's documentation says so.

No test here compares the crate with a recording from a real SNES.

## Known accuracy bugs

Every Emu198x chip shares one issue tracker, in the
[emulator's repository](https://github.com/emu198x/emu198x/issues?q=is%3Aissue%20is%3Aopen%20label%3Achip%3Asony-spc700),
where this chip's issues carry the `chip:sony-spc700` label. This list was
last checked against it on 10 December 2026.

No accuracy bugs are open against this chip.

## Uncertainties

Nothing is recorded as uncertain.

## Not modelled

- **The rest of the sound module.** The IPL ROM, the timers and the
  `$F0`-`$FF` I/O registers are the host's job. The crate does not provide
  them.

## Reporting a difference from real hardware

Open an issue on
[emu198x/emu198x](https://github.com/emu198x/emu198x/issues/new/choose),
whether you use this crate on its own or inside the emulator. This
repository takes pull requests but not issues, so that every report is in
one place and nobody has to know which chip is at fault before filing.

The most useful reports name the console model and revision, include the
program or instruction sequence, and say what real hardware does and how you
know: a manual page, a recording, or a test from a suite.

## Contributing

See the [contributing guide](https://github.com/emu198x/.github/blob/main/CONTRIBUTING.md).
A fix should cite the hardware source it follows and come with a test that
fails without it.

## Releases and licence

The crate is versioned on its own and bumps only when it changes; see the
[changelog](https://github.com/emu198x/sony-spc700/blob/main/crates/emu198x-sony-spc700/CHANGELOG.md).
Releases go through release-plz: merging its release pull request tags the
crate and publishes it.

Licensed GPL-2.0-or-later.
