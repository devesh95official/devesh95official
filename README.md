# Devesh Singh

I'm a C++ developer. I find and fix bugs in open-source simulators and libraries, and I compete on CodeChef (5-star) and Codeforces (Specialist).

[LinkedIn](https://www.linkedin.com/in/devesh95official/) · [CodeChef](https://www.codechef.com/users/devesh95) · [Codeforces](https://codeforces.com/profile/desparado) · [Merged pull requests](https://github.com/search?q=author%3Adevesh95official+is%3Apr+is%3Amerged+-user%3Adevesh95official&type=pullrequests&s=created&o=desc)

## Open source

I like bugs you can pin down by checking a program against its spec or against another tool. These are all merged.

**[Spike](https://github.com/riscv-software-src/riscv-isa-sim)**, the RISC-V simulator

- [#2707](https://github.com/riscv-software-src/riscv-isa-sim/pull/2707): I ran the pseudocode from the draft packed-SIMD spec against Spike on about 1.5 million inputs and found five instructions whose results didn't match. Four needed updating after the spec changed how large right shifts work, and one skipped a saturation step.
- [#2704](https://github.com/riscv-software-src/riscv-isa-sim/pull/2704): I compared Spike's disassembler with LLVM's and found instructions printing the wrong immediate, some off by 1 and some off by 32.

**[gem5](https://github.com/gem5/gem5)**, the computer architecture simulator

- [#3872](https://github.com/gem5/gem5/pull/3872): RISC-V programs built with Google Benchmark stopped with a fatal error because one system call wasn't handled.
- [#3965](https://github.com/gem5/gem5/pull/3965): `csrrwi a0, fflags, 3` was printed as `csrrwi a0, fflags3`. The fix moves one comma, and I checked it against LLVM on 1,152 instruction encodings.

**[mlpack](https://github.com/mlpack/mlpack)**, the C++ machine learning library

- [#4296](https://github.com/mlpack/mlpack/pull/4296): an integer division made an adjusted R² of 0.85 come out as 0.90. The old test used a perfect fit, so it never noticed.

I've also had Java changes merged in [Jenkins](https://github.com/jenkinsci/gravatar-plugin/pull/242) and [Apache Maven](https://github.com/apache/maven-enforcer/pull/1097).

## Competitive programming

- **[CodeChef](https://www.codechef.com/users/devesh95):** 5-star, peak rating 2134. I got there by placing 44th in Division 1 of Starters 191.
- **[Codeforces](https://codeforces.com/profile/desparado):** Specialist, peak rating 1582, with more than 80 rated contests. Best finish: 373rd in Round 1037 (Div. 3).

I also teach data structures and algorithms in C++ at Mirai School of Technology. The [course code and handbook](https://github.com/devesh95official/MSOT_DSA301_2026) are public.

## LambdaEngine2D

[LambdaEngine2D](https://github.com/devesh95official/LambdaEngine2D) is a C++20 engine I wrote for pixel-art games, with 17 example games.

- With the same build, seed and input, a game always ends in the same state. You can record a playthrough and replay it as a test.
- Every example game can play itself without opening a window and print a hash of its final state.
- Once a game is running, updates and frames don't allocate memory, and the tests check that.

<p>
  <a href="https://github.com/devesh95official/LambdaEngine2D/tree/main/examples/games/03_lantern_run"><img src="https://raw.githubusercontent.com/devesh95official/LambdaEngine2D/main/docs/screenshots/lantern_run.png" width="32%" alt="Lantern Run, a top-down chase through a forest"></a>
  <a href="https://github.com/devesh95official/LambdaEngine2D/tree/main/examples/games/04_shooter"><img src="https://raw.githubusercontent.com/devesh95official/LambdaEngine2D/main/docs/screenshots/shooter.png" width="32%" alt="Shooter, an arena survival game"></a>
  <a href="https://github.com/devesh95official/LambdaEngine2D/tree/main/examples/games/01_pathar"><img src="https://raw.githubusercontent.com/devesh95official/LambdaEngine2D/main/docs/screenshots/pathar.png" width="32%" alt="Pathar, a grid puzzle about pushing stones"></a>
</p>
