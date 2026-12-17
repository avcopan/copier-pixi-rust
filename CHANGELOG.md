# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

## [0.3.3] - 2026-12-16

### Fixed
- `.gitignore`: ignore `/_freeze/`, Quarto's cache of executed cells, which Great Docs copies back to the project root after a build that runs code cells.

## [0.3.2] - 2026-12-16

### Changed
- `docs` workflow: also builds the documentation site on pull requests, so a page that fails to render shows up before the merge instead of after it. Only pushes to `main` (and manual runs) upload and deploy the site, and the concurrency group is per branch (`docs-<ref>`), so PR builds don't queue behind deployments while runs on `main` still deploy one at a time, in push order. A new push to a pull request cancels its older docs build.

## [0.3.1] - 2026-12-15

### Changed
- `lefthook.yaml`: a comment on the `check-clean` step explains that it is meant to pass only during a commit. While changes are unstaged (e.g. `pixi run pre-commit` before `git add`), it fails, which misled people and agents into chasing a non-problem.
- `lefthook.yaml`: quieter hook output. Lefthook prints only the summary and the output of failing steps (`output: [summary, failure]`), instead of about 4 KB of box drawing and colour codes per commit, all of which ended up in an agent's context. Colours stay on in a terminal, and piped output, as an agent sees it, now has no colour codes. Set `LEFTHOOK_OUTPUT` to see more.

## [0.3.0] - 2026-12-11

### Removed
- The `.claude/rules/` files (`rust-style.md`, `dependencies.md`) and the `rust-review` skill. The coding standards (including the Rust API Guidelines checklist) and the dependency policy now live in a shared Home Repo, read during review instead of loaded into every session, and Matt Pocock's `code-review` skill takes over from `rust-review`. `pixi run copier-update` deletes them from a generated project.

