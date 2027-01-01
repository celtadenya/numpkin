# Numpkin

A daily number game where solving the puzzle isn't enough. You score more for solving it in a way most people wouldn't spot.

**[Play Numpkin](https://celtadenya.github.io/numpkin/)** (free, no sign-up, works on phones)

## How to play

You get four numbered pumpkins and a target of 24 or 6.

- Use all four pumpkins, and each one only once.
- Add, subtract, multiply or divide. You can use the same sign more than once.
- No decimals. Every step must be a whole number, so `6 ÷ 3` is fine but `7 ÷ 2` isn't.

For example, with **3, 5, 6, 9** and a target of **24**:

| Solution | Points |
| --- | --- |
| 3 × (5 + 9 − 6) | 10 (common) |
| 3 × (5 + 6) − 9 | 50 (rare) |
| 5 × (9 − 3) − 6 | 100 (super rare) |

You have 75 seconds per hand. Once you find a solution, you can take the points or keep hunting for a rarer one before time runs out. A game is five hands, so a perfect score is 500.

## Ways to play

- **Daily:** five hands a day, the same for everyone.
- **Practice:** as many random games as you like.
- **Play with friends:** start a room and share the four-letter code. Everyone plays the same numbers at once on their own phone. If two players solve a hand the same way, they both get zero.

Finding 100-point solutions unlocks new characters, and playing the daily on consecutive days builds a streak.

## How it works

**Finding every solution.** The game tries every way of combining the four numbers and drops any path where a step isn't a whole number.

**Deciding what counts as different.** `3 × 8` and `8 × 3` are the same idea, and so are `9 − (4 − 1)` and `9 − 4 + 1`. Each solution is reduced to a standard form that ignores order and unnecessary brackets, and matching forms count as one.

**Scoring rarity.** Each solution gets an estimate of how easy it is to spot. Division, negative numbers and large steps along the way all make it harder. Solutions are then ranked within the hand and scored as common (10), rare (50) or super rare (100). The rarest one is always worth 100.

This is an estimate, not data from real players.

**Dealing the daily game.** The date is the seed for a small random number generator, so everyone gets the same numbers without a server. Hands with too few solutions are dealt again.

**Connecting players.** Each phone sends its nickname, character and answers to a public message relay and hears everyone else's. It uses MQTT over secure WebSockets, with a small built-in client. Several relays run side by side, so a room survives one going down. If a player loses signal they reconnect, and if the host leaves, another player takes over.

## Built with

Plain HTML, CSS and JavaScript in a single file. There are no libraries, no framework, no build step and no game server to run. The characters are drawn in SVG and the sounds are generated in the browser.

Streaks, unlocked characters and daily results are saved in your own browser. In a room, your nickname, character and answers pass through public relays that anyone could listen to, so use a nickname, not your full name.

## Run it locally

```bash
git clone https://github.com/celtadenya/numpkin.git
cd numpkin
```

Then open `index.html` in a browser.

## What's next

- Rarity scores based on real players' answers
- A six-pumpkin bonus round

## Credits

Made by [Celta](https://github.com/celtadenya). Inspired by the classic 24 card puzzle and by [Krillion](https://krillion.io), which rewards rare answers in trivia. Numpkin isn't affiliated with Krillion.
