# Module 6 — Modified ls and whoami

## 1. Problem Statement

This assignment modifies two GNU coreutils-derived programs in this repository:

- Part 1: `ls.c` — change the default behavior so running the `ls` program with
  no options prints long-format output (equivalent to `ls -l`). Keep `dir`
  and `vdir` behavior unchanged.

- Part 2: `whoami.c` — change the program to print the string `You are: <user>`
  where `<user>` is the effective username.

## 2. Describe the Solution

Changes made:

- `ls.c`:
  - Updated the format selection logic so that when no explicit format is
    requested, the program checks the invocation basename (the program name).
    If invoked as `ls`, the default format becomes `long_format` (equivalent to
    `ls -l`). If invoked as `dir` or `vdir`, existing defaults are preserved.
  - This is a minimal, localized change to the single expression that chooses
    `format` and avoids larger refactors.

- `whoami.c`:
  - Modified output to print `You are: <username>\n` instead of only the
    username.
  - Added small compatibility stubs to allow `whoami.c` to be built and run
    standalone for local testing (note: these are not intended to replace the
    real gnulib/coreutils runtime): `config.h`, `system.h`, `long-options.h`,
    `quote.h`, and `compat.c`.
  - A small `Makefile` was added to compile a simple `whoami` binary.

Why this approach?
- Minimal invasive edits: the `ls.c` change is a one-block change that keeps
  the rest of the GNU `ls` behavior intact and is easy to review.
- `whoami` stubs enable local testing without pulling the entire gnulib/runtime.

## 3. Pros and Cons of the solution

Pros:
- Small, focused changes reduce risk and are easy to review and revert if
  necessary.
- Keeps `dir` and `vdir` behavior unchanged (assignment requested only `ls`).
- Provides a quick local test harness for `whoami` so the student can validate
  the output.

Cons / Limitations:
- The repository is a fragment of coreutils and lacks `configure`, `Makefile`s,
  and many gnulib headers. The provided compatibility stubs are minimal and
  not a full replacement for the real runtime.
- `ls.c` still cannot be built locally without pulling in the rest of
  gnulib/coreutils dependencies; only the source change was applied.

## How to build and test locally (macOS)

1. Open a terminal and change to the project root:
```bash
cd "/Users/subanmohamud/Desktop/module 6 3101"
```

2. Build the simple `whoami` test binary (stubs + Makefile are provided):
```bash
make
```

3. Run the built `whoami`:
```bash
./whoami
# Expected output: You are: <your-username>
```

Notes about `ls`:
- `ls.c` was edited to change the default output format when invoked as `ls`.
- Building a usable `ls` binary from this file requires the full coreutils
  build environment (gnulib modules, autotools-generated headers like
  `config.h` from the configure script, and many support headers). This repo
  intentionally contains only the source fragments.

## Screenshots and submission

- To capture screenshots for your assignment submission, run the modified
  programs as shown above and take screenshots of the terminal output.
- Include the screenshot(s) and link this GitHub repository (or the module
  folder inside it) in your submission.

## Repro steps to validate assignment

1. Clone this repo to your local machine.
2. Follow build steps (above) to compile `whoami` and run it to verify
   `You are: <username>`.
3. For `ls`, the change is a source edit; if you have a full coreutils tree you
   can replace the `ls.c` in the proper build tree and build coreutils per the
   upstream instructions to validate the default `ls` output is in long format.

## Next steps / optional improvements

- Add CI that fetches gnulib/coreutils and attempts a full build to verify
  `ls.c` compiles; alternatively add a targeted stub set to let `ls.c` build
  locally (larger effort).
- Add a short unit test script that runs `./whoami` and asserts the output
  contains `You are:`.

---

If you want, I can:
- Add the test script that asserts `whoami` output.
- Attempt to stub the minimal headers so `ls.c` can be compiled locally (this
  requires many more stubs and is more work).