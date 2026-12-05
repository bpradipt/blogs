---
title: "A LiteX Primer for the SoC and Confidential Computing Series"
description: "A concise LiteX primer: Migen modules, CSRs, SoCCore, Builder, the Verilator simulator and custom firmware, as used in the SoC and Confidential Computing labs."
image: /assets/diagrams/layers.png
tags: [litex, soc, confidential-computing]
series: "SoC and Confidential Computing"
series_part: "Primer"
---

This primer is for readers of the SoC and Confidential Computing series ([lab repository](https://github.com/bpradipt/confidential-computing-soc-labs)). Each lab in the series builds a small SoC using [LiteX](https://github.com/enjoy-digital/litex) and runs it in simulation. Here, you’ll find concise explanations of the LiteX concepts used throughout the labs, such as Migen modules, CSRs, the platform, SoCCore, Builder, and the simulator, as well as how to build and load custom firmware. The primer also clarifies how the labs’ workflow relates to standard LiteX practices like litex-boards and the official command-line tools.

**Posts in the series:**

1. [Foundations of Trust in System-on-Chip (SoC)]({{ '/2026-11-17/soc-root-of-trust/' | relative_url }}) — Root of Trust hardware, fuses, lock bits, secure boot, and measured boot (`soc-rot-lab`)
2. [Proving What Runs]({{ '/2026-11-19/cc-attestation/' | relative_url }}) — DICE key derivation, remote attestation, and key release (`cc-attest-lab`)
3. [Teaching Trustee a New TEE]({{ '/2026-11-19/trustee-attestation/' | relative_url }}) — integrating the lab chip with Confidential Containers Trustee (`trustee-lab`)
4. [Taking the Host Out of the Protocol]({{ '/2026-11-19/tls-attestation/' | relative_url }}) — terminating BearSSL TLS inside the bare-metal TEE (`tls-lab`)

---

## What is LiteX?

LiteX is a Python framework for designing system-on-chips (SoCs). You describe the hardware in Python, and LiteX generates Verilog code from Python. You can use the generated Verilog code to build an FPGA bitstream or run a simulation. 

LiteX consists of the following main layers:


![LiteX stack layers and how each is used in the series: Migen for the Root of Trust block, LiteX cores for CPU, buses, memories, and UART, SoC builder for make_soc(), Verilator as the build backend, and LiteX software libraries and linker scripts for ROM and firmware]({{ '/assets/diagrams/layers.png' | relative_url }})

Then there are ecosystem projects like: LiteDRAM, LiteEth, LiteSPI, LiteSDCard and more ([Cores-Ecosystem](https://github.com/enjoy-digital/litex/wiki/Cores-Ecosystem)). [litex-boards](https://github.com/litex-hub/litex-boards) adds platform and target files for hundreds of FPGA boards.

---

## Three ways to use LiteX

![Three ways to use LiteX: CLI tools such as litex_sim for ready-made SoCs, litex-boards targets for FPGA boards, and custom Python SoC scripts like rot_soc.py, cc_soc.py, trustee_soc.py, and tls_soc.py for custom hardware and boot flows]({{ '/assets/diagrams/three-ways.png' | relative_url }})

The LiteX documentation primarily focuses on the first two ways. The series uses the third, for the following reasons:

* It adds a custom peripheral, the Root of Trust block, which no CLI flag provides.
* It replaces the LiteX BIOS with its own boot ROM, because the ROM is the subject of the series.
* It drives the simulator from Python to play the fab, the vendor, the attacker and the host around the chip.

The core pattern is the same. The `litex_sim` is a python script (`litex/tools/litex_sim.py`) that builds a SimSoC class with SoCCore and runs Builder. A litex-boards target, such as `litex_boards/targets/digilent_arty.py`, follows the same pattern with a real board’s platform.
The lab scripts are smaller versions of that pattern, so reading litex_sim.py after the labs is a good way to see what else LiteX can do.

A quick look at the stock simulator, before you build your own:

```bash
litex_sim --cpu-type=vexriscv           # builds and boots a SoC with the LiteX BIOS
litex_sim --cpu-type=vexriscv --help    # every option: Ethernet, SDRAM, tracing, ...
```

---

## What is Migen?

Hardware is a set of signals and the rules that drive them. Migen expresses both in Python:

```python
from migen import *
from litex.gen import LiteXModule

class Blinky(LiteXModule):
    def __init__(self):
        self.led = Signal()           # one bit of hardware state or wire
        counter  = Signal(24)         # 24 bits
        self.sync += counter.eq(counter + 1)          # flip-flops: update on every clock edge
        self.comb += self.led.eq(counter[23])         # logic: holds at all times
```

The pieces we will be using in the series:

- **`Signal(n)`**: an n-bit wire or register.
- **`self.comb += …`**: combinational logic. The assignment holds continuously, like a wire.
- **`self.sync += …`**: synchronous logic. The assignment happens on each clock edge, so the target becomes a flip-flop.
- **`If(cond, …).Elif(…).Else(…)`**: conditional assignments. In `sync`, a condition decides whether a flip-flop takes a new value.
- **`Mux(sel, a, b)`**: a multiplexer, `a` when `sel` is 1. The Root of Trust uses `Mux(locked, 0, fuse)` to cut the fuses off the bus.
- **`Cat(a, b, …)`**: concatenation, first argument in the lowest bits.
- **`Memory(width, depth, init=…)`**: a RAM or ROM array. `get_port()` gives a read or write port, and LiteX writes the `init` contents to an `.init` file.

Note that both **LiteX `LiteXModule` and Migen's `Module`** describe a block of hardware. `LiteXModule` adds automatic registration. Assigning a module to an attribute (`self.rot = RootOfTrust(…)`) adds it as a submodule. It also collects the block's CSRs (`AutoCSR`) and documentation (`AutoDoc`). With plain Migen you'd write `self.submodules.rot = …`. New LiteX code uses `LiteXModule`.

For details, refer to the Migen [manual](https://m-labs.hk/migen/manual/).

---

## CSRs: bridging software and hardware

A Control and Status Register (CSR) is a hardware register at a fixed address that lets the CPU read or write its value. LiteX provides three types of CSRs:

![Three LiteX CSR classes: CSRStatus driven by hardware and read by the CPU (such as fuse_digest, locked, uds), CSRStorage written by the CPU and read by hardware with a one-cycle .re strobe (such as lock, meas_stage), and raw CSR with no storage (such as sim_finish)]({{ '/assets/diagrams/csrs.png' | relative_url }})

Here is the Root of Trust block that we'll use, minus its fuses:

```python
class RootOfTrust(LiteXModule):
    def __init__(self):
        self.lock   = CSRStorage(1)
        self.locked = CSRStatus(1)

        locked = Signal()
        self.sync += If(self.lock.re & self.lock.storage[0], locked.eq(1))   # sticky until reset
        self.comb += self.locked.status.eq(locked)
```

LiteX takes care of the following things:

1. **Collection.** `LiteXModule` finds every CSR attribute in the block.
2. **Addressing.** The SoC gives each block a 2 KiB slot (`csr_paging = 0x800`) in the CSR region, and each register its offset inside the slot. Registers wider than 32 bits take several words, most significant word first (`csr_ordering = "big"`).
3. **Bus logic.** LiteX bridges the CPU's Wishbone bus to a simple CSR bus and generates the decoding.
4. **Headers.** The build writes `csr.h` with an address and accessor functions for every register:

```c
#define CSR_ROT_LOCK_ADDR (CSR_BASE + 0x868L)
static inline void rot_lock_write(uint32_t v) { csr_write_simple(v, CSR_BASE + 0x868L); }
static inline uint32_t rot_locked_read(void) { return csr_read_simple(CSR_BASE + 0x86cL); }
```

The names follow `<block>_<register>`, from the attribute names in Python. For registers wider than 64 bits, LiteX generates only the address, and the firmware reads word by word with `csr_read_simple(addr + 4 * i)`. Read the [CSR Bus](https://github.com/enjoy-digital/litex/wiki/CSR-Bus) for details.

---

## Platform and `SoCCore`

### The platform: connecting the chip to its environment

A **platform** specifies how the chip connects to the outside world, including pins, clocks, and connectors. On an FPGA board, the platform lists the physical pins used. In a simulation, it lists the signals that the simulator modules use or control.
Here is an example (simulator) platform showing clocks and serial port.

```python
from litex.build.generic_platform import Pins, Subsignal
from litex.build.sim import SimPlatform
from litex.build.io import CRG

_io = [
    ("sys_clk", 0, Pins(1)),
    ("sys_rst", 0, Pins(1)),
    ("serial", 0,
        Subsignal("source_valid", Pins(1)), Subsignal("source_ready", Pins(1)), Subsignal("source_data", Pins(8)),
        Subsignal("sink_valid",   Pins(1)), Subsignal("sink_ready",   Pins(1)), Subsignal("sink_data",   Pins(8)),
    ),
]
platform = SimPlatform("SIM", _io)
```
    
### `SoCCore`: the standard SoC

`SoCCore` builds a complete SoC from a few arguments. The labs in the series use the same call, varying the memory sizes:

```python
from litex.soc.integration.soc_core import SoCCore

soc = SoCCore(platform, clk_freq=int(1e6),
    cpu_type                 = "vexriscv",       # a 32-bit RISC-V core
    uart_name                = "sim",            # a UART connected to the simulator's "serial" pads
    integrated_rom_size      = 0x10000,          # on-chip ROM; the CPU starts here
    integrated_rom_init      = rom_words,        # 32-bit words; empty means "put the LiteX BIOS here"
    integrated_sram_size     = 0x4000,           # on-chip RAM for stack and data
    integrated_main_ram_size = 0x10000,          # a bigger RAM; the labs load firmware into it
    integrated_main_ram_init = firmware_words,
)
soc.crg = CRG(platform.request("sys_clk"))
soc.rot = RootOfTrust()                          # a custom peripheral: assign it as an attribute
```


This setup provides a CPU, a Wishbone interconnect, three types of memory (ROM, SRAM, and main RAM), a UART, a timer, a control block (ctrl), and the CSR bridge. The CPU determines the memory map. For VexRiscv, the default layout assigns ROM to 0x0000_0000, SRAM to 0x1000_0000, main RAM to 0x4000_0000, and CSRs to 0xF000_0000. These addresses are documented in mem.h during the build process.

Additional calls used in the series:

* **soc.add_uart(name, uart_name, uart_pads)** adds another UART to the SoC. However, the simulator’s bridges only recognise pads named `serial`, so the labs use just one UART.
* **platform.add_debug(soc)** introduces three simulation helpers as CSRs: `sim_finish` (lets firmware stop the simulation), `sim_trace` (controls waveform recording), and `sim_marker`.

For more options such as alternative CPUs, SDRAM models, Ethernet, or video, the [SoC Simulator](https://github.com/enjoy-digital/litex/wiki/SoC-Simulator) and [CPUs](https://github.com/enjoy-digital/litex/wiki/CPUs) wiki pages list the alternatives.

---

## `Builder`: from Python to hardware

`Builder` takes your SoC description written in Python and generates all the files needed for synthesis or simulation. For simulation, it produces a process that can directly run and emulate the SoC:

```python
from litex.build.sim.config import SimConfig
from litex.soc.integration.builder import Builder

sim_config = SimConfig()
sim_config.add_clocker("sys_clk", freq_hz=int(1e6))
sim_config.add_module("serial2console", "serial")     # UART <-> the simulator's stdin/stdout

Builder(soc, output_dir="build").build(sim_config=sim_config)
```

It produces this tree:

```
build/
├── gateware/
│   ├── sim.v                    the whole SoC in Verilog
│   ├── sim_rom.init, sim_main_ram.init, sim_otp.init   memory contents, read at power-on
│   └── obj_dir/Vsim             the Verilator simulator, after compilation
└── software/
    ├── include/generated/       csr.h, mem.h, soc.h, regions.ld, variables.mak, ...
    ├── libc/, libbase/, libcompiler_rt/   libraries for your firmware
    └── bios/                    the LiteX BIOS, if the ROM is empty
```

---

## What to expect from a run: INFO:SoC to the reset vector

Before the boot ROM starts, a lab run prints three kinds of output lines. Each set comes from a different program and corresponds to a different stage in the process. Knowing this will help you understand what is happening as you play with the lab.

![Four stages of a lab run: 1. Assembly by SoCCore and Builder producing sim.v and .init files, 2. Compile via make and Verilator producing obj_dir/Vsim and module .so plugins, 3. Starting of the simulator loading modules and sim_config.js, and 4. Power on reaching the reset vector at 0x0]({{ '/assets/diagrams/run-stages.png' | relative_url }})

### `INFO:SoC`: Building the SoC using Python

The `INFO:SoC…` lines show a step-by-step log of `SoCCore` assembling your chip. Reviewing these messages is the quickest way to confirm your SoC’s configuration and verify that all components are included as intended:

```bash
INFO:SoCCSRHandler:32-bit CSR Bus, 32-bit Aligned, 16.0KiB Address Space, 2048B Paging, big Ordering (Up to 32 Locations).
INFO:SoC:CPU vexriscv overriding sram mapping from 0x01000000 to 0x10000000.
INFO:SoC:CPU vexriscv setting reset address to 0x00000000.
INFO:SoC:RAM rom added Origin: 0x00000000, Size: 0x00010000, Mode:  RX, Cached:  True, Linker: False.
INFO:SoC:RAM main_ram added Origin: 0x40000000, Size: 0x00010000, Mode: RWX, Cached:  True, Linker: False.
INFO:SoCCSRHandler:rot CSR allocated at Location 1.
INFO:SoCCSRHandler:uart CSR allocated at Location 6.
```

### Compiling: one simulator with many modules

`Vsim` has two parts:

- **The chip.** Verilator translates `sim.v` and the CPU's Verilog (`VexRiscv.v`) into C++ and compiles them. Everything inside the SoC lives here.
- **The simulator core.** A small C program from `litex/build/sim/core/` (`sim.c`, `veril.cpp`, `pads.c`) runs the clock loop and connects the chip's pads to plug-in modules.

The modules are the outside world: a clock source, a console, Ethernet, an I2C EEPROM, a JTAG port, a QEMU bridge. Each is a directory in `litex/build/sim/core/modules/`, and the build compiles *all* of them into `build/gateware/modules/*.so`, whether your SoC uses them or not.

### `[module] loaded`: the simulator starts

When `Vsim` starts, it opens every `.so` in `modules/` with `dlopen`, and each module prints that it loaded:

```
[gmii_ethernet] loaded (0x55841fa7c2f0)
[qemu_axi] loaded (0x55841fa7c2f0)
[serial2console] loaded (0x55841fa7c2f0)
[spdeeprom] loaded (addr = 0x0)
[clocker] loaded
...
[clocker] sys_clk: freq_hz=1000000, phase_deg=0
```

So `[gmii_ethernet] loaded` means the code is in memory, not that the chip has an Ethernet port. Next, `Vsim` reads `sim_config.js`, which `SimConfig` wrote from your script, and creates a session only for the modules listed there. 
For the lab we use two modules as shown below:

```json
{
    "module": "clocker",
    "interface": [
        "sys_clk"
    ],
    "args": {
        "freq_hz": 1000000,
        "phase_deg": 0
    },
    "tickfirst": true
},
{
    "module": "serial2console",
    "interface": [
        "serial",
        "sys_clk"
    ]
},
{
    "timebase": 500000
}

```

Each `interface` entry names pads from the platform's `_io` list. `clocker` drives `sys_clk`. `serial2console` connects the UART's `serial` pads to the simulator's stdin and stdout, which is how `printf` in the firmware reaches your terminal, and how the host talks to the chip. The `[clocker] sys_clk: …` line comes from creating the clocker's session.

### The run loop

The simulator advances time in steps of `timebase`, 500,000 ps here, which is half a period of the 1 MHz clock:

![Simulator run loop]({{ '/assets/diagrams/sim-run-loop.png' | relative_url }})

`eval()` is the Verilated chip. On a rising clock edge, every `self.sync` assignment in every block takes effect, and every `self.comb` assignment settles. The loop stops when the firmware writes `sim_finish`. That write prints the closing `[sim] sys_clk=1.000MHz, simulated=…, elapsed=…` line, which shows how fast the simulation ran compared with real time.

### Power-on: from reset to `[rom] reset vector reached`

This is the flow:

1. **Memory contents.** `sim.v` declares each memory with an `initial` block that calls `$readmemh("sim_rom.init", rom)`, and the same for `sim_main_ram.init`, `sim_sram.init` and `sim_otp.init`. Verilator runs those blocks when the model starts, so the boot ROM, the firmware and the fuses are in place at time zero.
2. **Reset.** The CRG holds the `sys` clock domain in reset at power-on and releases it after the first clock edge.
3. **The first fetch.** VexRiscv leaves reset at its reset address, `0x0000_0000`. That address belongs to the ROM, so the first instruction it runs is the boot ROM's `crt0`, which sets up the stack and calls `main()`.
4. **The first output.** `main()` calls `uart_init()` and `printf()`. Each byte goes through the UART's registers to its pads, `serial2console` picks it up on the next tick, and `[rom] reset vector reached` appears on your terminal.

---

## Build your own firmware

LiteX's generated `variables.mak` and its `common.mak` give your firmware's Makefile the compiler, flags, include paths and library list for the SoC you built:

```make
BUILD_DIR?=../build
include $(BUILD_DIR)/software/include/generated/variables.mak
include $(SOC_DIRECTORY)/software/common.mak

VPATH = $(CPU_DIRECTORY)                 # crt0.S: the CPU's start-up code

LINK = $(CC) $(LDFLAGS) -N -o $@ $^ $(PACKAGES:%=-L$(BUILD_DIR)/software/%) \
       -Wl,--start-group $(LIBS:lib%=-l%) -Wl,--end-group -Wl,--gc-sections

bootrom.elf: crt0.o bootrom.o
	$(LINK) -T $(BIOS_DIRECTORY)/linker.ld                 # code in ROM, data and stack in SRAM
firmware.elf: crt0.o firmware.o
	$(LINK) -T $(SOC_DIRECTORY)/software/demo/linker.ld    # everything in main RAM

%.bin: %.elf
	$(OBJCOPY) -O binary $< $@
%.o: %.c
	$(compile)
%.o: %.S
	$(assemble)
```

The two linker scripts come with LiteX. The BIOS one suits code that runs from ROM. The demo one suits an application in main RAM. `crt0.S` sets up the stack, copies initialized data, clears `.bss` and calls `main()`.

Following is the code snippet:

```c
#include <generated/csr.h>     /* register addresses and accessors */
#include <generated/mem.h>     /* ROM_BASE, SRAM_BASE, MAIN_RAM_BASE, ... */
#include <libbase/uart.h>
#include <stdio.h>

int main(void)
{
    uart_init();
    printf("hello\n");                   /* printf goes to the UART */
    rot_lock_write(1);                   /* a generated CSR accessor */
    sim_finish_finish_write(1);          /* stop the simulator */
    return 0;
}
```

LiteX's C library is small so you'll have to write some custom helpers as per your requirements. `system.h` adds `flush_cpu_icache()`, which a boot ROM must call before it jumps to code that it has loaded or measured.

### Getting firmware into the chip

The following are the different mechanisms:

![Four ways firmware is loaded into the SoC: build-time ROM init for boot ROMs, build-time main RAM init for simulated firmware, BIOS serial boot via litex_term for FPGA boards, and BIOS booting from flash, SD card, or Ethernet for larger systems like Linux]({{ '/assets/diagrams/firmware.png' | relative_url }})

For a starting point, `litex_bare_metal_demo --build-path=build/<target>` creates a demo application with a Makefile like the one above. The [Load Application Code To CPU](https://github.com/enjoy-digital/litex/wiki/Load-Application-Code-To-CPU) page walks through the BIOS options.

---

## Some gotchas I ran into

Working through these simulated labs surfaced a handful of LiteX and Verilator quirks—around rebuild caching, memory initialization, UART bridging, and waveform formats—that explain why the lab scripts are structured the way they are:

![Summary of nine LiteX and Verilator gotchas and their lab fixes: build(run=False) compile steps, hashing sim.v without timestamp comments, using Memory for .init files, keeping timer0 for libbase, setting integrated_rom_initialized, multiplexing one serial UART, chunked TCP MORE reads, saying HELLO before uart_init, and recording VCD instead of FST]({{ '/assets/diagrams/gotchas.png' | relative_url }})

---

## Next in the series

Once you're comfortable with these building blocks, start with the first hands-on lab: [Foundations of Trust in System-on-Chip (SoC): Building a Mental Model from Boot to Root of Trust]({{ '/2026-11-17/soc-root-of-trust/' | relative_url }}).

---

## References

**LiteX**
- [LiteX repository](https://github.com/enjoy-digital/litex) and [wiki home](https://github.com/enjoy-digital/litex/wiki/Home)
- [Installation](https://github.com/enjoy-digital/litex/wiki/Installation): `litex_setup.py`, toolchains
- [Tutorials and resources](https://github.com/enjoy-digital/litex/wiki/Tutorials-Resources): talks, courses and examples
- [SoC Simulator](https://github.com/enjoy-digital/litex/wiki/SoC-Simulator): `litex_sim` and its options
- [CSR Bus](https://github.com/enjoy-digital/litex/wiki/CSR-Bus) and [Wishbone Bus](https://github.com/enjoy-digital/litex/wiki/Wishbone-Bus)
- [CPUs](https://github.com/enjoy-digital/litex/wiki/CPUs): the CPU cores LiteX supports
- [Load Application Code To CPU](https://github.com/enjoy-digital/litex/wiki/Load-Application-Code-To-CPU): BIOS boot options, `litex_term`
- [Use Host Bridge to control/debug a SoC](https://github.com/enjoy-digital/litex/wiki/Use-Host-Bridge-to-control-debug-a-SoC): `litex_server` and `litex_cli`, to read and write CSRs from a host
- [Reuse a (System)Verilog, VHDL, Amaranth, Spinal HDL, Chisel core](https://github.com/enjoy-digital/litex/wiki/Reuse-a-(System)Verilog,-VHDL,-Amaranth,-Spinal-HDL,-Chisel-core): bringing in hardware written elsewhere
- [Run Linux on your SoC](https://github.com/enjoy-digital/litex/wiki/Run-Linux-On-Your-SoC) and [linux-on-litex-vexriscv](https://github.com/litex-hub/linux-on-litex-vexriscv)
- `litex/tools/litex_sim.py` and `litex/soc/software/demo/` in the repository: worked examples of a simulated SoC and a firmware build

**Boards and tutorials**
- [litex-boards](https://github.com/litex-hub/litex-boards): platform and target files for real FPGA boards
- [fpga_101](https://github.com/litex-hub/fpga_101): hands-on FPGA lessons with Migen and LiteX

**Additional**
- [Migen manual](https://m-labs.hk/migen/manual/) and the wiki's [Migen-Amaranth](https://github.com/enjoy-digital/litex/wiki/Migen-Amaranth) page
- [VexRiscv](https://github.com/SpinalHDL/VexRiscv): the CPU core used in the labs
- [Verilator](https://www.veripool.org/verilator/): the simulator backend
