# Texas Hold'em

A four-seat No-Limit Hold'em table — you against three bots — in a single
self-contained HTML file. No build step, no dependencies, no server.

## Play

Open `index.html` in a browser. That's it.

You start with 1000 chips, as does each bot. Blinds are 10/20 and the button
rotates every hand. Play until someone takes the table.

Query flags:

| URL | Effect |
|---|---|
| `index.html` | normal game |
| `index.html?fast=1` | no bot thinking delay |
| `index.html?test=1` | run the self-test suite instead of the game |

## What's implemented

- Full hand flow: preflop → flop → turn → river → showdown, with the big
  blind's option to raise preflop.
- Correct five-of-seven hand evaluation, including the A-2-3-4-5 wheel (where
  the ace plays low) and full kicker resolution.
- Side pots layered by contribution level, so a short stack going all-in
  against two deeper players is settled correctly.
- Uncalled bets are returned to the bettor before pots are built.
- Split pots, with odd chips going to the first winner left of the button.
- Heads-up blind reversal once the table is down to two players: the button
  posts the small blind and acts first preflop, last postflop.
- Minimum-raise tracking — a full raise reopens the action, a short all-in
  does not increase the minimum for later raisers.
- Three bot personalities (tight / solid / loose) with occasional bluffs.

### Known simplification

After a short all-in that is smaller than a full raise, players who have
already acted must call the extra but are also still allowed to re-raise. In
a real card room the action would be closed to them. It only comes up in a
narrow all-in spot and does not affect chip accounting.

## Tests

Open `index.html?test=1`. 52 assertions cover hand ranking and category
ordering, the wheel, kickers, ties, best-five-of-seven selection, side-pot
layering, uncalled-bet refunds, and chip conservation across 40 auto-played
hands. The page also sets `window.__testsPassed` so a headless driver can
read the result.

Headless run (Chromium and Playwright are already available in this
environment — do not run `playwright install`):

```js
// verify.mjs
import pw from 'playwright';
const browser = await pw.chromium.launch();
const page = await browser.newPage();
await page.goto('file:///absolute/path/to/index.html?test=1');
await page.waitForFunction(() => window.__testsPassed !== undefined);
console.log(await page.evaluate(() => window.__testsPassed));
await browser.close();
```

`window.__poker` also exposes the game state and `act()` so a script can
drive real hands and assert that chips in play stay at 4000.

## Layout

Everything lives in `index.html`, split into commented sections: cards, hand
evaluation, pots, game state, betting engine, hand resolution, bot AI,
rendering, and the test suite.
