# Friendly fish pond

A little garden pond to keep open in a tab. Poke the water, feed the fish, pat the dog.

**[Visit the pond](https://goldfishpond.vercel.app)** · Made by [Lucie Oken](https://www.linkedin.com/in/lucieoken/)

![Ripples spreading across a painted goldfish pond as a dachshund walks in](docs/readme/pond.gif)

## The idea

An old-school Flash toy, the kind you'd leave running for no reason, set in a garden pond and inspired by summer in the Netherlands. There are no scores, streaks or goals. The brief was for a storybook garden that feels drawn by hand and a little imperfect. It works if someone smiles, leaves the tab open and sends the link to somebody else.

## Things to try

- **Poke the water.** Ripples spread and bounce off the edges.
- **Feed the fish** from the cup on the edge of the pond.
- **Pat the dachshund** who wanders in to visit.
- **Tap the frog.** It croaks back.
- **Switch to night.** Fireflies come out, crickets replace the birds and the dog falls asleep.
- **Change the art style** from the tab on the left.

## Two styles, one garden

| Watercolor | Pixel, by day | Pixel, by night |
| --- | --- | --- |
| ![The painted pond](docs/readme/watercolor.jpg) | ![The pond as pixel art](docs/readme/pixel-day.jpg) | ![The pixel pond at night](docs/readme/pixel-night.jpg) |

The pixel version is a tribute to Mark Ferrari's color-cycling scenes, which you can see in [Canvas Cycle](https://www.effectgames.com/demos/canvascycle/). As in the originals, the water shimmers because the colors rotate through a fixed palette. The pixels themselves stay put.

## How it's made

Plain JavaScript and the browser's canvas. No frameworks, no build step and nothing to install.

**One interesting thing:** the garden contains no image files and no sound files. Every fish, leaf and ripple is drawn by code, and the wind, birds, crickets and croaks are synthesized in the browser as you listen.

## Run it

The page needs a small local server, because browsers block this kind of script when you open the file directly:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## What's in here

| File | What it does |
| --- | --- |
| `src/water.js`, `src/fish.js`, `src/dog.js`, `src/food.js` | The things that live in the garden |
| `src/audio.js`, `src/ambient.js` | Sound and small background life |
| `src/pixel/` | The pixel art version |
| `PRODUCT.md`, `DESIGN.md` | The brief and the visual rules |
