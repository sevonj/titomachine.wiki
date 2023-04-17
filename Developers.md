Documentation regarding the emulator internals

# Quick links
- [Tests](tests).

# Architecture

Rough project structure. The core emulator is run in a separate thread. The emulator and some devices under it communicate with the main thread via mpsc channels. All devices are children of a Bus instance (devices.rs), which is passed to the CPU at every tick. The emu_debug file contains functions which talk to the main thread and can set the state of the emulator.

Device GUIs create the device panels on the GUI side. Each has mpsc rx/tx with the other ends passed to the device in the emulator.

![image](Developers/package_diag.drawio.svg)
