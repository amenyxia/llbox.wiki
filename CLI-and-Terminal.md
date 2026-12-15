# CLI & Terminal Reference

> Complete command reference, local control socket, web UI modes, data directories, and development commands.

## Commands

```text
llbox [serve]            run the node
llbox install            install as a service (--user default on Linux/macOS; --system runs as the
                         installing user, override with --run-as; Windows is always system)
llbox uninstall          remove the service (--purge also deletes data)
llbox hotswap            in-place zero-downtime reload of a running node binary
llbox doctor [--fix]     check data dir, config, ports, database, service, exposure
llbox init               first-time setup: name, address other computers use, web access
                         (asks questions on a terminal; flags for scripts)
llbox status [--json]    this node, linked computers, loaded models, running tasks
llbox link invite        make the one line to run on a new machine (--worker, --name N, --address A, --port P, --ui on|local|off)
llbox join CODE          set this machine up from a code and link it: your own computer or a worker
                         (--foreground, --user|--system, --run-as USER: needed with --system when logged in as root)
                         (--foreground to run it in this window, --yes, --data-dir DIR)
llbox link replace C     make the line for a machine that replaces the offline computer C (--without-restore)
llbox link join CODE     link a computer that is already running to the computers behind a code
llbox link list|remove   see (with each one's backup) or remove linked computers
llbox link pin C ADDR... choose the addresses to reach computer C at (--clear to undo)
llbox link prefix C P    set the model prefix of computer C (this one, or a worker) to P
llbox link encryption C auto|always|off   how this computer talks to C (--this-computer required|optional: what it accepts from the internet)
llbox addresses [set A...|clear]  show or set the addresses other computers use for this one
llbox features [N on|off] show or turn an account's optional features on or off (--account NAME, default the owner)
llbox cost C 0.50/h      set what computer C costs per hour (--watts N --kwh P for your own hardware, --clear)
llbox ui [on|local|off]  show or set who can open the web interface
llbox setup-code         print a fresh first-run setup code
llbox reset-password U   reset an account's password (needs access to the data dir)
llbox mcp                MCP over stdio for desktop AI clients ($LLBOX_API_KEY, $LLBOX_URL)
llbox version
```

---

## Managing from a terminal

Everything basic works without the web interface, including over SSH:

```sh
llbox init                      # name, address, web access (flags: --name --address --ui --yes ...)
llbox status                    # is it up, who is linked, what is loaded
llbox link invite               # on the first computer: prints a line to run on the new machine
llbox join <code>               # on the new machine: sets itself up and links
llbox ui off                    # turn the web interface off on this computer
```

A running node listens on a control socket, `control.sock` in its data folder (mode `0600`; only the owner of that folder can use it). `status`, `link`, `ui`, and `hotswap` talk to it as the owner and show up in the activity log as `console`. The data folder path must be short enough for a Unix socket (~100 characters).

### Web interface modes

Controlled by `ui.mode` in `config.yaml` or `llbox ui [on|local|off]`:

- **`on`** (default): serves the web UI and management API normally.
- **`local`**: answers only requests made from this computer (a reverse proxy in front doesn't count).
- **`off`**: serves no web interface or management API on the network. Linking with other computers, `/health`, and share links work in every mode, and a node with the UI off can still be managed from any linked computer or from its own console.

---

## Data directories

Override with `--data-dir` or `$LLBOX_DATA_DIR`:

| OS | Per-user | System |
| --- | --- | --- |
| Linux | `~/.local/share/llbox` | `/var/lib/llbox` |
| macOS | `~/Library/Application Support/llbox` | `/Library/Application Support/llbox` |
| Windows | `%LOCALAPPDATA%\llbox` | `%ProgramData%\llbox` |

---

## Development & building from source

```sh
scripts/build.sh                                            # builds the web UI, then ./llbox
cd web && LLBOX_DEV_TARGET=http://127.0.0.1:8470 npx vite   # UI with live reload

cd web && npm test -- --run && cd ..                        # UI unit tests (Vitest)
go test -race ./...                                         # Go tests
for os in linux darwin windows; do for arch in amd64 arm64; do
  GOOS=$os GOARCH=$arch go build -o /dev/null ./cmd/llbox; done; done
```
