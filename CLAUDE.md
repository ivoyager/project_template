# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is the **I, Voyager Project Template** — a starting point for a game or educational app set in a realistic solar system, built on the [I, Voyager](https://ivoyager.dev) plugins for Godot Engine. As shipped it is a solar-system viewer with a splash screen, a starter GUI, a main menu, options and hotkeys popups, and save/load dialogs.

The Godot major the project targets is `config/features` in `project.godot`. Open or run it only with a build of that major: another major rewrites `project.godot` and the import files.

Almost all code lives in the plugins under `addons/`. This repository holds only the project's own customization: `template/` and the root config files. A change that looks like it belongs in the template often belongs in a plugin, which is its own repository (see Git Workflow).

## Running the Project

Open `project.godot` in the Godot editor. Core's editor plugin offers to download the non-Git-tracked `addons/ivoyager_assets`; its version and source are in `addons/ivoyager_core/ivoyager_core.cfg`. There is no build system beyond the editor.

Export presets (`export_presets.cfg`) are gitignored and local to each machine. Exports go to `export/`, also ignored.

## Architecture

### Plugins (addons/)

Five plugins are Git submodules; `ivoyager_assets` is downloaded, not tracked.

| Plugin | Provides | Start reading at |
|---|---|---|
| `ivoyager_core` | The simulator: scene tree construction, bodies and orbits, camera, time, HUDs, settings, state, and the GUI widget library (`ui_widgets/`), and its tests (`tools/`) | `IVUniverseTemplate` (`tree/universe_template.gd`); design docs `PHYSICAL_MODEL.md`, `PHOTOMETRIC_MODEL.md`, `VISUAL_MODEL.md`; `README.md` *Automation* for the member each GUI control calls |
| `ivoyager_tables` | `IVTableData`: imports TSV data tables with unit conversion and type processing | `README.md`; `REDESIGN_v0.3.md` for the coming change to table data structures |
| `ivoyager_units` | `IVUnits` (internal units, SI-based), `IVQConvert` and `IVQFormat` (quantity conversion and display) | `README.md` |
| `ivoyager_save` | `IVSave` and `IVTreeSaver`: saving and loading of procedurally built trees, plus save/load buttons and dialogs in `gui/` | `README.md` |
| `ivoyager_assistant` | `IVAssistantServer`: a JSON-RPC server for automated testing today, accessibility later | `SPECIFICATION.md`, `CODING_PLAN.md` |

Each plugin's editor plugin registers its autoloads from its own `.cfg`, so the `[autoload]` list in `project.godot` is written by the plugins. Change an autoload through the override file below, not in `project.godot`.

### Configuration: `ivoyager_override.cfg`

`res://ivoyager_override.cfg` (and `ivoyager_override2.cfg`, if present) overrides any section of the plugins' `.cfg` files: autoloads, shader globals, `IVCoreSettings`, `IVCoreInitializer` program classes, Assistant settings. The syntax is documented in `addons/ivoyager_core/ivoyager_override_template.cfg`. This project's file does two things:

- replaces the `IVUnits` autoload with `template/units.gd`;
- registers `template/preinitializer.gd` as the Core preinitializer.

`ivoyager_override2.cfg` adds the test probe, `TestProbe` (`tests/test_probe.gd`), to the program. It is kept apart so a project made from the template can drop the probe by deleting that file and `tests/`.

### Initialization Flow

1. Godot loads the plugins' autoloads.
2. `IVCoreInitializer` instantiates the preinitializer. Its `_init()` sets `IVCoreSettings`, adds program classes to `IVCoreInitializer`, sets `IVSettingsManager` defaults and configures `IVSave`.
3. `IVCoreInitializer` instantiates the program objects. The preinitializer's handler for `IVStateManager.core_init_program_objects_instantiated` modifies them (here, `IVSpeedManager`'s speeds) before program nodes enter the tree.
4. `IVStateManager` runs startup through `core_initialized` to `simulator_started`, building the solar system on the way. With `IVCoreSettings.wait_for_start = true` (set here) the splash screen waits for the user's Start. The full signal sequence is in `IVStateManager`'s class doc.

The root scene, `template/universe.tscn` (class `Universe`), was made from Core's `tree/universe_template.tscn`. It holds the world environment, star field, `TopUI` with the GUI panels and `PBDSplashScreen`, the main menu, and the popups and dialogs. Core builds the bodies and the camera at runtime.

### Template Directory (template/)

- `preinitializer.gd` — the project's configuration: threads, start time, physical light, shader warm-up, settings defaults, Save plugin configuration, simulation speeds.
- `universe.gd` / `universe.tscn` — the root scene.
- `units.gd` — a copy of `addons/ivoyager_units/units.gd` that replaces it, kept so the project can experiment with scale (`METER`). Re-sync it whenever the plugin's file changes: a copy that lags silently drops what the plugin adds, such as its automation declarations. Its header records how `METER` affected lighting and shadows in past Godot versions.
- `gui/` — the splash screen (`PBDSplashScreen`) and the navigation and selection panels, assembled from Core's widgets.

