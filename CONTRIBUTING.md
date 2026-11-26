# Contributing

Thanks for helping. These steps apply to every AYDO-Linux repository unless it has its own
`CONTRIBUTING.md`.

## Set up

1. Install `aydo-ext` (see the members' profile of the organization) and log in with `gh auth login`.
2. Clone the repo, for example to `~/Project/AYDO-Linux/<repo>`.
3. Install your working copy: `aydo-ext dev-install` in the repo. It installs as version
   `X.Y.Z-dev`; `aydo-ext update` later replaces it with the next release.

On Wayland, log out and back in to load a changed extension.

## Repo layout

Every package follows the package format in `aydo-extensions/docs/package-format.md`:
`aydo-package.json`, `src/` for the GNOME Shell extension, `hooks/` for install and uninstall
steps, and `CHANGELOG.md`.

## Making a change

- Branch from `main`. Name branches `<type>/<short_description>`, with underscores inside each
  part, for example `fix/pending_count` or `feat/pinned_projects`.
- Keep extensions on GNOME Shell 50 APIs (`"shell-version": ["50"]`).
- Anything distro-specific must work on apt, dnf and pacman systems, or say clearly that it doesn't.
- Hooks must be safe to run twice, use `sudo` only for files that have to be owned by root,
  and say what they install before asking for a password.
- Add a line under a new `## X.Y.Z` heading in `CHANGELOG.md` when the change is user-visible.

## Testing

- Shell scripts: `bash -n` and `shellcheck`.
- Python: `python3 -m py_compile`.
- Extensions: load them in a headless GNOME Shell that doesn't touch your session. Build with
  `aydo-ext pack -o dist`, unpack the zip into a scratch home, then:

  ```bash
  H=$(mktemp -d); mkdir -p "$H/.local/share/gnome-shell/extensions/<uuid>" "$H/run"; chmod 700 "$H/run"
  unzip -q dist/<uuid>.shell-extension.zip -d "$H/.local/share/gnome-shell/extensions/<uuid>"
  env -i HOME="$H" XDG_RUNTIME_DIR="$H/run" PATH=/usr/bin:/bin dbus-run-session -- bash -c '
    gsettings set org.gnome.shell enabled-extensions "[\"<uuid>\"]"
    gnome-shell --headless --wayland --virtual-monitor 1280x800 >"$HOME/shell.log" 2>&1 &
    pid=$!; sleep 15
    gnome-extensions info <uuid> | grep State; kill $pid'
  grep -i "JS ERROR" "$H/shell.log"
  ```

  `State: ACTIVE` and no `JS ERROR` lines means it loaded cleanly.
- Distro-specific code: run it in `debian`, `fedora` and `archlinux` containers.

## Pull requests

Fill in the template: what changed, how you tested it, and on which distros. A maintainer
releases with `aydo-ext release X.Y.Z` after merging.
