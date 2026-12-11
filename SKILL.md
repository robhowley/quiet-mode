---
name: quiet-mode
description: Use when running tests, linters, type checks, builds, and dbt.
---

Apply these flags to the existing command. Keep its working directory, local runner, environment and setup, configuration, execution arguments and scope, required reports, and exit status. Replace conflicting output flags instead of appending them; keep configured reporters that produce required reports.

Never truncate failures or discard stderr. Use native defaults for unlisted tools, unsupported flags, or when compact output loses needed evidence. On failure, inspect native reports/logs or rerun with more detail only when needed.

## Tests

- `pytest -q --tb=line` (use `--tb=short` when intermediate frames matter; keep the summary)
- `python -m unittest -q`
- `jest --verbose=false` only if it won't override intentional project verbosity. Don't use `--silent`; keep console diagnostics visible.
- `vitest run --reporter=minimal` if supported by the installed version; use `--reporter=dot` on older versions that support it.
- `mocha --reporter dot`
- `node --test --test-reporter=dot` keeps failure detail but omits ordinary diagnostics and the normal summary. Keep the existing reporter or use `spec` when either matters.
- `playwright test --reporter=dot`
- `go test` (no `-v`)
- `cargo test -q`
- `rspec --format progress`
- `phpunit --no-progress`
- `pest --compact`
- `dotnet test -v minimal --logger 'console;verbosity=minimal'` (VSTest)
- `mvn -B -ntp test`
- `gradle test --console=plain --warn`
- `swift test --quiet`
- `xcodebuild test -quiet`

## Lint, format, type check

- `ruff check --output-format=concise`
- `eslint --format stylish` (not `--quiet`: can skip rules)
- `prettier --list-different` (replace `--check`, don't combine them)
- `black --check` (not `--quiet`: hides filenames)
- `isort --check-only`
- `mypy --no-pretty`
- `tsc --pretty false`
- `pylint --reports=n --score=n`
- `shellcheck --format=gcc`
- `rubocop --format simple`
- `stylelint --formatter compact`
- `htmlhint --format unix`
- `vale --output=line`

## Compiler diagnostics

Add these flags to the existing compiler invocation without changing the task (a build stays a build, a type check stays a type check). Keep richer diagnostics when source excerpts are needed.

- Clang: `-fno-caret-diagnostics`
- GNU GCC: `-fno-diagnostics-show-caret` (on macOS, `gcc` may be Clang)
- `swiftc`: `-diagnostic-style llvm`

## Builds

- `cargo build -q`, `cargo check -q`, `cargo clippy -q`
- `dotnet build -v minimal`
- `mvn -B -ntp`, `gradle --console=plain --warn` (retain tasks)
- `swift build --quiet`, `xcodebuild -quiet`
- `make -s`, `ninja --quiet`

## dbt

- `dbt build --log-level warn` (also `test`) only when summaries aren't needed. Use normal `dbt compile` output when compiled SQL is requested.
- `dbt run --log-format json >dbt-run.jsonl` (when `jq` is available; keep stderr visible and preserve dbt's exit status).
- `jq -r 'select(.info.level == "error") | .info.msg' dbt-run.jsonl` (after the run; read the full log if `jq` fails or its output is empty or incomplete).
