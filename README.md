# Tota Toli

Eighty parrots. Three simple rules. One very big lunch.

**Play it: https://shineyrbl-byte.github.io/tota-toli/**

![Tota Toli](screenshot.png)

## How to play

Hold your finger in the sky to call the parrots. Lead them to the mangoes, and keep them together when the hawk comes. Three sliders change the rules that every parrot follows.

## How it works

No parrot is the boss. Each one stays close to its neighbours, flies the same way and does not bump. These are the “boids” rules from 1986. The tests check that a flock really appears, and that it disappears without the rules.

Plain HTML, CSS and JavaScript. No build step and no accounts. The rules are in `logic.js` and the screen is in `app.js`.

## Run it

```
npm run dev
npm test
```

Then open http://localhost:4190.
