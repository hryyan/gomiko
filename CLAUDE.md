# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Gomiko is a Go SDK (no `main` package — it's a library) for executing CLI commands over SSH against multi-vendor network devices. It is a Go port of Python's [netmiko](https://github.com/ktbyers/netmiko). This repo is a fork: the module path is `github.com/hryyan/gomiko` (see `go.mod`) even though the README still references the upstream `Ali-aqrabawi/gomiko`. New import paths should use `github.com/hryyan/gomiko`.

## Common commands

```bash
go build ./...           # build everything
go test -v ./...         # run all tests (this is what CI runs, per .travis.yml)
go test -v ./pkg/lib/cisco/...                 # run one package's tests
go test -v -run TestCSCODevice_Connect ./pkg/lib/cisco/   # run one test
go vet ./...
```

There is no `main.go` (it is `.gitignore`d — use `examples/` for runnable snippets, but note those files are in `package examples` and have non-`main` entry funcs, so they don't compile as binaries as-is).

Tests are pure unit tests using mock `Connection`/`Driver` implementations (see `pkg/driver/driver_test.go` and `pkg/lib/cisco/base_test.go`) — no real devices or network access needed.

## Architecture

Four layers, bottom-up. Each layer depends only on the one below it and on `pkg/types`.

1. **`pkg/connections/`** — transport. `Connection` interface (`Connect/Disconnect/Read/Write`). Only `ssh` is implemented (`SSHConn`); `NewConnection` switches on a protocol string. `Read` returns whatever bytes are currently in the buffer (up to 200KB) — callers must loop until they see an expected pattern.

2. **`pkg/driver/`** — vendor-agnostic CLI orchestration. `Driver` wraps a `Connection` and adds:
   - `ReadUntil(pattern)` — repeatedly `Read()`s until output matches a regex, with a **hard 30-second timeout** (see `driver.go:88`). On timeout it returns an error; do not raise this without reason — slow devices need it.
   - `FindDevicePrompt(regex, pattern)` — used once at connect time to discover and capture the device's shell prompt; the captured prompt then becomes the expect-pattern for every subsequent `SendCommand`.
   - `SendCommand` / `SendCommandsSet` — write command + `Return` char, then `ReadUntil(expectPattern)`.
   - `Return` is `\n` for everything except Mikrotik which uses `\r` (set in each vendor's `deviceFactory.go`).

3. **`pkg/types/`** — two interfaces: `Device` (the public surface: Connect/Disconnect/SendCommand/SendConfigSet) and `CiscoDevice` (adds `SetSecret` for enable-mode password). Arista reuses `CiscoDevice` because EOS shares Cisco's enable-mode flow.

4. **`pkg/lib/<vendor>/`** — per-vendor implementations. Each vendor package exports a `NewDevice(connection, DeviceType)` factory and one or more device structs implementing `types.Device`. The vendor's job is:
   - In `Connect()`: call `Driver.Connect()`, then `FindDevicePrompt` with a vendor-specific regex, then run `sessionPreparation` (enter privileged mode, disable pager / screen-length).
   - In `SendCommand` / `SendConfigSet`: delegate to the driver using the captured prompt as the expect pattern.

   Vendor-specific quirks live entirely in `sessionPreparation` and the prompt regex:
   - **Cisco family** (`cisco_ios`, `cisco_asa`, `cisco_nxos`, `cisco_iosxr`) — all delegate to a shared `CSCODevice` base via composition (`base` field). `CSCODevice.sessionPreparation` sends `enable`, optionally the secret, then a pager-disable command from `commands.go:getPagerDisableCmd` (`terminal pager 0` for ASA, `terminal len 0` for everything else).
   - **Arista EOS** — reuses `cisco.CSCODevice` as its base. See `pkg/lib/arista/deviceFactory.go`.
   - **Juniper JunOS** — enters `cli`, runs `set cli screen-length 0`; `SendConfigSet` wraps commands with `configure` … `commit`, `exit`.
   - **Nokia SROS** — disables paging with `environment no more` / `environment more false`; `SendConfigSet` appends `logout` (this is unusual — likely intentional for MD-CLI auto-commit, see `examples/nokia_sros_examples.go`).
   - **Mikrotik RouterOS** — only vendor that uses `\r` line ending. The top-level `pkg/deviceFactory.go` appends `+ct200w` to the username before creating the connection (Mikrotik SSH terminal-mode quirk).
   - **Centec CNOS** — minimal session prep (`cd` to verify prompt).

5. **`pkg/` (root, `package gomiko`)** — public API. `NewDevice(host, user, pass, deviceType, port, ...DeviceOption)` dispatches to the right vendor package by `strings.Contains(DeviceType, …)`. Options use the functional-options pattern (`pkg/options.go`): `SecretOption("…")` is currently the only one, and it type-asserts to `types.CiscoDevice` — so passing it with a non-Cisco-family device type will panic at connect time.

## Conventions when extending

- **Adding a vendor**: create `pkg/lib/<vendor>/` with `deviceFactory.go` (returns a `types.Device`) and a device struct that wraps `driver.IDriver`. Then add a `strings.Contains(DeviceType, "<vendor>")` branch to `pkg/deviceFactory.go`. The dispatch keys off substring match, so device type strings like `"cisco_ios"`, `"juniper_junos"` are conventional but not enforced — the substring (`"cisco"`, `"juniper"`) is what matters.
- **Adding a Cisco-like device** (one that needs enable mode + pager disable): embed `cisco.CSCODevice` as the `base` field rather than reimplementing — see `pkg/lib/arista/deviceFactory.go` for the pattern.
- **Prompt regex must use a capture group**: `FindDevicePrompt` calls `r.FindStringSubmatch(out)[1]`, so the regex must have exactly one parenthesized group that captures the prompt text without the trailing `#`/`>`. The result is `regexp.QuoteMeta`'d by Cisco (`base.go:28`) but not by other vendors — be careful with prompts containing regex metacharacters.
- **Tests use hand-rolled mocks**, not testify or gomock. Follow the pattern in `pkg/lib/cisco/base_test.go`: a `mockDriver` struct with `*string` fields that accumulate the commands/patterns the code under test sent, plus a `ReadSideEffect func() string` that returns canned output per call. Assert on the accumulated strings.

## Known sharp edges

- `go.mod` declares `go 1.12`; `.travis.yml` lists 1.9/1.10/1.11. Both are stale — use a modern Go (1.20+) locally. Nothing in the code requires the old version.
- `pkg/driver/driver.go` swallows the `err` returned from `ReadUntil`'s goroutine after a timeout (it closes the channel and the caller receives `""` plus a `nil` from the channel send race). If you touch this code, preserve the close-on-timeout behavior but be aware the error path is fragile.
- `Driver.SendCommandsSet` ignores per-command errors (`pkg/driver/driver.go:49`) — it always returns `nil`. Don't assume errors propagate from inside a config set.
- `.gitignore` excludes `arista`, `juniper`, `huawei`, `centec` as top-level paths — this is leftover from an older layout and does NOT affect `pkg/lib/<vendor>/`. If you add a `huawei/` package, put it under `pkg/lib/huawei/`.
