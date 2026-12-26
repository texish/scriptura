# Decisions for review

Choices made while building, on the best judgement available, each open to change. Newest last.

| Date | Decision | Why |
|---|---|---|
| 2026-12-24 | Each time the document is typeset, that is done in a thread of its own, which owns the fonts and Cairo's objects and draws the pages; only finished images go to the window | the window never waits, a save while typesetting ends that one, and nothing of Cairo's is shared between threads |
| 2026-12-24 | Scriptura reads the size, time and identity of the files a document used every 100 ms, and a change counts after two equal readings, in place of `fs.watch` | `fs.watch` needs files that exist, and takes its first reading late, so that a save soon after is missed; and a file is not read half written |
| 2026-12-24 | A mistake is told below the page and takes its room from it, never more than half; what does not fit is cut off with `…` | the page stays in sight, not covered |
| 2026-12-24 | An image of a page has at most 40 million pixels, which holds back the largest sizes, and 256 MB of images are kept; pages near the one read are drawn ahead only where they fit in that | a page so large takes 160 MB; turning to the next page and back is then at once |
| 2026-12-24 | The window shows each pixel of a page's image on one of the screen's. Until a page is drawn at a new size its last image stands for it, stretched where all of the page is seen and otherwise as it is, about the same middle; after a save it is the page as it was | text is sharp at every density, and nothing flickers |
| 2026-12-24 | The wheel turns one page a flick: after it has turned a page, or come to the end of one, it turns none until it stops for 150 ms, goes the other way, or speeds up after 250 ms | a trackpad glides on for a second after the fingers have left it |
| 2026-12-25 | The window keeps decoded photographs, up to 256 MB, from one typesetting to the next | decoding a large one takes longer than setting the document; it is known by its contents, so a changed file is decoded anew |
| 2026-12-26 | Scriptura uses only the module `texish` of the engine; its tests also use the engine's boxes and images, to make pages to look at | the engine's own modules may then change without breaking the window |
| 2026-12-26 | It watches the files itself. The engine tells the path of each before it is looked for, and the file's stamp is taken then | a save between the reading of a file and its stamp would be missed |
| 2026-12-26 | It names texish by a commit until there is a release, and then by its version | a clone builds with nothing beside it |
| 2026-12-26 | It has the version number of the texish it uses, and a test holds the two together | one number says which engine a window shows |
| 2026-12-26 | Its command line takes a file, `--paper`, `--help` and `--version`, spelled as texish has them | it writes nothing, so what says how to write has no place |
| 2026-12-26 | Each document that is opened gets a number, a desk and a thread of its own, and what the one before still tells is let go by its number | nothing of one document can reach another, and to change it is to close the one and begin the next |
| 2026-12-26 | Why the dialog could not be shown is told where a mistake is, above it, until the reader does something other than turn the wheel | it is not about the document, so it does not make its title say "error", and does not hide what is wrong with it |
| 2026-12-26 | Command-O is the Mac's and Control-O is for other systems, each only there | they are what every program there has |
