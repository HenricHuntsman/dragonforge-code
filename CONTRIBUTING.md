# Contributing

Contributions, experiments and learning-oriented improvements are welcome. Start with the README and existing issues. Preserve upstream credit and avoid unrelated changes.

## Development workflow

1. Create a focused branch from the current development base.
2. Explain the problem and proposed change.
3. Add or update tests where practical.
4. Record the exact commit, environment, commands and observed results.
5. Submit a pull request with known limitations and any skipped checks.

## Validation

Run `bash -n opencode-modes.sh build-opencode.sh` and `bash tests/test-launcher.sh`. Keep live Ollama and Go build results separate from shell fixture tests.

## Research and licensing

Preserve original copyright notices. Confirm permission to contribute or redistribute third-party material before including it. Do not commit secrets, private logs, proprietary assets or model weights without appropriate authorization. Report vulnerabilities using [SECURITY.md](SECURITY.md).

Incomplete experiments are welcome when clearly labelled. There is no requirement to rush a contribution into a release.
