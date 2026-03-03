Problem Statement
  Part 1 (ls.c): Change ls so when you run it with no options, it defaults to long format output (same as ls -l).
  Part 2 (whoami.c): Change whoami so it prints You are: <username> instead of only the username.

Describe the Solution
   ls.c: I updated the default format logic so when the program is run as ls, it uses long_format automatically.
  whoami.c: I changed the final output line to print You are: %s with the effective username.

Pros:

Only a few lines changed, so it’s easy to review and low risk.

The behavior matches what the assignment asked for.

Cons:

These are coreutils source files, so rebuilding the actual binaries usually requires the full coreutils build environment/scripts

  
