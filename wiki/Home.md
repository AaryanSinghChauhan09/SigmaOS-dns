# SigmaOS-dns

DNS configuration and diagnostics — resolvectl/systemd-resolved wrapper: status, current servers, global set/reset, test resolution.

## Overview

`SigmaOS-dns` — DNS configuration and diagnostics — resolvectl/systemd-resolved wrapper: status, current servers, global set/reset, test resolution. It follows the fleet-wide
engineering principles: single responsibility, fail-fast errors, secure
defaults, AAA-tested code, and SigmaOS identity only.

## Component Contract

See `COMPONENT.toml` for the machine-readable contract (`provides`,
`depends_on`, maturity). See `AGENTS.md` for agent/contributor rules.

## See Also

- [SigmaOS](https://github.com/AaryanSinghChauhan09/SigmaOS) — fleet connector and registry
