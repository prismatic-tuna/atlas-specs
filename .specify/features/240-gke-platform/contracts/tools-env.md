# Contract: `infra/gcp/tools.env`

This is a data file that can be sourced by Bash. Consumers: `bootstrap-ci.sh`,
CI, and the deploy's tool install step.

## Format

- One `KEY=value` per line. Lines starting with `#` are comments.
- No other shell syntax: no `export`, quotes, substitutions or spaces around `=`.
- Exactly these keys, each exactly once:

| Key                  | Value                                                       |
| -------------------- | ----------------------------------------------------------- |
| `SHELLCHECK_VERSION` | exact version, e.g. `0.11.0`                                |
| `SHELLCHECK_SHA256`  | SHA-256 of the Linux x86-64 release archive                 |
| `JQ_VERSION`         | exact version                                               |
| `JQ_SHA256`          | SHA-256 of the `jq-linux-amd64` binary                      |
| `CLOUD_SDK_VERSION`  | exact version                                               |
| `CLOUD_SDK_SHA256`   | SHA-256 of `google-cloud-cli-<version>-linux-x86_64.tar.gz` |

Versions match `^[0-9]+(\.[0-9]+)+$`, and checksums match `^[0-9a-f]{64}$`.
Ranges, `latest` and empty values are invalid.

## Behaviour

- Installers download each artifact over HTTPS, check its SHA-256 and stop on
  a mismatch.
- `bootstrap-ci.sh` compares versions:
  - `shellcheck --version` (the `version:` line);
  - `jq --version` (`jq-<v>`);
  - `gcloud version --format=json` (`."Google Cloud SDK"`).
    It exits 1 on any difference.
- An invalid file is an error for every consumer (G-3).
