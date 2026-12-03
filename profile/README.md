# Zhang Lab

Code, pipelines and paper materials from the Zhang Lab.

## How we name repositories

Every repo belongs to one of four categories. The name starts with the
category's prefix, and the repo's `Repo_Category` property must match it.

| Category | Prefix | Example | What goes here |
|---|---|---|---|
| `core_pipeline` | `pipe-` | `pipe-dia-quant` | Lab pipelines people rely on. Reviewed, tested, protected `main`. |
| `paper_repo` | `paper-` | `paper-2026-smith-phospho` | Code and figures for one paper. Frozen and archived after publication. |
| `shared_resource` | `res-` | `res-fasta-databases` | Shared helpers, reference files, protocols, docs. |
| `sandbox` | `sandbox-` | `sandbox-jdoe-test-models` | Personal experiments. Private. Can be deleted any time. |

Naming rules:

- lowercase letters, numbers and hyphens only. No spaces, no underscores.
- `paper-` repos use `paper-<year>-<first-author-lastname>-<short-topic>`.
- `sandbox-` repos include your GitHub username.
- Keep it short. If you need more than five words, use the description.

## Repo properties

Each repo has two custom properties. Set them when you create the repo.

- `Repo_Category`: `core_pipeline`, `paper_repo`, `shared_resource` or `sandbox`
- `Status`: `active`, `paused`, `published` or `archived`

## Data rules

- Never commit raw data (`.raw`, `.mzML`), databases (`.sqlite`) or secrets (`.env`).
- Create new repos from [res-repo-template](https://github.com/Zhanglabsuny/res-repo-template) ("Use this template"). It already has our `.gitignore`, a README layout and a citation file.
- Adding the rules to an old repo? Copy in the [.gitignore template](https://github.com/Zhanglabsuny/.github/blob/main/templates/lab.gitignore).
- Raw data lives on lab storage. Put the path or DOI in the README instead.
- GitHub rejects files over 100 MB. If you hit that, the file doesn't belong here.

## Joining

Ask the PI or an org owner to add you. Turn on two-factor authentication first.
