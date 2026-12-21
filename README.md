# Tenths

Tenths is an open-source precision metrology app in early development for
machinists, machine builders, and rebuilders. The goal is to help you measure
the geometry of a machine or surface plate and see how it changes over time.

The first job is aligning a pair of linear rails on a CNC machine. Imagine
walking a precision level along one rail, recording a reading at each stop.
Tenths will use those readings to plot the rail’s height profile. After you
adjust the supports, you can repeat the survey and see where the rail moved
relative to your reference.

One project will follow the machine through its working life. You’ll be able
to compare the two rails, check for twist with a level across them, and revisit
the same stations after the grout cures or years later to check for settling.

## Current state

The app currently displays a title. The [first measurement plan](plans/001-measurement-model.md)
covers straightness on a single rail using manual readings and simulated data.
Measurement, plotting, project files, and instrument connections are still ahead.

Tenths is designed to run entirely in a modern Chromium browser. The plan is
to keep project files on your computer and let you work without an account,
a server for your data, or a connected instrument.

## Run locally

With Node.js 22.12 or newer and npm installed, run these commands from the
repository root.

```sh
npm ci
npm run dev
```

Open the URL Vite prints in a current Chromium browser.

The React app lives in [apps/web](apps/web). The TypeScript calculations
belong in [packages/metrology](packages/metrology), independent of the UI.
Run `npm run typecheck` to check both workspaces or `npm run build` to
typecheck and build the static site in `apps/web/dist`.

## License

[MIT](LICENSE)
