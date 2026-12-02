# Security policy

This policy covers every Starchild Innovations project: SessionPilot, Wardyn, Noia and Comic Cataloguer.

## Reporting a problem

Please email **support@starchildinnovations.com** with "Security:" and the project's name in the subject. Do not open a public issue for a security problem.

Include what you found, how to reproduce it, the version or commit you tested, and what an attacker could do with it. Zach Lipscomb reads every report and will reply as soon as he can, and will tell you when a fix is published. If you would like to be credited, say so.

## Supported versions

Fixes land on each project's `master` branch first, and go out in its next release. Please test against `master` where you can.

## Things to know

- These projects run on your own computer or server. They send nothing to Starchild Innovations.
- Several of them send data to outside AI services using API keys you supply; each release's notes say which.
- Wardyn's Hyperliquid skill places real orders on the live exchange when asked in chat, with no separate confirmation step. Leave its wallet key unset if you do not want trading.
