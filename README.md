# ya-runtime-compute — Provider Setup

Single-file provider setup utility (`provider_setup.py`) for building the Cargo workspace, generating the ExeUnit descriptor JSON, configuring `EXE_UNIT_PATH`, and updating the `default` preset in `ya-provider.exe`.

## Prerequisites

- Rust toolchain (`cargo` and `rustc`) available in `PATH`
- Python 3.8 or later (standard library only, no third-party packages)
- Yagna provider binaries (`ya-provider.exe` and the `exe-unit` supervisor) installed on the host
- `ya-provider.exe` started at least once so that the `default` preset exists

## Quick Start

```powershell
# Preview all commands and descriptor JSON
python provider_setup.py --dry-run

# Run full provider setup and verify
python provider_setup.py --supervisor-path "C:\Program Files\golem\exe-unit.exe" --persist-env --verify
```

## Setup Workflow

1. **Build Workspace**
   Compiles all crates in the workspace:

   ```powershell
   cargo build --workspace
   ```

2. **Create ExeUnit Descriptor**
   Writes `ya-runtime-compute.json` with the configured `supervisor-path` and compiled `runtime-path`:

   ```json
[
  {
    "name": "compute",
    "version": "0.1.0",
    "supervisor-path": "C:\\Program Files\\golem\\exe-unit.exe",
    "runtime-path": "C:\\work\\ya-runtime-compute\\target\\debug\\ya-runtime-compute.exe",
    "description": "Custom execution runtime for Yagna provider nodes"
  }
]
   ```

3. **Set `EXE_UNIT_PATH`**
   Points `ya-provider.exe` to the descriptor JSON file:

   ```powershell
   $env:EXE_UNIT_PATH = "C:\work\ya-runtime-compute\ya-runtime-compute.json"
   ```

4. **Update Provider Preset**
   Replaces the default `wasmtime` runtime in preset `default` with `compute` and applies the configured pricing schedule:

   ```powershell
   ya-provider.exe preset update --name default --no-interactive --exe-unit compute --price Duration=0.0001 CPU=0.0001 "Init price=0.0000000000000001"
   ```

## Pricing Schedule

| Metric | Value | Unit |
| :--- | ---: | :--- |
| Duration | `0.0001` | GLM / sec |
| CPU | `0.0001` | GLM / CPU-sec |
| Init price | `0.0000000000000001` | GLM / activity |

## Verification

Confirm that `ya-provider.exe` loads the `compute` ExeUnit and lists the updated `default` preset:

```powershell
ya-provider.exe exe-unit list
ya-provider.exe preset list
```
