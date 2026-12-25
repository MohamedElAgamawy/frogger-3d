# Frogger 3D

Cross the road and the river in 3D, in your browser. Tic-tac-toe is included too.

**[Try it](https://mohamedelagamawy.github.io/demos/games/)**

[![Frogger 3D](https://mohamedelagamawy.github.io/img/games.webp)](https://mohamedelagamawy.github.io/demos/games/)

## What it does

- **Three levels**: day, sunset and night
- **A 3D world** with moving water, traffic, logs, turtles and sound
- **Play your way**: arrow keys, W A S D, swipe or a gamepad
- **Tic-tac-toe** with a hard player that never loses

Built with React, TypeScript, Vite and Three.js.

## Run it on your computer

You need Node.js 24 or newer.

```
npm install
npm run dev
```

`npm test` checks the rules, and `npm run build` makes the files for a web server.

## How it works

`src/road-rules.ts` holds the rules of Frogger and `src/world.ts` draws them with Three.js. Because the two are separate, a test can play the game without a screen. `src/grid-rules.ts` holds the rules of tic-tac-toe.

## Where it comes from

The first versions were team projects: one game in C++ and one for Android. These are new versions, and none of the team’s code is here.

I made this version in 2026 with AI assistance. It isn’t client work.
