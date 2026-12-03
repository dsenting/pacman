# Pac-Man

A browser port of the classic arcade game. Single HTML file, no build step, no dependencies.

**Play:** https://pacman-sigma-mauve.vercel.app

## Features

- 28×31 maze with 244 pellets, tunnels, and a ghost house
- Four ghosts with arcade-style targeting, scatter/chase schedules, frightened and eaten states
- Fruit bonuses, level progression, extra life, saved high score
- Keyboard, swipe, and on-screen touch controls
- WebAudio sound effects, pause, mute, reduced-flashing option

## Run locally

Open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Controls

| Action | Keys |
| --- | --- |
| Move | Arrows or WASD |
| Start / confirm | Enter or Space |
| Pause | P or Esc |
| Mute | M |

On touch devices, swipe on the board or use the on-screen D-pad.

## Deploy

The site is deployed to Vercel from this folder. To publish an update:

```sh
npx vercel deploy --prod
```
