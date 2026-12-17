 ADO2GH Migration Scripts – Release Notes

The following enhancements have been implemented in the existing Azure DevOps-to-GitHub (ADO2GH) migration scripts and Azure DevOps Pipeline:

## 1. Support for GitHub Enterprise Cloud with Data Residency (GitHubDR)

Previously, there were separate scripts for migration to GitHub and GitHub Data Residency.

**ado2gh-migration.yml**
- Added two new pipeline variables, `GITHUB_TYPE` (`GitHub` or `GitHubDR`) and `GITHUB_API_URL`.
- Stage 1 now has a "Validate GitHub Type" step that stops the pipeline when `GITHUB_TYPE` is not supported, or when `GITHUB_TYPE` is `GitHubDR` and `GITHUB_API_URL` is not set.
- For GitHubDR, the same step also warns that Azure Boards Integration will be skipped.

**2_migration.sh (pipeline)**
- The script now reads `GITHUB_TYPE` and `GITHUB_API_URL` and stops early with a clear error if either is missing or invalid.
- For `GitHub` it uses `https://api.github.com`; for `GitHubDR` it uses the configured API URL.
- The URL is passed to `gh ado2gh migrate-repo` with `--target-api-url`, and it is also shown in the debug log.

**4_rewire_pipeline.sh (pipeline)**
- The script now checks `GITHUB_TYPE` and `GITHUB_API_URL` the same way as the migration script.
- It passes `--target-api-url` to the rewire command, so pipelines can be rewired to GitHubDR repositories.

## 2. GitHub Type-Based Authentication and Extension Install

**ado2gh-migration.yml (Stages 3, 5 and 6)**
- In GitHubDR mode, the hostname is taken from `GITHUB_API_URL`. The stage logs in to that host and checks the token there.
- The `gh-ado2gh` extension is then installed from its full GitHub URL, and `GH_TOKEN` is set again after the install.
- GitHub.com mode works as before.

## 3. GitHub Authentication Check before Post-Migration Validation

**ado2gh-migration.yml (Stage 4)**
- Previously, Stage 4 ran `3_post_migration_validation.sh` directly without first checking GitHub authentication.
- The validation step now first confirms that `GH_PAT` is set, logs in based on `GITHUB_TYPE`, and checks that the token works.
- It shows `gh auth status`, and only then runs the validation script.

## 4. Skip Azure Boards Integration for GitHubDR

**ado2gh-migration.yml (Stage 6)**
- Azure Boards integration is not supported for GitHub Enterprise Cloud with Data Residency.
- When `GITHUB_TYPE` is `GitHubDR`, a "Check GitHub Type" step shows a warning, and all Boards steps are skipped.
- A "GitHubDR Summary" step records why Boards integration was skipped.
- GitHub.com runs are not affected.

## 5. Migration Concurrency Limits

- The maximum number of migrations set to 10

## 6. Agent Pool and Timeout Configuration

**ado2gh-migration.yml (all stages)**
- Previously, a job pool was set only when a self-hosted agent was chosen.
- All six stages now set Microsoft-hosted agent jobs to use `ubuntu-latest` with a 360-minute timeout.
- Self-hosted agents in Stage 6 now have no timeout (0), the same as the other stages.
- The 60-minute step timeouts were removed from Stages 4, 5 and 6.

## 7. Additional Diagnostics in Pipeline Rewiring Summary

**ado2gh-migration.yml (Stage 5)**
- The Stage 5 summary now also prints `runDemoRepoMigration`, `skipBoardsIntegration`, `GITHUB_TYPE` and the migration job status, to help troubleshooting.
 GH Release Note : TBD
