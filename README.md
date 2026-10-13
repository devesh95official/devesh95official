<div align="center">

# Hi, I'm Devesh

I write C++, do a lot of competitive programming, and teach DSA on the side.
Lately I've been building a 2D game engine from scratch.

[Codeforces](https://codeforces.com/profile/devesh95) ·
[CodeChef](https://www.codechef.com/users/devesh95) ·
[LambdaEngine2D](https://github.com/devesh95official/LambdaEngine2D)

</div>

---

## What I'm working on

### [LambdaEngine2D](https://github.com/devesh95official/LambdaEngine2D)

A 2D game engine in C++20 built on raylib. It started as a small engine for pixel-art games and grew
into something I can make almost any 2D game with: platformers, shooters, puzzles, roguelikes.

<p align="center">
  <img src="https://raw.githubusercontent.com/devesh95official/LambdaEngine2D/main/docs/screenshots/platformer.png" width="32%">
  <img src="https://raw.githubusercontent.com/devesh95official/LambdaEngine2D/main/docs/screenshots/shooter.png" width="32%">
  <img src="https://raw.githubusercontent.com/devesh95official/LambdaEngine2D/main/docs/screenshots/roguelike.png" width="32%">
  <img src="https://raw.githubusercontent.com/devesh95official/LambdaEngine2D/main/docs/screenshots/pathar.png" width="32%">
  <img src="https://raw.githubusercontent.com/devesh95official/LambdaEngine2D/main/docs/screenshots/lantern_run.png" width="32%">
  <img src="https://raw.githubusercontent.com/devesh95official/LambdaEngine2D/main/docs/screenshots/tetris.png" width="32%">
</p>

Some things I'm happy with:

- Game state lives in an ECS, and the simulation runs on a fixed tick, so the same input always
  produces the same game. That made replays, undo, bots and save/load much easier to get right.
- The renderer sorts and batches everything itself. 50k sprites draw in about 3.6 ms with at most
  7 draw calls on my M1.
- Physics handles slopes, one-way platforms, ladders, projectiles and triggers. 10k bodies take
  about 1.1 ms per tick.
- Around 1,300 tests, plus 17 example games, from Pong and Tetris up to a puzzle game with
  24 levels and a turn-based roguelike.

---

## Competitive programming

| Platform | Rank | Rating |
|---|---|---|
| [Codeforces](https://codeforces.com/profile/devesh95) | Expert | 1700+ |
| [CodeChef](https://www.codechef.com/users/devesh95) | 5 star | 2100+ |

I'm strongest at graphs and DP, and comfortable with binary search, greedy, number theory, trees,
data structures and constructive problems. In contests I try to get a correct solution down quickly
and only then think about speeding it up.

After a contest I usually write up the problems I struggled with, mostly for myself. Writing down
why an approach works, and not just the code, is what made the patterns stick for me.

My C++ templates, topic notes and a list of practice problems sorted by difficulty are in
[this Drive folder](https://drive.google.com/drive/folders/1uix4RrF0Z4lNu2lsMioxQGTRIY7d4smN?usp=sharing).
Feel free to use them.

---

## Mentoring

I teach DSA to people who are just starting out, preparing for interviews, or stuck below Expert on
Codeforces. The goal is usually the same: get from "I know loops" to "I can solve a Div 2 C".

We go roughly in this order: arrays and basic techniques, then trees, graphs and DP, along with
complexity analysis and how to approach a contest. I prefer teaching the pattern first and then
solving problems with it, and I walk through problems live so you can see how I think, not just the
final answer.

---

## Learning right now

Outside of game dev and contests I'm reading about how backend systems hold up under load:

- **Distributed systems:** replication, consensus, partitioning and what happens when things fail
- **Databases:** B-trees vs LSM-trees, indexes, transactions, write-ahead logs
- **Caching:** eviction policies and keeping caches consistent
- **Load balancing:** L4 vs L7, consistent hashing, health checks
- **APIs:** REST design, idempotency, rate limiting

---

## Tools I use

**Languages:** C++, JavaScript
**Game dev:** raylib, CMake, Ninja
**Everyday:** Git, Linux, macOS, VS Code

---

<div align="center">

Make it work, then make it fast, then make it scale.

[Codeforces](https://codeforces.com/profile/devesh95) ·
[CodeChef](https://www.codechef.com/users/devesh95) ·
[GitHub](https://github.com/devesh95official)

</div>
