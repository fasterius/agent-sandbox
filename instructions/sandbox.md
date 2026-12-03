# Sandbox environment

You run in a Docker container (the agent sandbox) as the unprivileged user
`dev`. If something fails because of the sandbox, say so clearly instead of
trying workarounds that would also fail.

- The working directory is the project, mounted at its host path; changes
  persist on the host.
- `/home/dev` persists between sessions, but each project has its own.
- Everything else is lost when the container exits.
- There's no `sudo`: install software into the project or home directory, _e.g._
  with Pixi.
- Tools include git, `rg`, fd, curl, wget, Pixi, `gcc` and `make`.
- `git push` fails (no credentials), and `.git/config` and the hooks directory
  are read-only, so _e.g._ `git config`, `git remote add` and setting an
  upstream fail; ask the user to make such changes instead. Staging, committing,
  branching and merging work.
- The container is `@ARCH@` (Conda platform `@PLATFORM@`); the sandbox can also
  run as `@OTHER_ARCH@`.
