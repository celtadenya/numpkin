# Numpkin

A daily number game where solving the puzzle isn't enough. You score more for solving it in a way most people wouldn't spot.

**[Play Numpkin](https://celtadenya.github.io/numpkin/)** (free, no sign-up, works on phones)

![Visitor count](https://numpkin.goatcounter.com/counter//numpkin.svg)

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

- **Solver:** the game finds every valid solution to each hand, and treats `3 × 8` and `8 × 3` as the same one.
- **Rarity:** each solution is ranked by an estimate of how hard it is to spot. This isn't based on real players' answers yet.
- **Daily game:** everyone gets the same numbers each day without needing a server.
- **Rooms:** players connect in real time through public message relays. Rooms cope with lost signal, a relay going down, or the host leaving.

## Built with

Plain HTML, CSS and JavaScript in a single file, with no framework or build step. The characters are drawn in SVG and the sounds are generated in the browser.

## Privacy

- Streaks, unlocked characters and daily results stay in your own browser.
- Visits and games started are counted with [GoatCounter](https://www.goatcounter.com), which doesn't use cookies.
- In a room, your nickname, character and answers pass through public relays that anyone could listen to, so use a nickname, not your full name.

## What's next

- Rarity scores based on real players' answers
- A six-pumpkin bonus round

## Credits

Made by [Celta](https://github.com/celtadenya). Inspired by the classic 24 card puzzle and by [Krillion](https://krillion.io), which rewards rare answers in trivia. Numpkin isn't affiliated with Krillion.

## Copyright

© 2027 Celta. All rights reserved. You're welcome to play the game and read the code, but please don't copy, republish or sell it.
