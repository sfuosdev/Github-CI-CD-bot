# Security

## Workflow permissions

The bot follows the principle of least privilege. Each job receives only the
permissions required to complete its task.

| Job             | Permission      | Purpose                                    |
| --------------- | --------------- | ------------------------------------------ |
| test-typescript | contents: read  | Check formatting, lint and run tests       |
| test-action     | contents: read  | Build and test the local action            |
| publish-dist    | contents: write | Publish the bundled bot to the dist branch |

The publishing job runs only on pushes to main after both test jobs pass.

## Action pinning

External GitHub Actions are pinned to full commit SHAs to prevent unexpected
changes to the code executed by CI. Version comments identify the corresponding
major release.

## Credential handling

The GitHub token and Gemini API key are registered with core.setSecret() before
configuration validation.

The LLM client uses a generic warning when a request throws after a retry to
avoid logging potentially sensitive exception details.

## Pull requests from forks

The CI workflow uses `pull_request` to run checks on proposed changes. For pull
requests from forks, GitHub provides a read-only `GITHUB_TOKEN` and withholds
repository secrets.

We avoid `pull_request_target` because running untrusted code with elevated
permissions could expose secrets or allow unauthorized repository changes.

## AI input handling

The LLM client separates system instructions from user-provided pull request
content using distinct message roles.

Additional protections for untrusted PR descriptions, code changes and CI logs
are tracked in issue #31.

## Sandbox workflow

The sandbox workflow is tracked in issue #19. Its permissions must be reviewed
once the workflow is implemented.
