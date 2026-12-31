# Numpkin

A daily number game where solving the puzzle isn't enough. You score more for solving it in a way most people wouldn't spot.

**[Play Numpkin](https://celtadenya.github.io/numpkin/)** (free, no sign-up, works on phones)

## How to play

You get four cards and a target of 24 or 6. Use every card exactly once, with `+`, `−`, `×` and `÷`, to hit the target.

For example, with **3, 5, 6, 9** and a target of **24**:

| Solution | Points |
| --- | --- |
| 3 × (5 + 9 − 6) | 10 |
| 3 × (5 + 6) − 9 | 45 |
| 5 × (9 − 3) − 6 | 100 |

You have 75 seconds per hand. Once you find a solution, you can lock in the points or keep hunting for a rarer one before time runs out. A game is five hands, so a perfect score is 500.

## Ways to play

- **Daily:** five hands a day, the same for everyone.
- **Practice:** as many random games as you like.
- **Play with friends:** start a room and share the four-letter code. Everyone plays the same cards at once on their own phone.
- **Share a phone:** 2 to 4 players take turns on the same cards.

With friends, if two players solve a hand the same way, they both get zero.

Finding 100-point solutions unlocks new characters, and playing the daily on consecutive days builds a streak.

## How it works

**Finding every solution.** The game tries every way of combining the four cards. Fractions are stored as exact numerators and denominators, so a solution that passes through 8/3 is never lost to rounding.

**Deciding what counts as different.** `3 × 8` and `8 × 3` are the same idea, and so are `9 − (4 − 1)` and `9 − 4 + 1`. Each solution is reduced to a standard form that ignores order and unnecessary brackets, and matching forms count as one.

**Scoring rarity.** Each solution gets an estimate of how easy it is to spot. Division, fractions, negative numbers and large steps along the way all make it harder. Solutions are then ranked within the hand and scored 10, 25, 45, 70 or 100. The rarest one is always worth 100.

This is an estimate, not data from real players.

**Dealing the daily game.** The date is the seed for a small random number generator, so everyone gets the same cards without a server. Hands with too few solutions are dealt again.

**Connecting players.** Rooms use WebRTC, so phones talk to each other instead of through a game server. [PeerJS](https://peerjs.com) introduces them, then the host's phone deals the hands and passes everyone's progress around. If a player loses signal, the game tries to reconnect them.

## Built with

Plain HTML, CSS and JavaScript in a single file. There's no framework or build step, and no game server to run. PeerJS is loaded only when someone opens or joins a room. The characters are drawn in SVG and the sounds are generated in the browser.

Streaks, unlocked characters and daily results are saved in your own browser. In a room, your nickname, character and answers go to the other players. Because phones connect directly, players in the same room could also see each other's IP address, so only share codes with people you know.

## Run it locally

```bash
git clone https://github.com/celtadenya/numpkin.git
cd numpkin
```

Then open `index.html` in a browser.

## What's next

- Rarity scores based on real players' answers
- A six-card bonus round

## Credits

Made by [Celta](https://github.com/celtadenya). Inspired by the classic 24 card puzzle and by [Krillion](https://krillion.io), which rewards rare answers in trivia. Numpkin isn't affiliated with Krillion.
