Documentation regarding the emulator internals

# Quick links
- [Tests](tests).

# Architecture

Rough project structure. The core emulator is run in a separate thread. The emulator and some devices under it communicate with the main thread via mpsc channels. All devices are children of a Bus instance (devices.rs), which is passed to the CPU at every tick. The emu_debug file contains functions which talk to the main thread and can set the state of the emulator.

Device GUIs create the device panels on the GUI side. Each has mpsc rx/tx with the other ends passed to the device in the emulator.

![image](Developers/package_diag2.drawio.svg)


## Emulator internals
Code has been simplified for the sake of the explanation.
### Emulator
Emulator loop:

At startup, the main app creates a thread and calls emulator::run(). The run function creates the emulator, and then enters an infinite loop that calls emu.update().

```rust
pub fn run() {
    let mut emu = Emu::new();
    loop {
        emu.update();
    }
}
```

The bus struct contains every device, such as ram and keyboard. It is passed to CPU at every tick.

```rust
pub struct Emu {
    bus: Bus,
    cpu: CPU,
    // ...
}
```
In addition to tick(), the update function calls update functions of things such as timekeeping, performance monitor, and commands from main thread. Emu.tick() includes everything that has to be done every cycle: cpu.tick() and fast device updates.

```rust
    fn update(&mut self) {

        /* ... */

        if self.playing {
            if self.time_to_run() {

                // Cyclecount tells how many cycles in a frame
                for _ in 0..cyclecount {
                    self.tick();
                }
            } 
        }
        
    }
```
### CPU
cpu.tick() executes one full instruction.

IR and PC are updated first.

```rust
    pub fn tick(&mut self, bus: &mut Bus) {
        self.cu_ir = self.memread(bus, self.cu_pc);
        self.cu_pc += 1;
        self.exec_instruction(bus);
    }
```

exec_instruction() does three steps: break IR into pieces, fetch second operand, and execute the instruction.

```rust
    pub fn exec_instruction(&mut self, bus: &mut Bus) {
        let opcode = (self.cu_ir >> 24) as u16;
        let rj = (self.cu_ir >> 21) & 0x7;
        let mode = (self.cu_ir >> 19) & 0x3;
        let ri = (self.cu_ir >> 16) & 0x7;
        let addr = (self.cu_ir & 0xffff) as i16 as i32;

        self.cu_tr = self.fetch_second_operand(bus, mode, ri, addr);

        match opcode {
            NOP => {}
            STORE => {/* instruction code */}

            /* ... */

        }
    }
```

### Devices
devices.rs contains the Bus struct, which is the parent of all devices.
```rust
    pub struct Bus {
        pub(crate) ram: DevRAM,
        pub(crate) display: DevDisplayClassic,
        pub(crate) crt: DevCRT,
        pub(crate) kbd: DevKBD,
        pub(crate) rtc: DevRTC,
        pub(crate) pic: DevPIC,
    }
```

Every device implements the Device trait and at least one of the IO traits.

```rust
pub(crate) trait Device { /* */ }
pub(crate) trait MMIO { /* read and write funcs */ }
pub(crate) trait PMIO { /* read and write funcs */ }
```

CPU can access the devices by calling bus.read(), etc.

```rust
    /// MMIO
    pub(crate) fn read(&mut self, addr) -> Result<i32, ()> {
        match addr { /* match device */ }
    }
    pub(crate) fn write(&mut self, addr: u32, value) -> Result<(), ()> {
        match addr { /* match device */ }
    }
    /// PMIO
    pub(crate) fn read_port(&mut self, port) -> Result<i32, ()> {
        match port { /* match device */ }
    }
    pub(crate) fn write_port(&mut self, port, value) -> Result<(), ()> {
        match port { /* match device */ }
    }
```