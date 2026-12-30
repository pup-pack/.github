# PUP Pack: Professional Upkeep of Projects

<img
src="https://raw.githubusercontent.com/pup-pack/pup-up/main/docs/images/pup.png"
alt="pup logo" width="110">

> An opinionated collection of tools for maintaining individual repositories
> and managing repository fleets.

The **PUP** tools keep a fleet of repositories UP-to-date
on a shared professional standard:
syncing infrastructure files, checking structure,
cleaning up generated content, and
observing activity over time.

Each command-line tool runs with **no install** via `uvx`.
Most use dry run is the default;
except for running a repo-census,
nothing is changed without an explicit flag.

## The Pack

| Tool                                                   | PyPI                                          | Purpose                                                                    |
| ------------------------------------------------------ | --------------------------------------------- | -------------------------------------------------------------------------- |
| [pup-up](https://github.com/pup-pack/pup-up)           | [PyPI](https://pypi.org/project/pup-up/)      | Syncs repo infrastructure from maintained templates                        |
| [pup-down](https://github.com/pup-pack/pup-down)       | [PyPI](https://pypi.org/project/pup-down/)    | Reports repo infrastructure changes that may belong in canonical templates |
| [pup-check](https://github.com/pup-pack/pup-check)     | [PyPI](https://pypi.org/project/pup-check/)   | Checks repo structure and configuration for consistency                    |
| [pup-clean](https://github.com/pup-pack/pup-clean)     | [PyPI](https://pypi.org/project/pup-clean/)   | Cleans repo by removing generated artifacts                                |
| [repo-census](https://github.com/pup-pack/repo-census) | [PyPI](https://pypi.org/project/repo-census/) | Observes Git repositories and collects historical GitHub repository data   |
| [pup-core](https://github.com/pup-pack/pup-core)       | [PyPI](https://pypi.org/project/pup-core/)    | Shared inspection, metadata, and path-safety primitives (library)          |

Default Templates: [pup-pack/templates](https://github.com/pup-pack/templates)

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

Run a tool from inside a target repository.
All commands default to a dry run if no flags are provided.
Except for `repo-census`,
no changes are made unless the user provides a flag,
such as `--write` or `--delete`.

| Command                       | What happens                                   |
| ----------------------------- | ---------------------------------------------- |
| `uvx pup-up`                  | Show what infrastructure files would change    |
| `uvx pup-up --diff`           | Show the exact line-by-line changes            |
| `uvx pup-up --write`          | Apply the changes (**destructive**)            |
| `uvx pup-down`                | Report infrastructure changes for templates    |
| `uvx pup-check`               | Report structure and configuration issues      |
| `uvx pup-clean`               | Show what generated artifacts would be removed |
| `uvx pup-clean --delete`      | Remove them (**destructive**)                  |
| `uvx repo-census`             | Observe the current repository                 |
| `uvx repo-census --recursive` | Discover and observe repositories recursively  |
| `uvx pup-check --recursive`   | Check every repository under the folder        |
| `uvx pup-clean --recursive`   | Show removable artifacts in every repository   |
| `uvx repo-census collect`     | Save GitHub activity and traffic to a database |
| `uvx repo-census report`      | Create a report from the saved data            |

Add `@latest` to any command to force the newest published version
(e.g. `uvx pup-up@latest`).

## Safety

- Dry run is the default for every tool.
- Only explicitly managed files are changed.
- `--write` / `--delete` are required to modify anything.
- Selected paths must be safe, repository-relative, and managed.
- `repo-census` only reads from GitHub. Its `collect` command saves a local
  database, which can include private repository names.
  Keep it out of public repositories.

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
