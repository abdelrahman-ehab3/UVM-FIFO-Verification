# UVM FIFO Verification

A UVM verification environment for a synchronous FIFO, with constrained-random sequences, a scoreboard, functional coverage, and SystemVerilog assertions. The RTL is from Kareem Waseem's *Digital Verification using SV & UVM* course; I found and fixed 6 bugs (marked `//bug N` in `RTL/FIFO.sv`).

## Environment

```
FIFO_test
 └── FIFO_env
      ├── FIFO_agent ── sequencer · driver · monitor
      ├── FIFO_sb       (scoreboard)
      └── FIFO_cov      (functional coverage)
FIFO_cfg  (virtual interface config)     FIFO_sva  (assertions bound to DUT)
```

The test runs five sequences in order: reset, write-only, read-only, simultaneous read/write, and fully randomized.

## Results

| Metric | Result |
|--------|--------|
| Assertion coverage | 100% (15 assertions) |
| Functional coverage | 100% (25/25 bins) |
| Branch coverage | 100% (28/28) |
| Statement coverage | 100% (30/30) |
| Toggle coverage | 100% (20/20) |

## Repository layout

```
RTL/    FIFO.sv                  # DUT with bug fixes
tb/     UVM components, sequences, SVA, interface, top
sim/    run.do, src_files.list
docs/   Report.pdf, FIFO_Verification_Plan.xlsx, coverage and assertion reports
```

`docs/assertion_report_before fixing rtl.txt` shows the assertion results on the original buggy RTL.

## Running

Requires QuestaSim with UVM. `src_files.list` uses bare file names, so copy the files from `RTL/` and `tb/` into `sim/` (or edit the paths), then:

```
cd sim
vsim -do run.do
```

`run.do` compiles with coverage enabled, runs, saves `FIFO_top.ucdb`, and writes the assertion and functional coverage reports.
