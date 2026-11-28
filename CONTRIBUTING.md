# Contributing

Issues and pull requests are welcome.

## The one rule

**Nothing from Windows goes in the repository.** No CD image and no files
from it (expanded or rebased), no lifted C (`src/gen/`), no catalogs,
symbols or other analysis output (`work/`, apart from the address-only seeds
in `work/seeds*`), no disassembly listings, nothing generated from Windows
2000's binaries. The tool ships; its output is made on each person's machine
from their own copy. `.gitignore` covers the usual paths; check `git status`
before you commit anyway. Screenshots of Windows running are fine.

## Where your code comes from

Write it yourself, from Windows 2000's own behavior, Microsoft's
documentation and pcrecomp. Don't bring in code from GPL or LGPL projects
(Wine, ReactOS, DOSBox) or from other emulators, and don't write code with
them open. Permissively licensed code is fine with its notice kept: add a
`NOTICE` row (path, upstream, version, license) and its license text under
`LICENSES/`.

## Before a pull request

1. Build from a clean lift: `Setup.cmd -Force`, or the README's "Building by
   hand".
2. Run the checks:
   ```
   py -3 tools/interact.py
   sh tools/filebox_check.sh
   ```
   `interact.py` must match the stage 1 builds and the approved goldens for
   your display (without goldens it prints "SKIP: no golden for this
   display"); `filebox_check.sh` must show the guest only its box. A change
   that touches a Control Panel applet also diffs `py -3
   tools/hostsettings.py` before and after: the host's settings must not
   move. A new behavior comes with a state or a check that shows it.
3. A Linux change is checked on Linux too: the same shots, compared with
   `py -3 tools/linuxcmp.py` ([docs/linux.md](docs/linux.md)).
4. A wall you got past goes in `docs/findings.md` (or `docs/linux.md`): what
   it looked like, what it was, what moved it.

## Where a fix belongs

- A bug in the lifter or the runtime (native32's system calls and csrss, the
  win32k layer, the registry and file boxes, ntposix and w32kposix on Linux)
  belongs in [pcrecomp](https://github.com/sp00nznet/pcrecomp), not here.
- A fix to how Windows 2000 is hosted, lifted or set up goes in `src/`,
  `tools/` or `CMakeLists.txt`, with a comment that says what it fixes and
  why.
