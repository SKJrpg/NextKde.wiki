# Development

**English** · [简体中文](Development-zh-CN)

Read [project context](https://github.com/NextKde/NextKde/blob/main/PROJECT_CONTEXT.md), [contribution rules](https://github.com/NextKde/NextKde/blob/main/CONTRIBUTING.md), and the [development guide](https://github.com/NextKde/NextKde/blob/main/docs/Development.md) before changing code. The [architecture map](https://github.com/NextKde/NextKde/blob/main/docs/ProjectArchitecture.md) locates the owning process and module.

## Build and verify in a VM or CI

Do not run project builds, tests, diagnostics, or graphical checks on the maintainer workstation. Use the dedicated VM or hosted CI described in the repository's agent instructions.

From the matching checkout in the verification environment:

| Goal | Command |
| --- | --- |
| Deploy the current checkout | `./tools/kosctl install` |
| Restart installed services | `./tools/kosctl start` |
| Run source Shell QML against installed services | `./tools/kosctl dev` |
| Preview the source Shell | `./tools/kosctl run` |
| Develop Settings | `./tools/kosctl dev settings` |
| Run every test layer | `./tools/run-tests.sh --all` |

KWin binaries require logout/login or reboot; never hot-reload them in a running compositor. The [development guide](https://github.com/NextKde/NextKde/blob/main/docs/Development.md) owns runtime selection and verification gates.

## Ownership boundaries

- `shell/` owns presentation. Route desktop control through `PlatformClient.qml` and `kos-platform`; route telemetry, history, desktop snapshots, and Shell weather through `DataClient.qml` and `services/data-service/`.
- `platform/` owns C++/Qt desktop integration; new operations belong in the versioned [platform contract](https://github.com/NextKde/NextKde/blob/main/shared/contracts/platform.v1.md).
- Settings is a separate process and reaches the Shell through `IpcHandler` endpoints. Keep Shell desktop imports out of Settings.
- Calendar, Calculator, Weather, and ListenFree are developed in their owning repositories, not here.

## Tests and documentation

```sh
python3 platform/tests/test_contract.py
python3 tools/ci/check-docs.py
./tools/run-tests.sh
```

Add `--layer platform`, `--layer logic`, or `--layer headless` for affected code; UI changes also require `--all` and a real Plasma Wayland session. QML edits run `node tools/ci/qmllint-changed.mjs` and `node tools/ci/qml-duplicate-handlers.mjs`.

English is the default documentation language. Keep the Chinese companion of a maintained bilingual guide in sync in the same change, link to the canonical page instead of duplicating detail, and do not present plans or unmeasured results as implemented.

## Contributing a change

- Use one branch and one pull request per task; inspect `git status --porcelain` and stage explicit paths.
- Keep the human contributor as author and committer. Do not add AI attribution trailers; CI rejects them.
- Keep **Allow edits by maintainers** enabled on pull requests.
- Squash-merge only after required checks pass on the up-to-date head.

## Editing this wiki

The wiki source is [`wiki/`](https://github.com/NextKde/NextKde/tree/main/wiki); the published GitHub Wiki is generated from it. Edit the source in a pull request, run `python3 tools/wiki/sync-wiki.py --check`, and publish with `python3 tools/wiki/sync-wiki.py`. Do not edit the GitHub Wiki web interface directly; those changes would be overwritten on the next sync.
