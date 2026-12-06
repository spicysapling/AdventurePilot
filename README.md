# fork-ci

This branch is the fork's default branch and holds only fork-level automation.
The code lives on `dev`, a fast-forward-only mirror of
[AdventurePilotDev/AdventurePilot](https://github.com/AdventurePilotDev/AdventurePilot) `dev-src`
(upstream's source branch; upstream's own `dev` has been a force-pushed prebuilt since 2026-11-29),
kept current by `.github/workflows/sync-upstream.yaml`.
