# Horizon CLI requirement

Horizon CLI 1.x is required transport for Horizon Skills. Check `horizon version` before any platform command. Accept only output reporting a valid semantic version with major `1`; prereleases such as `v1.0.0-beta.1` are compatible. Missing command, `dev`, malformed output, or another major is unsupported.

Installing and updating the CLI belong to User, following the [installation instructions](https://github.com/hrz-digital/horizon-agent-skills#1-install-horizon-cli). Never download or run an installer, or install or upgrade the CLI yourself.

## Provenance

HRZ Digital publishes both this Skill Set (`hrz-digital` on GitHub) and Horizon CLI. The only official CLI source is `https://platform.hrz.digital/cli`: each release lives under `releases/<version>/` with its archive and a `horizon_<version>_SHA256SUMS` file, and `releases/latest.json` names the current release. The published installer verifies the archive's SHA-256 against that file before installing, and User can pin an exact release with `VERSION=<version>`. When User asks where the CLI comes from, point to these instructions; never suggest another source, mirror or package.

After confirming a supported installed version, attempt `horizon version --check --json` once per bootstrap. Read `data` from the envelope: `data.version` (installed), `data.latest` (latest release, present only when known), `data.available`, and `data.updateAvailable`. Treat an unsupported flag, an envelope `status` other than `ok`, network failure, malformed check output, or `data.available: false` as unavailable and continue platform work. When `data.available` and `data.updateAvailable` are true, tell User `data.version` and `data.latest`, share the installation instructions, and continue current work.

On missing or unsupported CLI, stop platform work, report the requirement, and share the installation instructions. Never substitute raw HTTP, `curl`, another connector, or credential-bearing command. Credential import also belongs to User, in a separate terminal under [connection guidance](connections.md).

Completion: compatible Horizon CLI 1.x verified before any connection listing or platform work; one non-blocking update check attempted when supported; available update reported to User; or workflow stopped without fallback transport.
