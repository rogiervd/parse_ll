# AGENTS.md

The `parse_ll` C++ library, built with Bazel.

## Layout

- `include/parse_ll/`: the public headers, in the Bazel target `//:parse_ll`.
- `test/parse_ll/`: the tests (Boost.Test).

## Building and testing

```bash
bazel test //test/...
```

- C++17, with `-Wall -Werror`: fix warnings rather than suppressing them.
- Choose the compiler with `--config=gcc` or `--config=clang`. CI tests both, on Linux and macOS.
- Optimised build: add `-c opt`.
- Check that every header includes what it needs:
  `bazel build --process_headers_in_dependencies --output_groups=compilation_outputs //:parse_ll`
- Sanitizers, with clang as in CI (the `ubsan` link flags are clang-only):
  `bazel test --config=clang --config=asan //test/...`, and the same with `--config=ubsan`.
- Valgrind: `bazel test //test/... --run_under=valgrind`.
- Coverage: `bazel coverage //test/...`.

## Sibling repositories

This module depends on `meta`, `utility`, `rime`, `range`, fetched from the registry at the versions in `MODULE.bazel`. To test against a local checkout instead, for a change that spans repositories:

```bash
bazel test --override_module=meta=../meta //test/...
```

Do not commit such overrides; the change in the other repository has to be released first, and the version in `MODULE.bazel` bumped.

## Formatting, linting and licences

- `pre-commit run -a` runs clang-format, buildifier, yamlfmt, yamllint and the REUSE licence check. Run it before committing.
- Every file needs licence information (REUSE): code (C++, Python, Bazel, YAML) has an Apache-2.0 SPDX header, documentation a CC-BY-4.0 one, and configuration files are listed in `REUSE.toml` as CC0-1.0. Copy the header from a neighbouring file.

## Pull requests and releases

- Commit messages: a short subject in the imperative, such as "Use std::any instead of boost::any".
- Do not commit `MODULE.bazel.lock` or the `bazel-*` symlinks.

## Cloud sessions

In Claude Code cloud sessions, GitHub source archives (`github.com/.../archive/...`) are fetched from a mirror. If such a download fails, the archive is missing from the mirror: tell the user rather than working around it.
