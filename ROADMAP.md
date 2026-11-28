# Roadmap

Windows 2000 is done on both hosts ([docs/findings.md](docs/findings.md),
Status). What is left are its known gaps and more hosts.

## Next
- **Real arm64 hardware.** A Raspberry Pi 4 (4 KB pages, 39-bit address
  space) runs the arm64 build as made here; a Pi 5 or Asahi Linux (16 KB
  pages) exercises `host_protect`, untested so far ([docs/a64.md](docs/a64.md)).
- **The other accessories on x86-64 and arm64** (calc, notepad, sol,
  freecell, mspaint, wordpad): no code differs, only builds and shots to
  compare.
- **The Windows host's gaps**: ole32's DllMain runs twice, charmap lists the
  host's fonts, trackbar backgrounds in Mouse and Keyboard, Clipboard
  (NetDDE), console windows.
- **The Linux host's gaps**: a child's caption does not gray while the shell
  has the foreground, named kernel objects are per process, DIB sections
  write back on GdiFlush only, one clip rectangle per DC, no sound.

## Later
- **Speed.** The lifted C is built `-O0`; on 64-bit hosts the guest address
  is a constant add, so `-O1` on the lifted C is worth measuring.
- **macOS** on Apple silicon: the host-layer table in docs/a64.md, then
  XQuartz first light.
- **Android**: an NDK build and an SDL or ANativeWindow front end.

## Out of scope
- Shipping Windows 2000's files, or anything generated from them (lifted C,
  disassembly, catalogs, symbol maps): you build from your own CD. The
  address-only seeds in `work/seeds*` are the one exception, kept so a relift
  reproduces.
