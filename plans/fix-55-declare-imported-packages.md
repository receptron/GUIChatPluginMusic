# Declare the imported packages (#55)

The published `dist/vue.js` imports `opensheetmusicdisplay`, but `package.json` does not declare it. It arrives only through `@modernized/osmd-audio-player`.

They are declared in the ranges that the lockfile already resolves, so no installed version changes here.
