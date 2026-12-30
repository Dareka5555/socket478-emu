# socket478-emu

An emulator for Socket 478 generation (Pentium 4 generation) personal computers, written from scratch as a new implementation.

## Policy

- Host processors: x86-64 only, for performance
- Host operating systems: Windows and Linux only
- Processors: all desktop Socket 478 models as the final target, starting with Pentium 4 Willamette
- Intel chipsets: all except E7205
- Host multicore performance is supported
- Frontends: both SDL3 and Qt. Rendering: both Vulkan and OpenGL
- Execution: interpreter first for the minimal bootable configuration, dynamic recompilation after measurement

## Status

Design phase. No prototype yet.

## License

GNU General Public License version 2. See `LICENSE`.
