# VIR · INVICTVS

**the unconquered.** ex libris Brandon LaRocque.

programmer. curator. former chef. i spent nearly twenty years in kitchens and mining camps. i read *The C Programming Language* at night between shifts. now i study computer engineering and build tools for the collections i keep.

most of it runs on linux. i like plain files, local databases, and tools that leave your collection alone until you tell them otherwise.

[full portfolio](https://virinvictus.github.io/) · [the annals](https://virinvictus.github.io/patchnotes/)

## selected work

Six entry points into the portfolio, chosen for the engineering problems they address:

| Project | What to look at |
| --- | --- |
| [CalibreQuarry](https://github.com/VirInvictus/CalibreQuarry) | Library-scale data auditing with read-only defaults, on the shared cquarry ecosystem. |
| [bindery-cli](https://github.com/VirInvictus/bindery-cli) | EPUB repair, validation before replacement, and upstream interoperability. |
| [OpenDS](https://github.com/VirInvictus/opends) | Bytecode disassembly, binary formats, and reverse-engineering research. |
| [Framework](https://github.com/VirInvictus/Framework) | Native C document viewer built on MuPDF, DjVuLibre, and WebKitGTK. |
| [Conservatory](https://github.com/VirInvictus/Conservatory) | Rust desktop audio, persistent library state, and playback integration. |
| [dragon-agents](https://github.com/VirInvictus/dragon-agents) | Agent routing, bounded write permissions, and release review workflows. |

## calibre ecosystem

- **[CalibreQuarry](https://github.com/VirInvictus/CalibreQuarry)** audits large Calibre libraries from the terminal. [cquarry](https://github.com/VirInvictus/cquarry) is the Python database and search library underneath it. Reads are the default; writes are opt-in. [cquarry-plugins](https://github.com/VirInvictus/cquarry-plugins) adds tools for ISBNs, duplicates, and metadata cleanup.
- **[bindery-cli](https://github.com/VirInvictus/bindery-cli)** repairs EPUBs. By default, EPUBCheck validates the result before the tool replaces a file. A [7,764-book comparison with epubveri](https://github.com/veripublica/epubveri/issues/153#issuecomment-7398162685) led to upstream fixes and 33 new test books.
- **[Carrel](https://github.com/VirInvictus/Carrel)** is my single-user reading room for Calibre. The implementation lives in [Carrel-calibre-web](https://github.com/VirInvictus/Carrel-calibre-web).

## mac ideas, native on linux

- **[Quire](https://github.com/VirInvictus/Quire)** puts Soulver-style calculations in a plain-text notepad.
- **[Viaduct](https://github.com/VirInvictus/Viaduct)** ports NetNewsWire's feed engine to Linux. Its article themes work unchanged.
- **[Atrium](https://github.com/VirInvictus/Atrium)** starts with the short lists I liked in Things 3 and lets me switch to an OmniFocus-style view for forecast, review, and projects.
- **[Docket](https://github.com/VirInvictus/Docket)** edits TaskPaper 3 files. Fold or filter the outline without giving up plain text.
- **[Commonplace](https://github.com/VirInvictus/Commonplace)** follows Notational Velocity, nvALT, and nvUltra. The search field finds a note or becomes its title when there isn't a match.

## koreader ecosystem

**[Colophon](https://github.com/VirInvictus/Colophon)** charts reading habits from a copy of KOReader's stats database. [saforums.koplugin](https://github.com/VirInvictus/saforums.koplugin) lets me read Something Awful on e-ink and jump back to the first unread post.

I also made a [Kobo-style sleep banner](https://github.com/VirInvictus/2-kobo-style-sleepscreen-banner-prettified), a [timezone patch](https://github.com/VirInvictus/1-timezone), and [Dead Reckoning](https://github.com/VirInvictus/dead-reckoning-bookend-preset), a Bookends preset for reading pace and chapter ETA.

## other cli tools

[lattice-music](https://github.com/VirInvictus/lattice-music) checks what's actually on disk in a music collection. [raindrop-cli](https://github.com/VirInvictus/raindrop-cli) manages Raindrop.io bookmarks with Python's standard library.

## reverse engineering

**[opends](https://github.com/VirInvictus/opends)** is my toolkit for SSI's *Dark Sun* games. It includes a bytecode disassembler, save and asset tools, and patches for the original games.

## agent systems

**[dragon-agents](https://github.com/VirInvictus/dragon-agents)** is the staff I built for my coding harness. The ZCode and Codex editions have their own rosters and routing. I use them to map repos, review releases, and check claims. Most roles only read; the roles that write have a defined set of files they can touch.

---

[mastodon](https://mastodon.social/@Bdkl) · [linkedin](https://www.linkedin.com/in/bdkl/) · [last.fm](https://www.last.fm/user/bdkl__)

### support

if any of this is useful to you and you'd like to chip in:

- github sponsors · [github.com/sponsors/VirInvictus](https://github.com/sponsors/VirInvictus)
- liberapay · [liberapay.com/bdkl](https://liberapay.com/bdkl/)
- bitcoin
  ```
  bc1qkge6zr45tzqfwfmvma2ylumt6mg7wlwmhr05yv
  ```
