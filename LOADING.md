# Trusted Windows loading paths

The utility resolves `nvapi64.dll`, `nvml.dll`, and `nvidia-smi.exe` under the
directory returned by `GetSystemDirectoryW`. It does not fall back to application,
current-directory, or PATH copies when these files are unavailable there.

DLLs are loaded using `LoadLibraryExW` with `LOAD_LIBRARY_SEARCH_SYSTEM32`.
`SetDefaultDllDirectories` also restricts subsequent default DLL resolution to
System32; failure to apply this restriction aborts the program. This requires
Windows 8 or newer (including the Windows 11 test environment).

The `nvidia-smi` query uses `CreateProcessW` with an explicit executable path,
quoted command line, System32 working directory, redirected output, and a
10-second timeout. It does not use a shell or `COMSPEC`. NVML query state is
published only after successful initialization and device-handle acquisition.

These changes prevent the utility's own lookup paths from selecting neighboring
or PATH-provided copies. They do not authenticate files independently of Windows
directory protections, change the private NVAPI contract, or establish whether a
particular platform power restriction is safe to override. The setter, watcher,
GPU-selection logic, and PowerShell launcher are otherwise unchanged.

## Validation performed

Built for x86-64 Windows using Zig 0.14.1's C compiler:

```text
zig cc -target x86_64-windows-gnu -O2 -Wall -Wextra -Werror -static -o gpu-uncap.exe gpu-uncap.c
```

On Windows 11, Dell G16 7630, RTX 4070 Laptop GPU, NVIDIA driver 616.87:

* `gpu-uncap.exe -r` returned `nvml: 45 W   nvidia-smi: 45 W`, exit 0.
* The same read-only check passed with invalid `nvml.dll`, `nvapi64.dll`, and
  `nvidia-smi.exe` decoys in the executable directory, current directory, and
  the sole PATH directory, with COMSPEC pointing to an invalid decoy as well.
  Read-only mode exercises NVML and the external diagnostic query; it does not
  load NVAPI or call its setter.
* PE import inspection confirmed x86-64 and the restricted-loading/process APIs,
  with no `LoadLibraryW/A`, `_popen`, `popen`, or `system` imports.
* A separately authorized single invocation subsequently returned
  `1 GPU(s) accepted; limit 45 W -> 115 W`, exit 0. The 115 W ceiling held through
  30 subsequent samples. This was a desktop/background-activity observation,
  not a sustained-load test. No watcher or startup entry was installed.

The partial-NVML-initialization failure and diagnostic-process timeout paths were
reviewed in source but were not fault-injected. Tests on other driver versions
and older Windows versions remain unperformed.
