# Agent instructions

Read [shared skills](https://github.com/a-tsygankov/tools/tree/main/skills) and [release engineering](https://github.com/a-tsygankov/tools/blob/main/skills/release-engineering/SKILL.md). Version launcher and hosted apps independently; scope each PWA service worker to its own subpath. Require network-only UI version checks on startup, foreground and reconnect; preserve unsaved state. See [PWA reference](https://github.com/a-tsygankov/tools/tree/main/skills/pwa-reference). Verify CI and deployment; documentation-only changes need no runtime version bump.
