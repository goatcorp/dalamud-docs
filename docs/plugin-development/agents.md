# AGENTS.md: Dalamud plugin (FFXIV, C#)

Instructions for AI coding agents working in this repository. Dalamud's API
changes every API level, and much of what you remember about it is out of date.
When this file and your memory disagree, this file wins. When this file and the
source disagree, the source wins.

## Current baseline

Written for API 15, checked against Dalamud master on 2026-12-02.

- Dalamud API 15. `<Project Sdk="Dalamud.NET.Sdk/15.0.0">`. Target
  `net10.0-windows`.
- API 16 is not released. Do not write API 16 shapes.
- If this project's csproj uses a newer `Dalamud.NET.Sdk` major version than 15,
  this file is out of date: treat the name table below as unverified and check
  every name against the source before using it.
- Before using any Dalamud type or member you are not certain of, find it in the
  source: https://github.com/goatcorp/Dalamud (services are in
  `Dalamud/Plugin/Services/`). If you cannot find it, it does not exist. Do not
  guess a similar name.
- The reference project is SamplePlugin:
  https://github.com/goatcorp/SamplePlugin. Copy its shape, not shapes from
  older plugins or blog posts.

## Names that no longer exist

If you are about to write the left column, write the right column.

| Do not write                                                    | Write                                                                 |
| --------------------------------------------------------------- | --------------------------------------------------------------------- |
| `using ImGuiNET;`                                               | `using Dalamud.Bindings.ImGui;`                                       |
| `IClientState.LocalPlayer`                                      | `IObjectTable.LocalPlayer`                                            |
| `DalamudPluginInterface` (concrete type), `[RequiredVersion]`   | `IDalamudPluginInterface`; the attribute is gone                      |
| `GetPluginConfigFile()`                                         | `IDalamudPluginInterface.ConfigFile`                                  |
| `ImRaii.IEndObject`, returning `null` from a Begin-style helper | `using var table = ImRaii.Table(...)`; these are ref structs          |
| `TerritoryChanged` as `Action<ushort>`                          | `Action<uint>`                                                        |
| `ITextureProvider.GetTextureFromGame`, `GetIcon`                | `GetFromGame`, `GetFromGameIcon`, then `.GetWrapOrEmpty()` each frame |
| `INameDataShareAdapter`                                         | `IIdDataShareAdapter`                                                 |
| `ICooldown`, `IActionEffectLogger`, `IPluginLinkHandler`        | No such services. Check `Dalamud/Plugin/Services/`                    |
| `LazyRow<T>`                                                    | `RowRef<T>`                                                           |

## Project setup

- The csproj uses the SDK line plus metadata, as SamplePlugin's does. Do not add
  a `DalamudPackager` package reference, and do not set `AssemblyVersion`,
  `InternalName`, or `DalamudApiLevel` by hand; the SDK fills them in.
- Commit `packages.lock.json`.
- The version must not come from a timestamp or build counter. The same commit
  must always build the same version.
- Do not change the SDK version, target framework, or license unless the user
  asks.

## Windows and UI

- Every window is a `Window` subclass registered in a `WindowSystem`. Wire it as
  SamplePlugin does: `PluginInterface.UiBuilder.Draw += WindowSystem.Draw;` plus
  handlers for `UiBuilder.OpenConfigUi` and `UiBuilder.OpenMainUi`. Undo all
  three in `Dispose`. Do not draw windows with raw `ImGui.Begin`/`End` from a
  `Draw` handler.
- Use `ImRaii` for push/pop and begin/end pairs so they cannot be left
  unbalanced.
- Commands:
  `ICommandManager.AddHandler("/cmd", new CommandInfo(OnCommand) { HelpMessage = "..." })`
  with `void OnCommand(string command, string args)`; `RemoveHandler` in
  `Dispose`.
- Please respect the Dalamud ImGui style. Custom styling is discouraged for
  general use cases unless explicitly asked for by the user to create a custom
  font or style.

## Threads

- The plugin constructor does not run on the game's framework thread. Do not
  read game state there. Defer to `IFramework.Update`, the `IClientState.Login`
  event, or `IFramework.RunOnFrameworkThread`.
- Game state is main-thread only. `IObjectTable` and similar services throw
  `Not on main thread!` otherwise.
- Never block the framework or draw thread: no `.Wait()` or `.Result` on I/O. Do
  slow work with `Task.Run` and hand results back to the main thread.

## Lifetime

- Every subscription, hook, command, window, and IPC registration gets its
  inverse in `Dispose`, in reverse order of setup. Dalamud logs leaked hooks; it
  does not clean up IPC gates for you.
- Do not keep game objects or pointers across frames. Store IDs and look them up
  again each frame. Null-check every pointer.
- Config:
  `PluginInterface.GetPluginConfig() as Configuration ?? new Configuration()`
  and `PluginInterface.SavePluginConfig(config)`. Renaming or retyping a config
  field loses users' settings unless you migrate it.

## Game access

- Prefer a Dalamud service. If none covers it, use FFXIVClientStructs as bundled
  with Dalamud. Hand-written signatures and offsets break on game patches; use
  them only when nothing else exists.
- Before calling another plugin over IPC, check `HasAction` / `HasFunction`. Do
  not reflect into other plugins.

## Before calling a feature done

- Read the restrictions before building anything near combat, automation, other
  players, or a server: https://dalamud.dev/plugin-publishing/restrictions. If
  the request crosses them, tell the user instead of building it.
- Build with `dotnet build -c Release` and report the real result, warnings
  included.
- Say plainly that in-game behaviour is untested until the user runs it.

## If the user plans to submit to the official repository

- The AI Usage Policy applies: https://dalamud.dev/plugin-publishing/ai-policy.
  Point the user to it; do not paraphrase or reinterpret it.
- Do not write the pull request description or the AI disclosure. The policy
  requires both to be written by the human.
- The user must be able to explain every part of the code. If they cannot
  explain a part you wrote, help them understand it or rewrite it; do not paper
  over it.
