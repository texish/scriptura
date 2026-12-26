# Scriptura

A window for documents written for [texish](https://github.com/texish/texish), the typesetting engine: the pages are on
the screen, and follow the file as you save it.

**Scriptura is young.** It shows documents and does not edit them, and neither it nor the engine has been released yet, so
it is built from source.

    scriptura paper.texish

opens a window on the document and writes nothing. It is typeset again whenever it, or any file it reads, is saved, and
keeps your place. A mistake in it is told below the page and on standard error, and the pages stay as they last were until
it is mended. Warnings are on standard error alone.

`scriptura` without a file opens a window with a button to open a document. In any window, the button **Open…**, or
Command-O on a Mac and Control-O elsewhere, asks for another document, which takes the place of the one that is shown.

The page is drawn at the density of the screen and follows the window's size. The wheel or a trackpad goes over a page
larger than the window and turns it at its end, and a tap on a link within the document goes to its place. The arrow keys
turn the pages, `p` fits the page to the window and `w` its width, `+` and `-` change its size, and `q` closes the window.
`scriptura --help` lists the rest.

## Building

Besides [Avin](https://github.com/avin-lang/avin), the build needs the `sysl` command, a C compiler, `pkg-config`, and the
Cairo, FreeType, Oniguruma and SDL 3 libraries. On macOS:

    brew install pkgconf cairo freetype oniguruma sdl3

On Debian they are `libcairo2-dev`, `libfreetype-dev`, `libonig-dev` and `libsdl3-dev`. Then

    avin build -O2

writes the program to `.avin/bin/scriptura`, and `avin test` runs the tests, which open no window on the screen.

## Fonts and packages

Scriptura has none of its own. It uses those of the texish that is installed, and looks for them as texish does: in the
directory that `TEXISHHOME` names, then beside its own program, then beside the `texish` on the `PATH`. With a checkout of
texish, name that:

    TEXISHHOME=../texish .avin/bin/scriptura paper.texish

## Working on the engine as well

`avin.hocon` names texish by a commit. To build with a checkout beside this one instead, change the entry while you work,
and do not commit the change:

    texish { path = "../texish" }

Choices made on the way are in [docs/decisions.md](docs/decisions.md).
