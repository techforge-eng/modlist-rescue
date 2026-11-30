# Build Guide — SSE Game Version Modifier

This document explains exactly how to build the application from source, for reviewers
(e.g. Nexus Mods file moderation) and for anyone who wants to compile it themselves.

The tool is a single C# source file compiled into one `.exe`. There are **no external
dependencies, no third-party libraries, and no bundled binaries** — it compiles with the
C# compiler that is already included in Windows.

---

## 1. What's in this repository

| File | Purpose |
|------|---------|
| `SSEGameVersionModifier.cs` | The entire program (one C# source file). |
| `build.bat` | One-click build script. Compiles the `.cs` into the `.exe`. |
| `techforge.ico` | The application icon (embedded into the exe at build time). |
| `.github/workflows/release.yml` | GitHub Actions workflow that builds the exe automatically on a clean Windows runner and attaches it to each release. |
| `README.md` | User-facing documentation. |
| `PUBLISH_GUIDE.md` | Notes for publishing releases. |
| `LICENSE` | MIT license. |

There is **no compiled `.exe` committed to the repository**. Every released exe is produced
from `SSEGameVersionModifier.cs` by the build steps below.

---

## 2. Requirements

- **Windows 10 or Windows 11** (any edition).
- **.NET Framework 4.x** — this ships with Windows 10/11 by default, so nothing needs to be
  installed. The build uses the C# compiler (`csc.exe`) that comes with it, located at:
  ```
  C:\Windows\Microsoft.NET\Framework64\v4.0.30319\csc.exe
  ```
- **No Visual Studio, no .NET SDK, and no NuGet packages are required.**

---

## 3. Build method A — one click (recommended)

1. Download or clone this repository.
2. Make sure `SSEGameVersionModifier.cs`, `build.bat`, and `techforge.ico` are in the same folder.
3. Double-click **`build.bat`**.
4. It produces **`SSEGameVersionModifier.exe`** in the same folder.

`build.bat` simply locates the Windows C# compiler and runs the compile command in section 5.

---

## 4. Build method B — reproducible build in GitHub Actions

Every release is built automatically, in public, from this same source — so the released exe
can be verified against the code.

- The workflow file is [`.github/workflows/release.yml`](.github/workflows/release.yml).
- It runs on a clean GitHub-hosted **`windows-latest`** runner.
- It runs the exact same compile command as `build.bat` (section 5).
- The resulting `SSEGameVersionModifier.exe` is uploaded as a build artifact and attached to
  the GitHub Release.

You can inspect any build's full log under the repository's **Actions** tab.

---

## 5. The exact compile command

Both build methods run this single command (line-wrapped here for readability):

```bat
csc.exe /nologo /target:exe /optimize+ ^
  /out:SSEGameVersionModifier.exe ^
  /win32icon:techforge.ico ^
  /codepage:65001 ^
  /r:System.dll ^
  /r:System.Core.dll ^
  /r:System.IO.Compression.dll ^
  /r:System.IO.Compression.FileSystem.dll ^
  SSEGameVersionModifier.cs
```

What the flags mean:

| Flag | Meaning |
|------|---------|
| `/target:exe` | Produce a console executable. |
| `/optimize+` | Enable compiler optimisations. |
| `/out:` | Output filename. |
| `/win32icon:` | Embed the application icon. |
| `/codepage:65001` | Treat the source as UTF-8. |
| `/r:System.dll`, `/r:System.Core.dll` | Standard .NET Framework references. |
| `/r:System.IO.Compression*.dll` | Used to unzip SteamCMD at runtime (standard .NET library). |

All four referenced assemblies are part of the standard .NET Framework installed with Windows.
No external or downloaded libraries are referenced.

---

## 6. What the program does at runtime (for reviewers)

So there are no surprises about its behaviour:

1. **Finds Steam and Skyrim SE** by reading the Steam path from the Windows registry and
   parsing Steam's own `libraryfolders.vdf` / `appmanifest` files.
2. **Verifies ownership** — it checks that the signed-in Steam account owns Skyrim SE and
   refuses to continue otherwise. It bundles no game files.
3. **Downloads SteamCMD** (Valve's official command-line Steam client) from Valve's own URL
   (`steamcdn-a.akamaihd.net`) into a `steamcmd` subfolder, if not already present.
4. **Runs SteamCMD** to download the chosen game version's depots, using the user's own Steam
   account. The user types their own Steam credentials directly into SteamCMD; the program
   never handles, sees, or stores them.
5. **Copies the downloaded official game files** into the user's Skyrim Special Edition folder.
6. **Writes a log** into the Skyrim folder.

This download-and-launch-SteamCMD behaviour, plus the program's wait-loops during downloads,
is what triggers the generic/heuristic antivirus flags seen on VirusTotal
(e.g. `...MSIL_Heur.A`, `...PE04CAN`). These are false positives inherent to an unsigned
.NET utility that fetches and runs another tool; the full source here shows exactly what it does.

---

## 7. License

MIT — see [LICENSE](LICENSE). © 2026 Alex Morton (Tech-Forge).
