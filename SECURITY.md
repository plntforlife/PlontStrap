# Security Policy

## Supported versions

| Version | Supported |
|---|---|
| 2.0.x beta | ✅ |
| Older | ❌ |

## Reporting a vulnerability

Please **do not** open a public issue for security problems.

Use [GitHub private vulnerability reporting](../../security/advisories/new) or message the maintainer privately on [Discord](https://discord.gg/uADFSFaRcf). Include the steps to reproduce and the impact. You will get a reply as soon as possible.

## Verify your download

Official builds are published only in this repository's [Releases](../../releases) and on the project website. Each release lists a SHA-256 checksum. To check it in PowerShell:

```powershell
Get-FileHash .\Plontstrap.exe -Algorithm SHA256
```

If the hash does not match, do not run the file.
