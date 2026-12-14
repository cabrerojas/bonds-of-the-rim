# Bonds of the Rim

A RimWorld 1.6 and 1.7 mod: a colonist can ask a close relative, partner, or trusted friend from a non-hostile outside faction to join the colony.

## MVP rules

- When one selected, player-controlled colonist right-clicks an eligible visitor, the invitation shows the relationship and their estimated chance of accepting.
- Eligible relations: base-game blood relatives, stepfamily and in-laws; biological parents from Biotech when enabled; spouses, fiances, lovers, and friends with at least +60 opinion. Family relations count whether stored directly or inferred by the game.
- The visitor must be alive, humanlike, spawned, non-hostile, unjailed, and belong to a non-player faction.
- Acceptance chance depends on the relationship, the colonist's Social skill, and the visitor's opinion.
- Every attempt applies a 10-day cooldown to that visitor, whether it succeeds or fails.
- The MVP intentionally does not recruit raiders, prisoners, animals, or arbitrary guests.

## Local development

Develop here; do not edit the Steam-managed RimWorld files. Build against your installed game and copy or symlink this whole folder into `RimWorld/Mods/BondsOfTheRim` for local testing.

The project targets .NET 10 and defaults to the Windows Steam RimWorld 1.7 installation root. Override it when needed. The installation root must directly contain `Assembly-CSharp.dll`, `UnityStubs.dll`, and `Waylith.dll`; these remain external build references and are not copied into the mod.

```powershell
dotnet build Source/BondsOfTheRim/BondsOfTheRim.csproj `
  -p:RimWorldInstallPath='C:\path\to\RimWorld'
```

A successful build copies only `BondsOfTheRim.dll` to `1.7/Assemblies/` for the 1.7 package. The existing `1.6/` content layout remains available for RimWorld 1.6.

Run the dependency-free policy checks with:

```powershell
dotnet run --project Source/BondsOfTheRim.Tests/BondsOfTheRim.Tests.csproj
```

The checks intentionally use no NuGet packages, so they run without network package feeds. The repository needs a .NET 10 SDK to build the game assembly and a .NET SDK compatible with the policy-check project. The current WSL environment has no `dotnet` executable, so compilation, policy checks, and in-game verification remain pending.
