# GitLab CI

The same `rcc cloud push` as on [GitHub](README.md), as GitLab jobs. The jobs run in Docker, so they need a runner with the Docker executor on an amd64 (x86-64) machine. GitLab.com's default Linux runners work.

## Quick start

1. **Get the two ids and create a workspace API key**, as in steps 1 and 2 of the [quick start](README.md#quick-start-github).
2. **Add the key to GitLab.** Under **Settings → CI/CD → Variables**, add `V3_WORKSPACE_API_KEY`. Make it **Masked**, and **Protected** if your default branch is protected, which it is by default.
3. **Copy [`gitlab/publish-to-v3.gitlab-ci.yml`](gitlab/publish-to-v3.gitlab-ci.yml)** to `v3-publish/` in your repository. Change the lines marked `<--`: the robot's folder and name, your v3 address, and the two ids. Include it from `.gitlab-ci.yml`:

   ```yaml
   include:
     - local: v3-publish/publish-to-v3.gitlab-ci.yml
   ```

4. **Push** to the default branch. The robot publishes when its folder changed. To publish at any time, start a pipeline by hand under **Build → Pipelines**.

More robots? Copy the `publish-my-robot` job in the same file, once per robot.

## DEV and PROD

The lifecycle is the one in [DEV and PROD](dev-prod.md), with merge requests in place of pull requests. Starting from a working quick start:

1. **Create the DEV packages and workflows** in v3, as on GitHub.
2. **Protect the default branch:** merges only through approved merge requests, with **Pipelines must succeed** on.
3. **Protect the release tags.** Under **Settings → Repository → Protected tags**, protect `*/v*` and allow only release managers to create them.
4. **Switch the template.** Replace the contents of `v3-publish/publish-to-v3.gitlab-ci.yml` with [`gitlab/publish-to-v3-dev-prod.gitlab-ci.yml`](gitlab/publish-to-v3-dev-prod.gitlab-ci.yml), and change the lines marked `<--`. If your `.gitlab-ci.yml` sets its own `stages:`, include `test` and `deploy`.
5. **Give each environment its own key.** Under **Settings → CI/CD → Variables**, replace `V3_WORKSPACE_API_KEY` with two variables of the same name, with the environment scopes `v3-dev` and `v3-prod`. Make both Masked and Protected.
6. **Require approval for PROD.** Under **Settings → CI/CD → Protected environments**, protect `v3-prod` and add approvers. This needs GitLab Premium or Ultimate. On GitLab Free, add `when: manual` under the `if:` line of the `prod` job instead: the release then waits for someone to press play.

| GitHub | GitLab |
|---|---|
| `plan` check on the pull request | `my-robot-plan` job on the merge request |
| `dev` job on push to `main` | `my-robot-dev` job |
| `prod` job on a release tag, after **Review deployments** | `my-robot-prod` job, after approval on the job page or under **Operate → Environments** |
| Rollback: **Re-run all jobs** on the previous tag's run | Rollback: run the previous tag's `my-robot-prod` job again |
| Hotfix: **Run workflow** on the hotfix branch | Hotfix: start a pipeline by hand on the hotfix branch. Protect the branch first, so the job can read the Protected key. |