`tests/` holds the Assistant-driven tests (see *Testing with the Assistant Plugin*), not app code.

### Runtime Access

Autoloads: `IVUnits`, `IVQConvert`, `IVQFormat`, `IVTableData`, `IVSave`, `IVAstronomy`, `IVGlobal`, `IVCoreSettings`, `IVCoreInitializer`, `IVSettingsManager`, `IVStateManager`, `IVAssistantServer`. Only the preinitializer should reference `IVCoreInitializer`.

Program objects (not singletons) are reached by role in `IVGlobal.program`, keyed by class name without the `IV` prefix: `IVGlobal.program[&"SpeedManager"]` is the `IVSpeedManager`. A project can substitute its own class under the same role.

### Persistence (Save plugin)

A class declares how it is saved in constants: `PERSIST_MODE` (`IVGlobal.PERSIST_PROPERTIES_ONLY` or `IVGlobal.PERSIST_PROCEDURAL`) and `PERSIST_PROPERTIES`, with `PERSIST_PROPERTIES2`, `PERSIST_PROPERTIES3`, … for each subclass level that persists its own members. The rules are in `addons/ivoyager_save/README.md`. Core reaches `IVSave` only through its program node `IVSaveManager`, which duck-types it so Core compiles without the Save plugin, and which supplies Core's save/load permits, checkpoints and input shortcuts.

### Automation (Assistant plugin)

A class declares what an automation client may read and call: `AUTOMATION_METHODS`, `AUTOMATION_PROPERTIES`, `AUTOMATION_KEY`, `is_automation_available()` and `get_automation_objects()`. The Assistant finds those declarations and serves them through `describe`, `get` and `call`, and lists and operates widgets by their accessibility names. A project's classes declare the same way. A declared write method must be the entry point the matching GUI widget calls (`SPECIFICATION.md` §10; Core's README *Automation* lists each control with its member), and declared members are public API. The convention is `SPECIFICATION.md` §11.

## GDScript Conventions