### Changed
- Dependency bounds: SPEC 0 lower bounds apply only to `requires-python` and to core packages likely to share an environment (SPEC 0's list plus pydantic); other external packages keep the `>=latest` floor that `uv add` writes.

## [0.2.11] - 2026-12-08

### Added

- `pixi run release` stops if `CHANGELOG.md` has no entries under `[Unreleased]` (the new `changelog-check` task, `scripts/changelog-check.sh`), before it runs `test-lowest` or changes anything. Before, an empty `[Unreleased]` became an empty version entry and empty GitHub release notes. The template repo's own release has the same check.

## [0.2.10] - 2026-12-04

### Changed
- `uv.lock` is gitignored: `pixi run add` runs `uv add`, which leaves one behind.

## [0.2.9] - 2026-12-03

### Added

- `.claude/rules/rust-style.md`: the Rust conventions beyond rustfmt and Clippy, moved here from a personal notes file so that collaborators get them: item order in a file and in `impl` blocks, invariants and `expect` messages, naming, and functional style. The `rust-review` skill now checks code against them.

## [0.2.8] - 2026-12-01

### Changed

- In-house packages are pinned exactly: `.claude/rules/dependencies.md` now says that a dependency on one of your own packages is `==` its release, in `pyproject.toml` and `pixi.toml` alike (`pixi run add <package>==<version>`), while external packages keep their SPEC 0 lower bounds and no upper bounds. `test-lowest` keeps these pins at their release (an `==` pin allows only one version), and the rules say never to lower one to make it pass. After updating, switch existing `>=` bounds on in-house packages to `==`.

## [0.2.7] - 2026-12-01

### Changed

- Faster pre-commit hook: it no longer runs `test-lowest`, and its test step skips tests marked `slow` (`pytest -m "not slow"`; the `slow` marker is registered in `pyproject.toml`). The `test` workflow still runs the full suite with both the newest and the lowest dependency versions, and `pixi run release` now runs `test-lowest` before `tbump`.

## [0.2.6] - 2026-11-23

### Changed

- `UV_NO_SYNC=1` in the `dev` environment, so `pixi run add`, `pixi run remove` and `pixi run uv ...` only update `pyproject.toml` and `uv.lock` and no longer sync a `.venv` in the project root. A stray `.venv` made great-docs run Quarto with it (it prefers `.venv/bin/python`), which broke `pixi run docs-build` (`No module named 'pygments'`). Delete an existing `.venv` after updating

## [0.2.5] - 2026-11-23

### Added

- `.claude/settings.json` enables the official `rust-analyzer-lsp` Claude Code plugin, and `rust-analyzer` is in the `dev` environment so the plugin finds it on `PATH`. Start Claude Code with the `dev` environment active (see the README, "Set Up Claude Code")

## [0.2.4] - 2026-11-23

### Added

- `pixi run test-one <test>` runs one Rust test by its full path (e.g. `my_mod::tests::my_test`) and shows what it prints, as `cargo test --locked --tests <test> -- --exact --nocapture`. It covers unit and integration tests, not doctests

## [0.2.3] - 2026-11-18

### Removed

- The `pixi run skills` task (`uvx library-skills --all --yes`). It cannot link skills in a Pixi project: the project is installed in editable mode, so library-skills also searches the project tree, finds a copy of each skill in every environment under `.pixi/`, skips them all as name collisions, and deletes existing links into another environment as orphaned. Link dependency skills by hand instead (see the README)

## [0.2.2] - 2026-11-18

### Changed

- The vendored agent skills (including `rust-review`) live in `.agents/skills/` (the agent-neutral location), and `.claude/skills` is a symlink to it (`_preserve_symlinks: true` in `copier.yml`), because Claude Code only reads `.claude/`. Ruff excludes `.agents` as well as `.claude`

### Added

- `pixi run skills` (`uvx library-skills --all --yes`) links the agent skills that your dependencies ship (SQLModel, FastAPI, ...) into `.agents/skills/`. With the symlink there is one set of links, so the `--claude` flag is not needed

### Migration

Before `copier update` (copier cannot replace a real `.claude/skills` folder with the symlink):

1. If the project has skill links of its own in `.claude/skills/` (such as `sqlmodel`), note them.
2. `git rm -r .claude/skills` and commit.
3. Run `pixi run copier-update`. It deletes the new skill files through the symlink, so restore them by copying `template/.agents/skills` from the template clone into `.agents/skills/`.
4. Links that were tracked in `.agents/skills/` survive the update. Recreate the others by hand (`ln -s ../../.pixi/envs/default/lib/python3.X/site-packages/<pkg>/.agents/skills/<pkg> .agents/skills/<pkg>`), and commit. Don't use `pixi run skills`: it was removed in the next release, because it deletes such links (see there).

## [0.2.1] - 2026-11-13

### Fixed

- Zed ran pyrefly, pyright and pylsp alongside ty, because the `"..."` in `.zed/settings.json` stood for every Python language server not named in the list, including the ones Zed's own default list turns off. The list is now just `["ty", "ruff"]`.

## [0.2.0] - 2026-11-12

### Changed

- **Breaking:** the project is now a Cargo workspace with two crates. The Rust library stays in the root (`Cargo.toml`, `src/`), and the Python bindings move into a separate crate, `py-<package_name>/`, which is not published to crates.io. The library no longer has a `python` feature or an optional PyO3 dependency, and the bindings can only use its public API. This is the layout that most Rust libraries with Python bindings use (see "Project Layout" and "The Bindings Crate" in the README). `pixi run copier-update` can't move code you have changed, so migrate an existing project by hand:
  1. Resolve the conflicts in `Cargo.toml` in favor of the template, then add your own dependencies back: library dependencies under `[dependencies]` in `Cargo.toml`, and those that were optional and part of the `python` feature in `py-<package_name>/Cargo.toml`.
  2. Move your `src/python.rs` to `py-<package_name>/src/lib.rs` (and `src/expressions.rs` to `py-<package_name>/src/expressions.rs`), keeping the new crate-level lines at the top of the template's `lib.rs`. Replace `crate::` paths by `<package_name>::`, and make every item the bindings use `pub` in the library.
  3. Remove the `mod python;` and `mod expressions;` lines, the `#[global_allocator]`, and every `#[cfg(feature = "python")]` from `src/lib.rs`.
  4. Run `pixi run pre-commit`.

- PyO3 0.30 instead of 0.29 in projects without the Polars plugin. Projects with the plugin stay on 0.29, which `pyo3-polars` 0.28 requires.

- The example function `greet` is now fallible, as an example of error handling: it returns `Result<String, GreetError>` in Rust, and raises `EmptyNameError` (a subclass of the package's new base exception, `Error`) in Python. With the Polars plugin, `greet_expr` fails with a `ComputeError`. See "Python Exceptions" in the README. This only affects new projects, and projects that still have the example.

### Fixed

- With the Polars plugin, `pixi run stubs` and `pixi run lint` failed on machines without a system C compiler (`failed to find tool "cc"`), because a Rust dependency of Polars compiles C code. The `dev` environment now includes `c-compiler`.

### Added

- The release workflow first checks that the version tag is on `main`, and stops otherwise, so that a tag on another branch can't publish a release.

### Changed

- The `prefix_channel` question also accepts a prefix.dev primary channel, which has no owner part: `<channel>` instead of `<owner>/<channel>`.

## [0.1.16] - 2026-11-09

### Changed

- `pixi run init` also sets up a clone of an existing project: in a directory that is already a Git repository, it skips `git init` and the initial commit (which used to commit any uncommitted changes) and doesn't print the commands for adding a remote

## [0.1.15] - 2026-11-09

### Added

- Floors in the `lowest` feature for old transitive packages that break `test-lowest` on Python 3.13 (`typing-extensions >=4.12`, `libstdcxx-ng >=13`), and PyPI wheels only (`no-build = true`), so that unbounded transitive PyPI dependencies don't resolve to ancient source releases.
- `.claude/rules/dependencies.md`, which tells Claude Code how to bound dependency versions: [SPEC 0](https://scientific-python.org/specs/spec-0000/) lower bounds for run dependencies, no upper bounds without a specific reason, and the newest versions of dev and test tools.

## [0.1.14] - 2026-11-02

### Added

- `.zed/settings.json`, which sets up Zed to match the pre-commit hooks: format on save with rustfmt and Ruff (which also sorts imports), Clippy checks with all features in rust-analyzer, and ty instead of basedpyright (see "Set Up Zed" in the README)

## [0.1.13] - 2026-10-30
### Changed
- The `prefix_channel` question asks for the full channel path, `<owner>/<channel>`, and rejects other values. A bare `<owner>` is not a channel, so publishing to it failed with `HTTP 403: Not authorized`.

## [0.1.12] - 2026-10-30

### Added

- A `conflicts` task (`pixi run conflicts`), which checks for unresolved merge conflict markers on its own, e.g. after a merge; the check is now in `scripts/conflicts.sh`, which the pre-commit hook and the `copier-update` instructions run directly, so that it also works when `pixi.toml` itself has conflicts

### Fixed

- The pre-commit hooks failed on a new project, because maturin 1.16 adds `__all__` to the generated type stub; the template's `_core.pyi` now includes it, and the `dev` environment requires `maturin >= 1.16`

## [0.1.11] - 2026-10-27

## [0.1.10] - 2026-10-22

### Fixed

- Rust tests failed to link with `unable to find library -lpython3.x` when run with the `python` feature, as rust-analyzer's Run/Debug buttons in VS Code do; the dev environment now sets `PYO3_BUILD_EXTENSION_MODULE`, so PyO3 no longer links libpython

## [0.1.9] - 2026-10-22

### Fixed

- Tombi warned that `pixi.toml` defines tables out of order; `[environments]` now comes before the `[feature.*]` tables, and `[feature.test.tasks]` follows `[feature.test.dependencies]`
- Clippy's `doc_markdown` lint failed on Google-style Python docstrings in `src/python.rs` whenever a parameter name contained an underscore; it is now allowed in that file
- Ruff's `PLR2004` (magic value) failed on literal expected values in tests; it is now ignored in `tests/`

## [0.1.8] - 2026-10-22

## [0.1.7] - 2026-10-22

### Added

- `.vscode/extensions.json`, which recommends rust-analyzer, the direnv extension, and Tombi (for TOML schemas), so that VS Code loads the Pixi `dev` environment from `.envrc` (see "Set Up VS Code" in the README), plus the Python (Ruff, ty), GitHub Actions, and YAML extensions
- `.vscode/settings.json`: format on save (rustfmt, Ruff), Clippy as rust-analyzer's checker, all Cargo features enabled so that `src/python.rs` is analyzed, ty instead of Pylance, and pytest in the Testing view (`test` environment)
- `rust-src` in the `dev` environment, which rust-analyzer needs to resolve the standard library

## [0.1.6] - 2026-10-22

### Added

- Lints from the [Rust API Guidelines](https://rust-lang.github.io/api-guidelines/) in `Cargo.toml`: `missing_docs` (C-CRATE-DOC, C-EXAMPLE), `missing_debug_implementations` (C-DEBUG), and `clippy::cargo_common_metadata` (C-METADATA)
- A `rust-review` agent skill in `.claude/skills/`, which reviews Rust code against the Rust API Guidelines and the Rust Book's conventions for `use` paths and public APIs (the judgment calls that the lints can't make)
- `keywords` and `categories` questions, which fill in the crates.io metadata that `cargo_common_metadata` requires; `copier update` asks them once for existing projects

## [0.1.5] - 2026-10-21

### Fixed

- Rerunning a release that failed partway failed again on the packages that were already uploaded; the publish tasks now skip existing files (`pixi upload prefix --skip-existing`, `uv publish --check-url`)

### Added

- `docs.yml` lets a running Pages deployment finish before starting the next one (`concurrency: pages`)
- A Troubleshooting entry for `ModuleNotFoundError: No module named '<package_name>._core'` in local environments

## [0.1.4] - 2026-10-21

### Fixed

- PyPI showed no license; `license = "MIT"` and `license-files = ["LICENSE"]` are now set in `pyproject.toml`
- The GitHub link printed by `pixi run release` used the package name instead of the repository name

### Removed

- The Rust cache from the `test` jobs of `test.yml`; Pixi builds the package in its own build directory, so the cache was never used

## [0.1.3] - 2026-10-20

### Fixed

- The tests failed on GitHub Actions with `ModuleNotFoundError: No module named '<package_name>._core'` whenever the Pixi environments were restored from the cache, since the compiled module of the editable install is not part of the cache; the workflows now install the package in non-editable mode (`BUILD_EDITABLE_PYTHON: "false"`), and caches created before this change must be deleted once

## [0.1.2] - 2026-10-20

### Fixed

- Clippy's pedantic `doc_markdown` lint failed the pre-commit hooks for package names with underscores, since the `CRATE.md` heading (the crate's documentation) named the package without backticks

## [0.1.1] - 2026-10-20

### Added

- The Rust API reference (`cargo doc`) in the documentation site, under "Rust API" in the navigation bar; `pixi run docs-rust` builds it on its own, and fails on rustdoc warnings
- `CRATE.md`, a short description of the Rust library, used as its crates.io page and as the landing page of its API reference (on docs.rs and the documentation site), with Rust code blocks run as doc tests
- The documentation site as the crate's `homepage` in `Cargo.toml`

### Fixed

- The PyPI page had no description, since maturin ignores Cargo.toml's readme when `pyproject.toml` has a `[project]` table; `readme = "README.md"` is now set in `pyproject.toml`

## [0.1.0] - 2026-10-20

### Added

- Documentation with Great Docs: `pixi run docs-build` and `pixi run docs-preview` build and preview the site, configured in `great-docs.yml`, and a docs workflow deploys it to GitHub Pages on every push to `main`
- The Great Docs agent skills (from great-docs v0.17.0) in `.claude/skills/`
- A `repo_name` question, used for `[project.urls]` in `pyproject.toml` (which adds links to the GitHub repository in the documentation site) and for `repository` in `Cargo.toml`
- A `pixi run copier-update` task, which runs `copier update` and commits the update if there are no conflicts, or else prints the conflicted files, the commands to commit, and a vimdiff cheat sheet
- `pixi run init` offers to set Git's merge tool to vimdiff, and ends with a reminder to link the documentation site under "About" on GitHub
- A pre-commit hook that fails on unresolved merge conflict markers and lists where they are (also for the template repository)
- A `pixi run stubs` task and pre-commit hook that generate the type stub of the compiled module (`_core.pyi`) from the Rust code, with PyO3's `experimental-inspect` feature and `maturin generate-stubs`

### Changed

- `_core.pyi` is now generated instead of hand-written, and includes docstrings (from the doc comments in `src/python.rs`, which are now in Google docstring style)
- `__version__` is exported with `#[pymodule_export]` instead of a `#[pymodule_init]` function, so that the generated stub is complete

## [0.0.2] - 2026-10-20

### Added

- Pre-commit hooks for the template repository (Ruff for the template test and actionlint for its workflows), and a `pixi run init` task to set up a clone

## [0.0.1] - 2026-10-20

### Added

- Initial release of the template, generating Pixi projects for Rust development with a Python interface, with:
  - A Rust library with Python bindings via PyO3, built by maturin, that is also usable as a plain Rust library
  - Optional Polars expression plugin setup
  - Packaging and release for Conda (prefix.dev) with Pixi, for PyPI with maturin-action and UV, and for crates.io with Cargo
  - Formatting and linting with rustfmt, Clippy, and Ruff, and static typing with Ty
  - Testing with `cargo test` and PyTest, with the newest and with the lowest compatible dependency versions
  - GitHub Actions workflow linting with actionlint
  - Git hooks with LeftHook
  - Versioning and release triggering with tbump
  - GitHub Actions workflows for testing and for publishing packages and GitHub releases
