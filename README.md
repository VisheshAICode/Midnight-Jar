# Midnight Jar

**I trapped New Year's Eve in a jar. Wait for midnight.**

A small snowy town, a clock tower, fireworks over the roofs. Then the camera moves back, and you see that all of it is inside a glass jar on a table. The clock counts down from ten. The cork begins to shake. At midnight it jumps off, a fountain of sparks shoots out, and thousands of them write 2027 in the air.

By **Vishesh AI & Code** (Vishesh_Ai_Code) · BUILD BEYOND LIMITS.

## Features

- A complete little town: 34 houses, 24 pine trees, a clock tower with moving hands
- A real countdown: one firework on every second
- About 26,000 sparks. Each one knows its whole path from the start, so you can jump to any moment
- Sparks that hit the glass slide down on the inside
- The light of the fireworks falls on the snow, the glass and the table
- A cork that trembles, flies and lands
- 6,400 sparks that write the new year
- No image files, no 3D model files, no video footage

## Technologies

JavaScript, Three.js and WebGL (GLSL shaders).

## Dependencies

To watch: nothing to install. You need a current version of Chrome, Edge or Firefox.

To change the code: Node.js 18 or newer. `npm install` downloads Three.js and esbuild.

## Installation

Unzip `Midnight_Jar.zip` anywhere.

## Run it

**Easy way:** double-click `index.html`. The finished program is already built in `jar.js`, so it also works offline.

**After changing the code in `src`:**

```bash
npm install
npm run build
```

Then reload `index.html`. Or run `npm run watch` and open http://localhost:5173

## Controls

| Control | What it does |
|---|---|
| Drag | Turn the camera around the jar |
| Scroll | Zoom |
| Buttons, or `1` to `4` | Jump to Town, Countdown, Shake or Midnight |
| `Space` | Pause |
| `R` | Start again |

The page has no sound: the music in the reel was made separately.

## Project structure

```
Midnight_Jar/
├── index.html
├── style.css
├── jar.js              the finished, built program
├── package.json
├── README.md
└── src/
    ├── main.js         jar, table, night, light, controls
    ├── sparks.js       all fireworks and the writing
    ├── story.js        countdown, cork, camera
    ├── town.js         houses, trees, clock tower
    └── finish.js       glow, film colour and grain
```

## Make it yours

- Write something else in the sky, such as a name: `writing('2027', 6400)` in `src/sparks.js`. Short words work best
- The year on the paper tag: `fillText('2026'` in `src/main.js`
- More fireworks: add a line with `shell(time, [x, y, z], colour, size)` in `src/sparks.js`

## Licence note

`jar.js` contains Three.js, which is published under the MIT licence. The music in the reel is a new arrangement of "Auld Lang Syne", a traditional melody in the public domain.
