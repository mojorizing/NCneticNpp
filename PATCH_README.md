# NCneticNpp — PathPilot G20/G21 patch (2026-12-06)

Based on NCalu/NCneticNpp, commit 0bf01208c7cc403d4f038190c528f5e5a8377d6b
(MIT licence, see LICENSE). Only the files listed below are changed.

## v3 -- v2 run went red: stale Debug DLL references (2026-12-06, fixed 2026-12-06)

Kevin pushed v2 and the `Build Release x64` step failed after 16 s with
`warning MSB3245: Could not resolve this reference ... "NCneticCore"` /
`"NCneticCore.View"`, then dozens of `error CS0246` (`ncMove`, `ncJob`,
`XmlColor`, `NCneticCore` not found) -- while `NCneticCore` itself built
fine to `bin\Release\NCneticCore.dll`. Root cause, in the original
project, not the patch: the other two projects referenced the core
libraries as *file* references with a hard-coded HintPath to
`..\NCneticCore\bin\Debug\NCneticCore.dll` (and
`..\NCneticCore.View\bin\Debug\NCneticCore.View.dll`). On a fresh
checkout those Debug DLLs do not exist -- they only existed on the
author's machine because he had built Debug there first -- and with
`/m` (parallel build) the View and plugin projects compiled before the
core DLL was there to find. So the reference resolved to nothing and
every type from it was "not found".

Fix, in the two `.csproj` files only: those file references are now
proper `<ProjectReference>`s to `..\NCneticCore\NCneticCore.csproj`
and `..\NCneticCore.View\NCneticCore.View.csproj` (with the project
GUIDs from `NCneticCore.sln`). MSBuild now builds NCneticCore first,
then NCneticCore.View, then NCneticNpp, and resolves the reference
from the build that just ran, in whatever configuration is being built.
No HintPath to a Debug folder remains anywhere.

To apply: extract this zip to a temp folder and copy everything from
inside its `NCneticNpp` folder into the cloned `mojorizing/NCneticNpp`
folder, overwriting. Changed vs v2: `NCneticCore.View\NCneticCore.View.csproj`,
`NCneticNpp\NCneticNpp.csproj`, `PATCH_README.md`. Commit, push, and
the Actions run should go green. If it goes red again, open the failed
step and send the log -- the error text in there names the exact cause.

## v2 -- first Actions run went red (2026-12-06, fixed 2026-12-06)

Kevin pushed v1 at 21:41 HST and the first `Build NCneticNpp` run failed
in the `Build Release x64` step, about 2 seconds in -- before any real
compiling, so the G20/G21 patch itself is not the suspect. Two workflow
problems, both fixed here:

1. **Restore used `nuget restore`.** This solution uses `<PackageReference>`
   (OpenTK, ILMerge), and Microsoft's docs say PackageReference projects
   must be restored with `msbuild /t:Restore`. The workflow now does that.
2. **No .NET 4.6.1 targeting pack on the runner.** All three projects target
   .NET Framework 4.6.1, whose reference assemblies are not installed on
   `windows-latest`, which fails the build with MSB3644. Each `.csproj` now
   references `Microsoft.NETFramework.ReferenceAssemblies` 1.0.3, which
   supplies the 4.6.1 reference assemblies from NuGet instead.

Also added: `.gitattributes` in the repo root (locks `.cs`/`.csproj`/`.sln`
to CRLF and `.yml`/`.md` to LF), so the "LF line endings" notice GitHub
Desktop showed on the v1 commit does not come back.

To apply: extract this zip to a temp folder and copy everything from
inside its `NCneticNpp` folder into the cloned `mojorizing/NCneticNpp`
folder, overwriting. Changed vs v1: `.github/workflows/build.yml`, the
three `.csproj` files, `PATCH_README.md`, plus new `.gitattributes`.
Commit, push, and the Actions run should go green. If it goes red again,
open the run, open the failed step, and send the log -- the error text in
there names the exact cause.

## What was wrong

Stock NCneticNpp has no G20/G21 handling. Every coordinate is treated as
millimetres, so a GoEngineer Tormach PathPilot file in inches (G20) plots
25.4x too small. Kevin's test file
`Tormach_plastic_wood_test.nc` is G20: real part X 3.885–5.115 in,
Y −2.803 to −1.573 in, Z −0.25 to 1.0 in — stock plots that as mm.

## What this patch does

Proper G20/G21 switching, in the plugin's own units:

