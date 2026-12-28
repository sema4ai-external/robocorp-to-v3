# Publish robots from Git to v3

Push to `main`, and your robot gets a new version in its v3 task package. Your CI job runs `rcc cloud push`; there is nothing else to install.

```mermaid
flowchart LR
    A["git push<br/>to main"] --> B["GitHub Actions<br/>or GitLab CI"]
    B -- "rcc cloud push" --> C["v3 task package<br/>new version"]
    C --> D["v3 workflows run<br/>the latest version"]
```

## Quick start (GitHub)

On GitLab? See [GitLab CI](gitlab.md).

1. **Get two ids from v3.** Open the task package → **Publish → Publish with rcc**. The command there shows the package id (`-r`) and the account id (`-w`), which is your workspace id.
2. **Create a workspace API key** in v3 with read and write access to task packages only. It starts with `bpwk_`.
3. **Add the key to GitHub.** Under **Settings → Secrets and variables → Actions**, add it as the secret `V3_WORKSPACE_API_KEY`.
4. **Copy [`github/publish-to-v3.yml`](github/publish-to-v3.yml)** to `.github/workflows/` in your repository. Change the lines marked `<--`: the robot's folder and name, your v3 address, and the two ids.
5. **Push.** The new version shows in v3 with its commit, branch and message.

More robots? Add one copy of the file per robot, for example `publish-invoice-bot.yml`. Each robot then publishes only when its own folder changes.

## The command

This is all the CI job does, and you can run the same from your own machine:

```bash
export RCC_CREDENTIALS_ID="${V3_WORKSPACE_API_KEY}:https://us3.sema4.ai/api/v1/rc/rcc/"
rcc cloud push --workspace <workspace id> --robot <package id> --directory robots/my-robot \
    --source-commit="$(git rev-parse HEAD)" --source-branch="$(git branch --show-current)"
```

It needs rcc v21.6.0 or later. Keep the braces in `${V3_WORKSPACE_API_KEY}`: without them, the line fails in zsh, the default shell on macOS.

## Next

* **[DEV and PROD](dev-prod.md):** pull request checks, merges to DEV, and releases to PROD after approval.
* **[GitLab CI](gitlab.md):** the same two setups on GitLab.
* **[Many robots](many-robots.md):** one GitHub workflow and one mapping file for a repository with dozens of robots.
* **[Reference](reference.md):** `rcc cloud push` options, the API key, and good to know.
