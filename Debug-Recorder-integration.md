# Debug Recorder integration

[Dxcufgb's Debug Recorder](https://github.com/dxcufgb/FoundryVTT-debug-recorder) is a GM tool that records debug data into one file you can attach to a bug report. This page lists what this module adds to that file.

This integration is optional. When the recorder is installed and recording, Glowing Dice Cores adds the following. It never includes names, colours, paths or URLs.

**Snapshot**

- `diceSoNice`: `detected`, `installed`, `version`, `api`, `diceSystemClass`, `apiImport` (`pending` / `ok` / `missing` / `failed`), `realisticLighting`
- `system`: `id` (`dxcufgbs-glowing-cores`), `registration` (`pending` / `registered` / `already` / `noApi` / `failed`), `registered`, `dieTypes`, `presetsAdded`
- `registry`: `effects` (the glow ids), `pulses`, `dieTypes`
- `marchSteps`
- `materials`: `processed`, `byEffect`
- `shaders`: `injected`, `noMarkers`, `failed`
- `myAppearance`: per die type, the `effect`, `pulse` and `colours` mode
- `errors`: `counts`, `last`, `lastAt`, with the codes `dsn.apiImport`, `dsn.register`, `material.process`, `shader.inject`

**Breadcrumbs:** `dsn.apiImport`, `dsn.register`, `material.process` (die type, effect, pulse, colours, realistic), `shader.inject` (steps, bloom pass), `shader.skip` (reason), `error.caught`
