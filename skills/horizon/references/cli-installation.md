# Horizon CLI requirement

Horizon CLI 1.x is required transport for Horizon Skills. Check `horizon version` before any platform command. Accept only output reporting a valid semantic version with major `1`; prereleases such as `v1.0.0-beta.1` are compatible. Missing command, `dev`, malformed output, or another major is unsupported.

Installing and updating the CLI belong to User, following the [installation instructions](https://github.com/hrz-digital/horizon-agent-skills#1-install-horizon-cli). Never download or run an installer, or install or upgrade the CLI yourself.

After confirming a supported installed version, attempt `horizon version --check --json` once per bootstrap. Treat an unsupported flag, network failure, malformed check output, or `available: false` as unavailable and continue platform work. When `available` and `updateAvailable` are true, tell User the installed and latest versions, share the installation instructions, and continue current work.

On missing or unsupported CLI, stop platform work, report the requirement, and share the installation instructions. Never substitute raw HTTP, `curl`, another connector, or credential-bearing command. Credential import also belongs to User, in a separate terminal under [connection guidance](connections.md).

Completion: compatible Horizon CLI 1.x verified before any connection listing or platform work; one non-blocking update check attempted when supported; available update reported to User; or workflow stopped without fallback transport.
