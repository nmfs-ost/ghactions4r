# Testing GitHub Actions with `act`

[`act`](https://nektosact.com/) runs workflows locally or in a development
container. These examples execute the spell-check workflow with inputs.

## Windows with Docker

Start Docker Desktop with Linux containers. In a Git Bash terminal in RStudio
or VS Code, install `act` if needed and run the following from the repository
root:

```sh
winget.exe install nektos.act
act --version
docker version
act workflow_call -W .github/workflows/spell-check.yml \
  -P ubuntu-latest=catthehacker/ubuntu:act-latest \
  --input spell_check_additional_files=true \
  --input spell_check_report_level=warning
```

`docker version` must show a server. The first run downloads a Linux image and
R dependencies. Change the `--input` values to test other settings supported by
the reusable workflow. This runs the workflow in a Linux container on Windows,
not on a native Windows runner.

<details>
<summary>If Git Bash cannot find <code>act</code></summary>

WinGet may not add its executable to `PATH`. Add the following to
`~/.bashrc` in a text editor:

```sh
act_exe=( "$(cygpath -u "$LOCALAPPDATA")"/Microsoft/WinGet/Packages/nektos.act_*/act.exe )
if [ -f "${act_exe[0]}" ]; then
  act_dir=$(dirname "${act_exe[0]}")
  case ":$PATH:" in
    *":$act_dir:"*) ;;
    *) export PATH="$act_dir:$PATH" ;;
  esac
else
  echo "act.exe not found. Check: winget.exe list --id nektos.act --exact" >&2
fi
unset act_exe act_dir
```

Restart Git Bash or run `source ~/.bashrc`, then check `act --version`. If a
login terminal still cannot find `act`, make sure `~/.bash_profile` loads
`~/.bashrc`, for example with `test -f ~/.bashrc && . ~/.bashrc`.

</details>

## Codespaces

1. Push your feature branch, including the devcontainer configuration, to
   GitHub. On the repository page, select the branch, then click **Code** >
   **Codespaces** > **Create codespace on [branch]**.
2. Wait for setup and open the terminal. The devcontainer installs `act` and
   a Docker client; run `act --version` and `docker version` to check that
   both are available. Rebuild an existing codespace to pick up configuration
   changes.
3. From the repository root, run the same `act workflow_call` command shown
   above, including the `-P` and `--input` options. Docker runs on the
   codespace host; Docker is not needed on your own computer.

The command above runs the **local reusable workflow**, including uncommitted
changes. To test its caller too, temporarily change the `uses:` reference in
`.github/workflows/call-spell-check.yml` from
`nmfs-ost/ghactions4r/.github/workflows/spell-check.yml@main` to
`./.github/workflows/spell-check.yml`, then run:

```sh
act workflow_dispatch -W .github/workflows/call-spell-check.yml \
  -P ubuntu-latest=catthehacker/ubuntu:act-latest
```

The caller supplies the reusable workflow's inputs in its `with:` block;
change those values to test different inputs. `--input` does not override
hard-coded `with:` values. Restore the caller's intended reference and inputs
before committing. These caller steps also work in the Windows setup above.
If the caller is in another repository, instead push the reusable workflow
and temporarily point the caller to its branch or commit SHA.

Only run trusted workflows: they may modify files or access external
services. `act` does not exactly reproduce GitHub Actions, and Codespaces may
use your quota or incur charges. Use GitHub-hosted runners to verify native
Windows and macOS jobs.
