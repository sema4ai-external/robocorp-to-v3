# Many robots

The [quick start](README.md) uses one workflow file per robot. That stays simple up to a dozen or so. For more, use one workflow, one mapping file, and a script that works out which robots changed and runs `rcc cloud push` for each.

This setup includes DEV and PROD, so read [DEV and PROD](dev-prod.md) first and do its setup steps 1 to 3. This setup also accepts the tag `v1.2.0`, which releases every robot, so protect and allow `v*` wherever those steps say `*/v*`. Then add three files:

| Copy this | To |
|---|---|
| [`many-robots/publish-to-v3.yml`](many-robots/publish-to-v3.yml) | `.github/workflows/publish-to-v3.yml` |
| [`many-robots/taskpackage_sync.py`](many-robots/taskpackage_sync.py) | `v3-publish/taskpackage_sync.py` |
| [`many-robots/v3-packages.yaml`](many-robots/v3-packages.yaml) | `v3-publish/v3-packages.yaml`, with your ids filled in |

Set the variable `V3_URL`, for example `https://us3.sema4.ai`, under **Settings → Secrets and variables → Actions → Variables**.

On GitLab you don't need this: one file already holds a job per robot. See [GitLab CI](gitlab.md).

## The mapping file

| Key | Meaning |
|---|---|
| `environments.<name>.workspace` | Workspace id that environment publishes to. Required. |
| `environments.<name>.url` | v3 address for that environment. Optional; defaults to `V3_URL`. |
| `packages.<folder>` | A folder holding `robot.yaml` or `package.yaml`, relative to the repository root. |
| `packages.<folder>.<environment>` | The package id in that environment. A robot with no id for an environment isn't published there. |
| `packages.<folder>.release` | The name in release tags (`<release>/v1.2.0`). Defaults to the folder's last part. |

The file uses a small subset of YAML (nested `key: value`, comments, quotes), so the script needs no YAML library. A changed mapping publishes every robot to DEV once.

## `taskpackage_sync.py`

| Option | Publishes |
|---|---|
| `--base <commit>` | Each mapped robot whose folder changed since `<commit>`. Every robot when `<commit>` is missing, all zeros (a new branch) or unknown, or when the mapping file changed. |
| `--tag <tag>` | `<release>/v…` publishes that robot; `v…` publishes every robot in the environment. Any other tag is an error. |
| `--all` | Every mapped robot. |
| `--environment <name>` | Which environment in the mapping. Optional when the mapping names only one. |
| `--mapping <file>` | Another mapping file. The default is `v3-packages.yaml` next to the script. |
| `--dry-run` | Prints what would be published, without contacting v3. |

| Environment variable | Meaning |
|---|---|
| `V3_WORKSPACE_API_KEY` | The workspace API key, `bpwk_...`. |
| `V3_URL` | The v3 address. |
| `RCC_VERSION` | rcc version to download. Default `v21.6.0`, the first that accepts workspace API keys. |
| `V3_PACKAGES_FILE` | The mapping file, when not passed with `--mapping`. |

The script exits with 1 when a publish fails, and with 2 for a setup problem such as a bad tag or a missing id. It runs on Linux (x86-64), and never writes the key to disk or prints it.

## Upgrading from the first version of this guide

The first version used a personal `identifier:secret` credential in `V3_RCC_CREDENTIALS`. Replace the script and the workflow with the ones here, add `V3_WORKSPACE_API_KEY` to each environment, and delete `V3_RCC_CREDENTIALS`. The mapping file stays the same.
