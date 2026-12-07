# qemu64_baremetal – Codespace build and debug

Build the picojpeg bare-metal example (64-bit RISC-V) in a **GitHub Codespace** and debug it on **QEMU**,
using the Ashling RISC-V SDK. No hardware or VPN needed: QEMU runs inside the Codespace.

## What's in the repo

| Path | What it is |
|---|---|
| `CMakeLists.txt`, `toolchain.cmake`, `src/` | picojpeg example (CMake), built with the Ashling **RISC-V** SDK |
| `.devcontainer/` | Codespace definition: installs `libpixman`, which the SDK's QEMU needs |

## Getting started

1. **Open a Codespace**: repo page → green **`<> Code`** button → **Codespaces** tab → **Create codespace on main**.
2. **Install the Ashling extension and SDK** (first time per Codespace): in the **Extensions** view, install
   **Ashling RiscFree**, then from its **SDK Manager** download the **Linux RISC-V** SDK.
3. **Build**: in the **Ashling Project View**, under **SDK Selection** choose the **RISC-V** SDK, then
   **Build Actions → Build**. Output goes to `build/`, and `picojpeg.elf` is listed under **Binaries**.
4. **Debug**: add a **QEMU** debug configuration in the Ashling extension and start debugging.

## Troubleshooting

| Problem | Fix |
|---|---|
| `gdbserver exited with code 127` … `libpixman-1.so.0: cannot open shared object file` | Run `sudo apt-get install -y libpixman-1-0`, or **Codespaces: Rebuild Container** |
| Build fails with compiler errors | **SDK Selection** isn't the RISC-V SDK |
