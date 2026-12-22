# Template of a Node.js Library

## Applying the template

Clone the repository and point `origin` at the repository for the new project:

```bash
git clone https://github.com/native-typescript/template-of-node-js-library.git <project-name>
cd <project-name>
git remote set-url origin <new-project-repository-url>
```

Remove the template's tags:

```bash
git tag -l | xargs -r git tag -d
```

Start an interactive rebase of the entire history:

```bash
git rebase -i --root
```

During the rebase, edit the following commits:

- `d70a09a` `chore: Add a stub README`: in `README.md`, rename `Template of a Node.js Library` to `<Project Name>`.
- `3e5c5ec` `chore: Add a stub CONTRIBUTING`: in `CONTRIBUTING.md`, rename `Template of a Node.js Library` to `<Project Name>`.
- `a452008` `chore: Add a Development Containers setup`: in `.devcontainer/Dockerfile`, `.devcontainer/devcontainer.json`, and `.devcontainer/docker-compose.yaml`, rename `template-of-node-js-library` to `<project-name>` and `template_of_node_js_library` to `<project_name>`.
- `37366aa` `chore!: Initialize an npm project`: in `package.json`, set `version` to `0.0.0`, rename `name` from `@native-typescript/template-of-node-js-library` to `@native-typescript/<project-name>`, and rename `template-of-node-js-library` to `<project-name>` in `bugs.url`, `homepage`, and `repository.url`; in `package-lock.json`, set both `version` fields to `0.0.0` and rename both `name` fields from `@native-typescript/template-of-node-js-library` to `@native-typescript/<project-name>`.
- `c92cb9d` `chore!: Add an entrypoint of the library`: in `module.ts`, rename `templateOfNodeJsLibrary_` to `<projectName>_`.
- `71ee1f1` `chore: Add a description`: in `package.json`, replace `"description": "A template of a Node.js library."` with the description of the project.

Dependabot is configured to run daily. If you want a different schedule, adjust the `interval` (and `day` when using `weekly`) of the `github-actions`, `devcontainers`, and `npm` entries in `.github/dependabot.yaml` during the rebase: `a5d727f` `chore: Add support for GitHub workflows` (`github-actions`), `a452008` `chore: Add a Development Containers setup` (`devcontainers`), and `37366aa` `chore!: Initialize an npm project` (`npm`).

Rename the template name to the project name, preserving the style of each occurrence: kebab-case (`<project-name>`), snake_case (`<project_name>`), lowerCamelCase (`<projectName>`), or Title Case (`<Project Name>`). Preserve the surrounding syntax (for example `@native-typescript/`, paths, and trailing underscores). Do not rename generic uses of "template" (for example in `eslint.config.ts` or `@conventional-changelog/template`). If the project is not in the `native-typescript` organization, also replace that owner in GitHub URLs.

Drop the commit that adds this section (`chore: Document how to apply the template`) and every commit whose message starts with `release:`.

### Repository variables and secrets

Configure the following in GitHub under "Settings" → "Secrets and variables" → "Actions":

Variables:

- `RELEASING__GIT__USER__EMAIL`: The email used for release commits.
- `RELEASING__GIT__USER__NAME`: The name used for release commits.

Secrets:

- `NPM__REGISTRY__ACCESS_TOKEN`: The access token for the npm registry. Also add it as a Dependabot secret under "Settings" → "Secrets and variables" → "Dependabot", because `.github/dependabot.yaml` uses it.
- `RELEASING__GIT__SSH_SIGNING_KEY`: The SSH private key used to sign release commits.

`GITHUB_TOKEN` is provided automatically by GitHub Actions and does not need to be configured.
