# Setara — The Balancing Scale

**English** | [Bahasa Indonesia](README.id.md)

**Setara** is an algebra learning game for Indonesian kids. Players learn **moving terms across an equation** by balancing a scale: whatever you do to one side, you must do to the other.

Free, lightweight, and playable offline once installed on Android.

![Setara screenshot](docs/screenshot.jpg)

## How to Play

1. Look at the equation on the scale, for example `x + 3 = 7`.
2. Move or remove weights on both sides until `x` stands alone.
3. A balanced scale means your step was correct.
4. Finish chapter after chapter, from the simplest equations to harder ones, following Kibo and friends.

## Features

- Learn moving terms visually through a scale, not by memorizing formulas.
- Story chapters with cute sea characters.
- Installable on Android, playable offline.
- Lightweight, no ads, no account.

## Download

The latest Android APK is on the [Releases](https://github.com/erkaltet/setara/releases) page.

> If an older version with a different signature is already installed, uninstall it once first, then install the latest. Later updates install over the top.

## Run Locally

```bash
bun install
bun run dev
```

Then open the address Vite prints in your terminal.

Production build:

```bash
bun run build
```

## Tech

- React + TypeScript + Vite
- Tailwind CSS
- Capacitor for Android

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

Not yet decided. Contact the repo owner for use beyond personal learning.
