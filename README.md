# Power Platform ALM template (GitHub Actions)

A small template for keeping a Power Platform solution in Git when your environments don't last.
Export from dev, unpack, and review the change as a pull request. Then pack as managed and import into a target.

Part of a personal portfolio build: [srs014.github.io](https://srs014.github.io). Sample solution only.

## Workflows

| Workflow | Runs | What it does |
| --- | --- | --- |
| `who-am-i.yml` | Manually | Checks the service principal can connect to dev |
| `export-unpack.yml` | Manually | Exports the solution from dev twice (unmanaged and managed), unpacks both into `solution/<name>/`, opens a pull request |
| `pack-deploy.yml` | On merge to `main` touching `solution/`, or manually | Packs the solution as managed and imports it into the target |

Actions are Microsoft's [GitHub Actions for Power Platform](https://learn.microsoft.com/power-platform/alm/devops-github-available-actions).

## Setup

1. Create an app registration with a client secret, and an application user for it in each environment.
   `pac admin create-service-principal --environment <env>` does both for one environment.
2. Add these repository **secrets** (Settings > Secrets and variables > Actions):
   `PP_APP_ID`, `PP_CLIENT_SECRET`, `PP_TENANT_ID`, `PP_DEV_URL`, `PP_TARGET_URL`.
   The environment URLs are secrets, not variables, so they're masked in the logs of a public repo.
3. Allow GitHub Actions to create pull requests (Settings > Actions > General > Workflow permissions).
4. Run **Who am I**, then **Export and unpack solution**.

Never commit a secret. The solution folder holds unpacked XML only.

## Why it exports twice

`pack-deploy.yml` packs the folder as **managed**. SolutionPackager can't turn an unmanaged export into a managed one ("the tool can't convert one type to another", Microsoft Learn: SolutionPackager tool). So `export-unpack.yml` exports both types and unpacks them with `solution-type: Both`. The first version of this template exported unmanaged only, and a local `pac solution pack --packagetype Managed` on that folder failed with "Solution package type did not match requested type".
