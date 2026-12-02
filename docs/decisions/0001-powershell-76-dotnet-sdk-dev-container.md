# 0001 - PowerShell 7.6 .NET SDK Dev Container

## Status

Accepted

## Context

The project used PowerShell 7.4 and a PowerShell-team container image based on
Ubuntu 22.04. PowerShell 7.4 is out of support, and those PowerShell-specific
images are no longer maintained.

The project needs a supported, reproducible development container while
retaining Windows as the execution platform for GPU telemetry and system sleep.

## Decision

Use PowerShell 7.6 LTS as the minimum supported runtime.

Build the Dev Container from the digest-pinned .NET 10 SDK Ubuntu 24.04 image
used by `pwsh-dev-template`. The container verifies its PowerShell major and
minor version and installs policy-pinned development modules.

Keep Windows CI and module execution; the Linux container remains a development
and validation environment.

## Alternatives Considered

Continue using the PowerShell 7.4 image: rejected because the runtime and image
are no longer supported.

Use an unpinned .NET SDK tag: rejected because image drift would weaken
reproducibility.

Move module execution to Linux: rejected because the project interacts with
Windows GPU tooling and sleep behavior.

## Consequences

Supported configurations use PowerShell 7.6 LTS to develop and run the module.

The Dev Container remains reproducible and follows Microsoft's supported image
distribution for PowerShell development.
