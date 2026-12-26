# VisionPOC

Level: Everything

Read [AGENTS.workflow.md](AGENTS.workflow.md) before starting. The project rules there apply to every agent.

Use `KofTwentyTwo/standards` on `main` at `~/.local/share/standards`. For a fresh copy, run `git clone --depth 1 --branch main git@git.kof22.com:KofTwentyTwo/standards.git ../kof-standards` in bash.
Read `CORE.md`, `practice/agents.md`, `code/README.md` and `practice/changes.md`. For the files you change, see `code/cpp.md`, `code/python.md`, `code/shell.md`, `code/swift.md`.

## Commands

```bash
xcodegen generate && xcodebuild -project VisionPOC.xcodeproj -scheme VisionPOC -configuration Debug build
```

## Map

`project.yml` defines the Xcode project. `Sources/` contains the camera and inference pipelines.

## Traps

Regenerate the project from the spec on macOS. Use offline fixtures for detection tests and keep camera frames private.

## Differences

None.
