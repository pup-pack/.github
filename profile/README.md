# PUP Pack: Professional Upkeep of Projects

<img
src="https://raw.githubusercontent.com/pup-pack/pup-up/main/docs/images/pup.png"
alt="pup logo" width="110">

> An opinionated collection of tools for maintaining individual repositories
> and managing repository fleets.

## Purpose

The **PUP** tools keep a fleet of repositories UP-to-date
on a shared professional standard:
syncing infrastructure files, checking structure,
cleaning up generated content, and
observing activity over time.

Each command-line tool runs with **no install** via `uvx`.
Dry run is the default for most,
so nothing is changed without an explicit flag.
The exceptions are `pup-sit`, which changes files when you run it,
and `repo-census`, which saves its results.

## The Pack

| Tool                                                   | PyPI                                          | Purpose                                                                    |
| ------------------------------------------------------ | --------------------------------------------- | -------------------------------------------------------------------------- |
| [pup-up](https://github.com/pup-pack/pup-up)           | [PyPI](https://pypi.org/project/pup-up/)      | Syncs repo infrastructure from maintained templates                        |
| [pup-down](https://github.com/pup-pack/pup-down)       | [PyPI](https://pypi.org/project/pup-down/)    | Reports repo infrastructure changes that may belong in canonical templates |
| [pup-check](https://github.com/pup-pack/pup-check)     | [PyPI](https://pypi.org/project/pup-check/)   | Checks repo structure and configuration for consistency                    |
| [pup-clean](https://github.com/pup-pack/pup-clean)     | [PyPI](https://pypi.org/project/pup-clean/)   | Cleans repo by removing generated artifacts                                |
| [pup-sit](https://github.com/pup-pack/pup-sit)         | [PyPI](https://pypi.org/project/pup-sit/)     | Gets a Python project ready to push or release                             |
| [pup-shape](https://github.com/pup-pack/pup-shape)     | [PyPI](https://pypi.org/project/pup-shape/)   | Shows how a project is organized                                           |
| [repo-census](https://github.com/pup-pack/repo-census) | [PyPI](https://pypi.org/project/repo-census/) | Observes Git repositories and collects historical GitHub repository data   |
| [pup-core](https://github.com/pup-pack/pup-core)       | [PyPI](https://pypi.org/project/pup-core/)    | Shared inspection, metadata, and path-safety primitives (library)          |

### GitHub Actions

| Action                                                       | Marketplace                                                              | Purpose                                        |
| ------------------------------------------------------------ | ------------------------------------------------------------------------ | ---------------------------------------------- |
| [link-checker](https://github.com/pup-pack/link-checker)     | [Marketplace](https://github.com/marketplace/actions/pup-link-checker)   | Checks links in Markdown, HTML, and YAML files |
| [sbom-generator](https://github.com/pup-pack/sbom-generator) | [Marketplace](https://github.com/marketplace/actions/pup-sbom-generator) | Generates Software Bills of Materials (SBOMs)  |

### Templates

Default Templates: [pup-pack/templates](https://github.com/pup-pack/templates)

What each template does: [Template Reference](https://github.com/pup-pack/templates/blob/main/REFERENCE.md)

## Software Engineering Philosophy

Carefully vetted and documented files,
reliable commands, and
proven workflows represent countless decisions
ready to work for the next project.

We can go from idea to release in less than a day
by applying:

- Established repository structure and configuration.
- Consistent documentation and changelogs.
- Reproducible environments managed with `uv`.
- Automated linting, type checking, and testing.
- Established versioning and release procedures.
- Automated PyPI publication and documentation deployment.
- Ongoing automated maintenance and repository observation.

We rigorously employ proven procedures,
evolving them for demonstrated reasons only.
Improvements are then distributed across a fleet of similar projects
using tools and automation as much as possible.

Standardizing the **mechanics of development**
leaves a lot more room for **creativity**.

Innovation velocity is enabled by the rigor
that precedes it.

## Use The Command Line Tools

Except for `pup-sit`, the commands that change repository files default to a dry run.
Nothing is changed unless you provide `--write` or `--delete`.

Add `@latest` to any command to force the newest published version
(e.g. `uvx pup-up@latest`).

### One Repository

Run from inside the repository.

| Command                  | What happens                                   |
| ------------------------ | ---------------------------------------------- |
| `uvx pup-up`             | Show what infrastructure files would change    |
| `uvx pup-up --diff`      | Show the exact line-by-line changes            |
| `uvx pup-up --write`     | Apply the changes (**destructive**)            |
| `uvx pup-down`           | Report infrastructure changes for templates    |
| `uvx pup-check`          | Report structure and configuration issues      |
| `uvx pup-clean`          | Show what generated artifacts would be removed |
| `uvx pup-clean --delete` | Remove them (**destructive**)                  |
| `uvx pup-sit`            | Clean, update, check, test, and stage changes  |
| `uvx pup-shape`          | Show how the project is organized              |
| `uvx repo-census`        | Observe the repository                         |

### Repository Fleet

Run from the folder that contains the repositories.

| Command                              | What happens                                   |
| ------------------------------------ | ---------------------------------------------- |
| `uvx pup-check --recursive`          | Check every repository                         |
| `uvx pup-clean --recursive`          | Show removable artifacts in every repository   |
| `uvx pup-clean --recursive --delete` | Remove them from every one (**destructive**)   |
| `uvx repo-census --recursive`        | Observe every repository                       |

### GitHub History

Run from the folder where you keep the census.
These commands use the GitHub API, so the repositories don't need to be on your computer.
Collecting requires a `GITHUB_TOKEN`.

| Command                   | What happens                                         |
| ------------------------- | ---------------------------------------------------- |
| `uvx repo-census collect` | Save activity, traffic, and open pull requests       |
| `uvx repo-census report`  | Create a report from the saved data                  |

## Safety

**Dry run** is the default for every command that changes repository files,
except `pup-sit`.

`pup-sit` deletes disposable files, updates dependencies and tool versions,
and stages the changes. It never commits or pushes.
Review all changes before committing.

For the other commands, only explicitly managed files are changed,
and `--write` / `--delete` are required to modify anything.

Selected paths must be safe, repository-relative, and managed.

`repo-census` only reads from GitHub.

CAUTION: The `repo-census` `collect` command saves a local database,
which can include private repository names.
Keep the local database out of public repositories,
e.g. add it to `.gitignore`.

## Conventions

Every supporting file documents its own purpose and decisions inline;
the reason for each decision lives in the associated file.
Repository structure and the layered file conventions are defined in
[templates](https://github.com/pup-pack/templates).

## Interactive Project Explainer

The
[Professional Python Project Explainer](https://github.com/pup-pack/professional-python-project-explainer)
is a browser-based Marimo app for exploring common files and folders
in professional Python repositories.

It fetches the selected repository **structure** live from GitHub
and explains the purpose and rationale for common project contents.

[Open the Professional Python Project Explainer](https://pup-pack.github.io/professional-python-project-explainer/)
