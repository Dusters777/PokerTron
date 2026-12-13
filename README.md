# GRID HOLD'EM — No Limit Texas Hold'em

A Tron-style, single-file Texas Hold'em game: you vs 6 computer players. Plain HTML/CSS/JavaScript, no build step, no dependencies.

## Put it on GitHub (copy-paste)

1. On github.com, open your repo (or create a new one).
2. Click **Add file → Create new file**, name it `index.html`.
3. Paste the entire contents of `index.html` and click **Commit changes**.
4. Go to **Settings → Pages**. Under *Build and deployment*, set **Source: Deploy from a branch**, Branch: **main**, folder **/ (root)**, then **Save**.
5. After a minute your game is live at `https://<your-username>.github.io/<repo-name>/`.

Works on desktop and phones: in portrait the table becomes a tall oval with the controls underneath, and in landscape the controls move to a side panel.

You can also just double-click `index.html` on your computer to play locally.

## Features

- 52-card deck (no jokers), brand new every hand, shuffled with an unbiased Fisher-Yates shuffle driven by `crypto.getRandomValues` (the browser's cryptographic random number generator, with rejection sampling to remove modulo bias). A burn card is dealt before the flop, turn and river.
- 6 AI players with different personalities (tight/loose, passive/aggressive, bluff rate). They estimate hand strength with Monte Carlo simulation and weigh it against pot odds to fold, check, call, bet/raise or go all in. They bluff too: more often against fewer opponents, semi-bluffing with flush and straight draws, occasional bluff-raises and floats. Each one takes 3-5 seconds to decide.
- Rotating dealer button with small and big blinds. Blinds start at 50/100 and go up every 20 hands (100/200, 150/300, 200/400, 300/600, 400/800, 500/1000, 750/1500, 1000/2000 ... then keep doubling). The header shows the current level and how many hands until the next one. Correct action order pre-flop and post-flop, including heads-up rules.
- No Limit betting with minimum-raise rules, all-ins, main pot and side pots, split pots.
- Full hand evaluator (high card through royal flush, kickers, wheel straights). Winning cards light up at showdown, and AI cards are revealed when players are all in.
- Look and feel: a Tron-style neon world with a moving light grid and light-cycle trails, crystal-glass cards (cyan spades and clubs, neon yellow hearts and diamonds), and a glowing table.
- A green turn indicator: the player whose turn it is gets a pulsing green frame, AI players show "THINKING…" with a countdown bar, and on your turn you see "YOUR TURN" and the controls light up green.
- Winner announcements show the winner's name in green, then digital chips fly from the pot to the winner's seat with a "+amount" pop-up.
- Everyone starts with 10,000 chips. If you go broke, a **Re-buy in** button gives you 10,000 more. Busted AI players are replaced by a fresh program with 10,000 so the table stays full.

## Controls

- **Fold**, **Check / Call**, **Bet / Raise to** (slider, number box, ½ Pot and Pot shortcuts), **All In**.
- Keyboard: `F` fold, `C` check/call, `R` bet/raise, `Space` deal next hand.

## Tweaking

Near the top of the `<script>` in `index.html`:

```js
const START_CHIPS = 10000;
const HANDS_PER_LEVEL = 20;   // blinds go up every 20 hands
const BLIND_LEVELS = [[50,100],[100,200], ...];   // the blind schedule
const AI_THINK_MIN = 3000;   // AI players think 3-5 seconds
const AI_THINK_MAX = 5000;
```

Colors are CSS variables at the top of the `<style>` block: `--cyan`, `--yellow` and `--green`. Card size is `--cw`.
