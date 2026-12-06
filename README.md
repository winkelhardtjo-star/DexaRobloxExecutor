# Dexa Roblox Executor

Dark-themed C++ external Roblox executor skeleton built with ImGui.

Attaches to RobloxPlayerBeta.exe, resolves DataModel via FakeDataModel, provides multiline script editor.

## Status

This is the buildable skeleton. Script execution is a placeholder (status update only). Full Lua execution on current Roblox requires an internal DLL + Lua VM access or equivalent method.

## Build

Requires Visual Studio 2022/2026 with C++ desktop workload.

1. Clone this repo.
2. Download ImGui (v1.91.5 or similar) and place the `imgui` folder next to `src/`.
3. Copy the offset `.hpp` files into an `offsets/` folder (from the provided dump).
4. Copy `imgui_impl_win32.cpp/.h` and `imgui_impl_dx11.cpp/.h` into `src/`.
5. Open x64 Native Tools Command Prompt and run:

```
mkdir build
cd build
cmake .. -G "Visual Studio 18 2026" -A x64
cmake --build . --config Release
```

Binary: `build/Release/DexaExecutor.exe`

## Offsets

Offsets are version-specific. The ones used here match the Dec 1 2026 dump (version-a6be0dc9d0dd480e).

## Notes

- Run as Administrator if attach fails.
- DataModel resolution depends on current offsets remaining valid.
