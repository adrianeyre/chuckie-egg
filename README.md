# Chuckie Egg Game

#### Technologies: TypeScript, React 19, Vite, SCSS

[![CI](https://github.com/adrianeyre/chuckie-egg/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/adrianeyre/chuckie-egg/actions/workflows/ci.yml?query=branch%3Amaster)
[![Coverage](https://codecov.io/gh/adrianeyre/chuckie-egg/graph/badge.svg?branch=master)](https://codecov.io/gh/adrianeyre/chuckie-egg)
[![Release](https://github.com/adrianeyre/chuckie-egg/actions/workflows/release.yml/badge.svg?branch=master)](https://github.com/adrianeyre/chuckie-egg/actions/workflows/release.yml)
[![Latest release](https://img.shields.io/github/v/release/adrianeyre/chuckie-egg?sort=semver)](https://github.com/adrianeyre/chuckie-egg/releases/latest)
[![Node](https://img.shields.io/badge/node-%3E%3D26-339933?logo=node.js&logoColor=white)](package.json)
[![pnpm](https://img.shields.io/badge/pnpm-%3E%3D12-F69220?logo=pnpm&logoColor=white)](package.json)
[![Conventional Commits](https://img.shields.io/badge/Conventional%20Commits-1.0.0-FE5196?logo=conventionalcommits&logoColor=white)](https://www.conventionalcommits.org)
[![semantic-release](https://img.shields.io/badge/semantic--release-conventionalcommits-e10079?logo=semantic-release)](https://github.com/semantic-release/semantic-release)

As Hen-House Harry, the player must collect the twelve eggs positioned in each level, before a countdown timer reaches zero. In addition there are piles of seed which may be collected to increase points and stop the countdown timer for a while, but will otherwise be eaten by hens that patrol the level, causing them to pause. If the player touches a hen or falls through a gap in the bottom of the level, he loses a life. Each level is made of solid platforms, ladders and occasionally lift platforms that constantly move upwards but upon leaving the top of the screen will reappear at the bottom. Hitting the top of the screen while on one of these lifts, however, will also cause the player to lose a life.

## Index

- [Installation and Run](#Install)
- [Screen Shots](#Shots)
- [Releases](#Release)
- [Play Chuckie Egg](#Play)

## <a name="Install">Installation and Run</a>

Requires **Node 26 or newer** and **pnpm 12 or newer**.

- To clone the repo and run the game

```shell
$ git clone https://github.com/adrianeyre/chuckie-egg
$ cd chuckie-egg
$ pnpm install
$ pnpm start
```

- Other useful scripts

```shell
$ pnpm build             # typecheck, then produce a static site in dist/
$ pnpm preview           # serve the built site
$ pnpm test              # run the test suite
$ pnpm lint              # ESLint
$ pnpm typecheck         # tsc --noEmit
$ pnpm format:check      # Prettier
```

## <a name="Shots">Screen Shots</a>

[![Screenshot](https://raw.githubusercontent.com/adrianeyre/chuckie-egg/master/src/images/screenshot1.png)](https://raw.githubusercontent.com/adrianeyre/chuckie-egg/master/src/images/screenshot1.png 'Game View')

[![Screenshot](https://raw.githubusercontent.com/adrianeyre/chuckie-egg/master/src/images/screenshot2.png)](https://raw.githubusercontent.com/adrianeyre/chuckie-egg/master/src/images/screenshot2.png 'Game View')

## <a name="Release">Releases</a>

Every pull request runs the **CI** workflow: formatting, lint, typecheck, the tests (in shards, with
coverage sent to [Codecov](https://codecov.io/gh/adrianeyre/chuckie-egg)) and the build, each as its
own job so they all run side by side. `CI passed` is the single check to require.

Merging to `master` runs CI once more on the merged commit; when it passes, the **Release** workflow
runs [semantic-release](https://github.com/semantic-release/semantic-release), which reads the
conventional-commit messages since the last tag, works out the next version, writes `CHANGELOG.md`,
tags the commit and publishes a GitHub release. The site is built from the same commit alongside it
and deployed to GitHub Pages once both have finished.

`conventional-changelog-conventionalcommits` 10.x needs `conventional-changelog-writer@9`, while the
newest `@semantic-release/release-notes-generator` and `@semantic-release/commit-analyzer` still ask
for `@8`. The override in `pnpm-workspace.yaml` pins every copy to 9; drop it once those plugins take
9 themselves.

## <a name="Play">Play Chuckie Egg</a>

- [Chuckie Egg](https://adrianeyre.github.io/chuckie-egg/)
