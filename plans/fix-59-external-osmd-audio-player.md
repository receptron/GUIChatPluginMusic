# Load osmd-audio-player from its own package (#59)

`vite.config.ts` names the player by its former package name, so the build bundles it although `package.json` declares it.

1. Raise `@modernized/osmd-audio-player` to `^1.0.3`.
2. Name `@modernized/osmd-audio-player` in `rollupOptions.external`.
3. Compare the old and the new build in a browser: draw a score, play it, and let it finish.

The version of this plugin is not changed here; the change reaches users with the next release.
