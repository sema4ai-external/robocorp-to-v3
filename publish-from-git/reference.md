# Reference

## `rcc cloud push`

| Option | Meaning |
|---|---|
| `--workspace` | The workspace id: "Account ID" (`-w`) under **Publish → Publish with rcc**. |
| `--robot` | The task package id (`-r`) in the same place. It stays the same when the package is renamed. |
| `--directory` | The folder holding `robot.yaml`. |
| `--source-commit`, `--source-branch`, `--source-folder`, `--source-message` | Optional. Where the version came from; v3 records them with the version. Write them as `--option=value`. |

`RCC_CREDENTIALS_ID` holds the key and the address: `<key>:<v3 address>/api/v1/rc/rcc/`. rcc reads it from the environment and doesn't save it.

**A robot without a task package yet:** create one in v3 by uploading the robot, or with rcc. The command prints the new package id:

```bash
rcc cloud new --workspace <workspace id> --robot "Invoice bot" --json
```

## The workspace API key

* **It belongs to the workspace, not to a person.** It keeps working when people leave, and v3 shows the key's name as the publisher.
* **Give it read and write access to task packages, and nothing else.** That is enough for everything in this guide.
* **It isn't limited to one package.** Keep DEV and PROD in separate workspaces, each with its own key, so the DEV key can't reach PROD.
* **Keep it in your CI's secrets,** never in the repository. Replace it by creating a new key, updating the secret, and then revoking the old one in v3.

## Good to know

* **Every push adds a version,** even when nothing changed. Workflows always run the latest version.
* **rcc can't download packages from v3 yet.** `rcc cloud pull` and `rcc cloud download` return 404. Git is where your source lives.
* **v3 also has Publish from GitHub.** A package can be linked to a GitHub repository, branch and folder under **Publish → Publish from GitHub**. Each version is then published by pressing Publish in v3, not on push. A linked package refuses `rcc cloud push`, so choose one method per package.