- **Warnings** — `project.godot` sets `untyped_declaration`, `unsafe_property_access`, `unsafe_method_access`, `unsafe_cast` and `unsafe_call_argument` to warn, and turns off `return_value_discarded`, `static_called_on_instance` and `unused_signal`.
- **Addon warnings are on** — the directory rule `"res://addons": 1` means *Include*, so plugin scripts are analyzed at the same levels (Godot's default, `0`, would exclude them).
- **StringName literals** use the `&"name"` prefix; NodePath literals use `^"path"`.
- **Apache 2.0 license header** on every source file; copy it from any file in `template/`.

## GDScript Warning Preferences

All GDScript code should compile with **zero warnings**. Apply these strategies:

- **UNSAFE_CALL_ARGUMENT / UNSAFE_METHOD_ACCESS / UNSAFE_PROPERTY_ACCESS** — Fix by editing code. For built-in types, assign the Variant to a properly typed intermediate variable before passing it to a typed function parameter or constructor (e.g., `int()` requires `int`/`float`/`bool`, not `Variant`). Note: `as ClassName` generates UNSAFE_CAST — avoid it; direct assignment from `Object`-typed dictionary `.get()` to a typed member variable does not warn.
- **UNUSED_VARIABLE** — Prefix with `_` (e.g., `for _k in count:`).
- **INTEGER_DIVISION** — Suppress with `@warning_ignore("integer_division")` where integer division is intentional.
- **SHADOWED_VARIABLE** — Suppress with `@warning_ignore("shadowed_variable")` only in static functions where shadowing the instance variable is expected. In all other cases, rename the variable to avoid shadowing.

## Testing with the Assistant Plugin

- **Godot executable:** Run `python addons/ivoyager_assistant/tools/godot_executable.py .`, which picks the newest `Godot_v*_console.exe` in `../` of the major named in `project.godot`'s `config/features`. Never pick by version number or file date alone, and never run a bare `godot`: a build of another major rewrites `project.godot`, import files and scenes when it opens the project. Use the `_console` variant to see stdout. If it finds none, ask the user for the path.
- **Launch command:** `"<godot_console_exe>" --path "<project_dir>"`. Don't pass `--resolution`: test the GUI at the project's own window size, where its panels are laid out as a user sees them.
- **TCP interface:** `IVAssistantServer` runs in debug builds only and listens on `127.0.0.1:29071` (`[assistant_server]` in `addons/ivoyager_assistant/ivoyager_assistant.cfg`) once Core has initialized, before the simulator starts. Append `-- --assistant-port=<N>` (and `--assistant-instance=<ID>`) to the launch command to use another port, which is how several instances run at once (`SPECIFICATION.md` §7.3). Use `addons/ivoyager_assistant/tools/assistant_client.sh` to send JSON-RPC commands; it reads the port from `ASSISTANT_PORT`. From Python, `AssistantClient` in `addons/ivoyager_assistant/tools/assistant_client.py` has `describe()`, `get()`, `invoke()` and `batch()`, and `GodotLauncher` there launches a project on a free port and reports leaks at quit; a script of your own uses both rather than reimplementing them.
- **Test runners:** `python tests/template_test.py --launch` runs Core's test sequence (`TestRunner` in `addons/ivoyager_core/tools/core_test.py`), then the template's save/load tests; its module docstring lists them and its options. Every save of a run goes to a temporary directory through `TestProbe.set_save_directory`, never the user's saves directory, so runs can go in parallel. Core's own runners also run from this directory: `addons/ivoyager_core/tools/core_test.py` and `orbit_accuracy_test.py` (body positions against JPL Horizons); each module docstring is its specification.
- **Work through the declared members.** Core's classes declare what a client may read and call (`AUTOMATION_*` constants; `SPECIFICATION.md` §11): `describe` lists every object, member, argument and description, `get` reads properties, `call` calls methods, and a JSON array is a batch run within one frame. `list_widgets` / `operate_widget` drive the GUI as a user does. The old suite methods are gone; `SPECIFICATION.md` §4.7 maps each to its replacement, including save/load on `IVSave`.
- **A probe a test needs is a class that declares members, not a suite.** `TestProbe` (`tests/test_probe.gd`) is a program object added in `ivoyager_override2.cfg` and called by its role through `call`; add a member there when a test needs something the app's own classes don't declare. A temporary probe for one session is the same: a script declaring `AUTOMATION_METHODS`, added for the run as `program_refcounteds/<Role>="<path>"` under `[core_initializer]` in `ivoyager_override2.cfg`, with the file put back afterwards (`SPECIFICATION.md` §7.2).
- **Splash screen:** the template waits at its splash screen; a client starts the simulator with `call` on `IVStateManager.start`.
- **Get a clean frame before judging a render, and confirm it rather than assume it.** Hiding the 2D GUI (`IVShowHideUI.show_hide_gui(false, false)`) leaves orbit lines, body names, symbols and the small-body point cloud drawing over the subject. Call `BodyHUDsState.set_huds_hidden(true)` — it is **absolute**, where the `toggle_all_huds` action is a toggle whose result depends on the state it found — and read `huds_hidden` back. Any later HUD visibility change, a view that sets HUDs included, shows them again, so hide them after posing; `set_huds_hidden(false)` restores what was on screen. Hide, then `screenshot` with `redraw`, in one batch.
- **`CameraHandler.move_to_by_name`'s `view_position` is measured in whatever frame the camera is TRACKING, and the default is not body-relative.** Pass `camera_flags: ["CAMERAFLAGS_TRACK_GROUND"]` to pose relative to the target's own equator — the only mode in which latitude is a latitude *on the body*. Orbit tracking (the default) and ecliptic tracking measure latitude in a frame the body's obliquity is tilted from. Whatever you pose, **measure the geometry back** from the app rather than trusting the number you sent: `ViewManager.get_view_framing` gives each body's screen position, share of the view and lighting, the target's horizon, and the camera's altitude, ground position, pitch and heading. `CameraHandler.nudge_camera` makes a camera key's move by an angle, and `ViewManager.set_view_framing` composes a view from a framing in `get_view_framing`'s terms and returns what it couldn't meet. Auto exposure lets a thin crescent, a body at the frame's edge or the ground of a horizon view blow out on purpose; `ExposureManager.set_exposure` exposes for one until the camera's next move to a new view.
- **Quit step:** Always call `quit` with `{"force":true}` as the **last test step**. This calls `IVStateManager.quit(true)`, which shuts down cleanly and reports errors such as orphan nodes and leaked resources in the Godot console output; `GodotLauncher` scans that output for them.

## Git Workflow

- Submodules: clone with `git clone --recursive`. Update with `git submodule update --init --recursive`.
- Each plugin is its own repository with its own `develop`/`master` branches and CHANGELOG.md. Commit a plugin change in its submodule; the template then commits the new submodule pointer ("Update plugins").
- Branches: `master` for releases, `develop` for active work. PRs target `develop`.
- `.godot/`, `addons/ivoyager_assets/`, `export/`, `export_presets.cfg` and `*.translation` are gitignored.
- The template's CHANGELOG.md documents only this shell project; a plugin update is one line ("Updated plugin ivoyager_core to vN").
