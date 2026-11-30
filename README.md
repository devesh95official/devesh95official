<div align="center">

# Hi, I'm Devesh

I write C++, do a lot of competitive programming, and teach DSA on the side.
Lately I've been building a 2D game engine from scratch and contributing to open source,
mostly CNCF, Apache Maven and Jenkins projects.

[Codeforces](https://codeforces.com/profile/devesh95) ·
[CodeChef](https://www.codechef.com/users/devesh95) ·
[LambdaEngine2D](https://github.com/devesh95official/LambdaEngine2D) ·
[My pull requests](https://github.com/search?q=author%3Adevesh95official+is%3Apr+is%3Apublic&type=pullrequests&s=created&o=desc)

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

## Open source

I've been contributing to cloud-native and Java build tooling projects, with the aim of applying
to LFX Mentorship and GSoC. So far it's small, focused fixes: bugs, flaky tests, moving off
deprecated APIs, and docs that had drifted from the code.

**Kubernetes and CNCF**

- [kcp](https://github.com/kcp-dev/kcp/pull/4582): wait for API readiness in the garbage collector e2e test
- [Crossplane docs](https://github.com/crossplane/docs/pull/1175): document categories in XRD names and claimNames
- [function-sequencer](https://github.com/crossplane-contrib/function-sequencer/pull/229): skip Usages for observed resources without a name
- [Dapr docs](https://github.com/dapr/docs/pull/5515): remove an empty resiliency page and fix the link to it
- [Notary Project tspclient-go](https://github.com/notaryproject/tspclient-go/pull/48): make `TestVerify` check tokens at a fixed time
- [Metal3 CAPM3](https://github.com/metal3-io/cluster-api-provider-metal3/pull/3921): keep non-Go-module bumps in the release notes
- [Konveyor tackle2-ui](https://github.com/konveyor/tackle2-ui/pull/3748): fix the capitalization of the generator saved toast
- [Open Cluster Management docs](https://github.com/open-cluster-management-io/open-cluster-management-io.github.io/pull/585): use the right feature-gate key in the ClusterProfile guide
- [Prometheus textfile collector scripts](https://github.com/prometheus-community/node-exporter-textfile-collector-scripts/pull/284): strip trailing commas from numeric values in `md_info_detail.sh`

**Apache Maven**

- [maven-enforcer](https://github.com/apache/maven-enforcer/pull/1097): read report plugins from the model in `RequireSameVersions`
- [maven-dependency-tree](https://github.com/apache/maven-dependency-tree/pull/170): use `getRemoteProjectRepositories()` in the collector builder
- [maven-resolver-ant-tasks](https://github.com/apache/maven-resolver-ant-tasks/pull/220): replace the deprecated `ModelSource` with `ModelSource2`

**Jenkins**

- [lockable-resources-plugin](https://github.com/jenkinsci/lockable-resources-plugin/pull/1146): show resource names instead of raw editor keys
- [gravatar-plugin](https://github.com/jenkinsci/gravatar-plugin/pull/242): replace the gravatar4java dependency with a small built-in URL builder

[All my pull requests →](https://github.com/search?q=author%3Adevesh95official+is%3Apr+is%3Apublic&type=pullrequests&s=created&o=desc)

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

**Languages:** C++, Go, Java, JavaScript
**Game dev:** raylib, CMake, Ninja
**Open source:** Kubernetes, Maven, Jenkins, GitHub Actions
**Everyday:** Git, Linux, macOS, VS Code

---

<div align="center">

Make it work, then make it fast, then make it scale.

[Codeforces](https://codeforces.com/profile/devesh95) ·
[CodeChef](https://www.codechef.com/users/devesh95) ·
[Pull requests](https://github.com/search?q=author%3Adevesh95official+is%3Apr+is%3Apublic&type=pullrequests&s=created&o=desc)

</div>
