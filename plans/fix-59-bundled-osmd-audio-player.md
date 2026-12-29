# Declare osmd-audio-player as what it is: a bundled package (#59)

`vite.config.ts` names the player by its former package name, so the entry matches nothing and the build bundles the player. `package.json` still lists it as a runtime dependency, so applications install a package that they never load.

1. Remove the entry that matches nothing from `rollupOptions.external`.
2. Move `@modernized/osmd-audio-player` to `devDependencies`, and raise it to `^1.0.3`.
3. Check that the built files do not change.

Loading the player from its own package was tried first and dropped. The player is an ES module only, so the CommonJS build received the module object instead of the class, and the view failed when it created the player.