- `NCneticCore/ncMachine.cs` — lexer entries for G20 ("Inch units") and
  G21 ("Millimetre units"), coloured like the other G-codes. They are added
  before the generic "Other Geometric functions" entry, and win over G2 by
  longest match, so `G20` is not misread as `G2` + `0`.
- `NCneticCore/ncParser.cs` — new `ncLexerLink.CmdType.SetUnitsInch` /
  `SetUnitsMM`, with `ApplyLink` cases following the existing
  SetXYZAbsolute pattern.
- `NCneticCore/FAO.cs` — new `FAO.Command.CommandLink.SetUnitsInch` /
  `SetUnitsMM`. In `Reprocess`, G20 sets ConversionFactorX/Y/Z/I/J/K/R/F
  to 25.4, G21 sets them back to 1.0. Moves are computed in order, so a
  mid-file switch works, and spindle speed (unitless) is untouched.

The conversion factors already existed in `ncMachineDef` and were already
applied in `DefP`/`DefC`/feed handling — this patch only flips them.

## Verified (without a .NET compiler here)

A Python simulation of the patched logic (`verify_units.py`, kept outside
this folder) on Kevin's real file gives, excluding the two known-gap G53
lines: X 98.679–129.921 mm, Y −71.183 to −39.941 mm, Z −6.350 to 25.400 mm,
max feed 3291.8 mm/min (129.6 in/min × 25.4). A G20→G21 switch test also
passes: 1 inch → 25.4 mm, then 10 mm → 10 mm.

NOT verified: a real C# build (no .NET here), and not run in Notepad++.
The GitHub Actions build below is the first real compile.

## Still not fixed (known gaps, unchanged)

- G53 machine-coordinate moves (`G0 G53 Z0`, `G0 G53 X7. Y0.` at the end
  of the test file) still plot as if they were work coordinates.
- Canned cycles G81–G89 / G73 / G83 still plot nothing — no drilling
  file from this post has been seen yet, so this is unverified either way.
- G54/G43/G40/G49/G50/G64/G80 are still ignored; harmless for shape in
  GoEngineer files (no offset values in the file, Z already work coords).

## Build — GitHub Actions (recommended, no local tools)

1. Fork NCalu/NCneticNpp on GitHub (user: mojorizing), or create a new
   repo and push this whole folder to it.
2. Push to `main`. The workflow in `.github/workflows/build.yml` runs
   automatically (also on pull request, or manually via Actions →
   Build NCneticNpp → Run workflow).
3. When it is green, open the run → Artifacts → download
   `NCneticNpp-x64-Release` (64-bit Notepad++) or `NCneticNpp-x86-Release`
   (32-bit). It contains `NCneticNpp.dll`.
4. Close Notepad++, copy the DLL to
   `C:\Program Files\Notepad++\plugins\NCneticNpp\NCneticNpp.dll`
   (64-bit) or `C:\Program Files (x86)\Notepad++\plugins\NCneticNpp\NCneticNpp.dll`
   (32-bit), reopen Notepad++.

The workflow builds Release|x64 and Release|x86 with MSBuild on
windows-latest, after `msbuild NCneticCore.sln /t:Restore`. Release only — Debug in the
.csproj outputs straight into `C:\Program Files\Notepad++\plugins\`.

## Build — locally in Visual Studio / VS Code

- Visual Studio Community (full VS): open `NCneticCore.sln`, let NuGet
  restore, Build → Release, x64 (or x86). DLL is in
  `NCneticNpp\bin\Release-x64\NCneticNpp.dll` (x64) or
  `NCneticNpp\bin\Release\NCneticNpp.dll` (x86).
- VS Code alone cannot build this: it is an old-style .NET Framework
  4.6.1 solution, not a .NET SDK project. Install the free Visual
  Studio Build Tools (MSBuild + .NET Framework targeting pack), then
  from a Developer Command Prompt: `msbuild NCneticCore.sln /t:Restore`
  then `msbuild NCneticCore.sln /p:Configuration=Release /p:Platform=x64`.

## First test in Notepad++

Open `Tormach_plastic_wood_test.nc`, Plugins → NCnetic → Plot/Refresh.
Expect the part about 31 mm wide (X) by 31 mm tall (Y) in the plot, Z
from −6.35 to 25.4 mm, and the status strip showing e.g. X ≈ 114 mm
(4.485 in × 25.4) on the first cut moves. Ignore the final rapid to
X 177.8, Y 0 — that is the G53 home move, see above.
