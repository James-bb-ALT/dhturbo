Forge 1.20.1 build of [PR #8](https://github.com/Pocky-l/dhturbo/pull/8) on upstream 1.6.5.

- Includes the upstream Distant Horizons 3.4.1 request mixin fix and worker cleanup.
- Retains the PR's surface sampling and cave handling changes. Adaptive sampling and feature scanning helpers are included as submitted, without enabling new generation modes by default.
- Replace the official Turbo jar with this build. Do not load both.

All 31 Forge GameTests passed twice. The first server logged an EntityStorage exception during shutdown after the tests. The second shutdown was clean. Client modpack validation pending.
