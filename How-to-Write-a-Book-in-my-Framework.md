# Making a book

A book is a plain text file plus a few lines in `description.ext`. The reader in
`gls_props` knows nothing about any particular book, so you never touch the addon.

---

## The short version

**1.** Put a text file in your mission folder, say `docs/target_study.txt`:

```
@title Target Study - Y-05
@subtitle AO YARI
@author S-2, CCC
@date 17 DEC 67

## THE GROUND

Mangrove and nipa palm over tidal mud, cut by narrow canals.

| High water: sampan navigable to the interior.
| Low water: bare mud, sampans stranded.
```

**2.** Declare it in `description.ext`:

```cpp
class gls_books
{
    class y05_study
    {
        title  = "Target Study - Y-05";
        author = "S-2, CCC";
        date   = "17 DEC 67";
        style  = "gls_bookstyle_typed";
        source = "docs\target_study.txt";
    };
};
```

**3.** Put it in someone's hands. Either place a **Document** prop from
*Glass Assets > Documents & Books* and type `y05_study` in its *Document (custom)*
field, or bind a blank document item in `initServer.sqf`:

```sqf
["gls_doc_dossier", "y05_study"] call GLS_fnc_bookBind;
```

Then give a player `gls_doc_dossier` like any other item. He reads it from
ACE self-interaction > Equipment > Read, and it is titled with the book's title,
not the item's name.

That is the whole thing.

---

## A complete example

This uses every piece of markup there is. Save it as `docs/example.txt`.

```
@title Captured Notebook
@subtitle Recovered at Y-05
@author Unknown
@date Translated 19 DEC 67

| TRANSLATION, PARTIAL
| Pages 1 to 6 water damaged and not recoverable.

The following is a working translation. Marginal notes in a second hand are
reproduced where legible.

# PART ONE - THE DAILY ENTRIES

## 14 NOVEMBER

Moved three boats before first light. The tide was wrong and we lost an hour
waiting at the mouth.

> Marginal note, second hand: tell the section leader the tide tables are two days out of date and nobody will correct them.

Rice for eleven days. The medical man has gone to the other camp and has not
come back.

## 21 NOVEMBER

Aircraft over the channel twice. We did not move.

- Two boats to the north landing
- One boat held back for repair
- The new men were told not to cut wood near the water

---

# PART TWO - THE LIST

The last page is a column of figures in a different hand.

[[img:images\intel\notebook_page.jpg|520x300]]

| 7.62 - 40 boxes
| Grenades - 12
| Medical - 2 bundles

# THINGS TO WRITE DOWN

[[field:Recovered by]]
[[field:Grid]]
[[field:Date and time]]
[[field:Passed to]]
```

---

## Markup

One block per line. Blank lines are ignored. **A paragraph is one long line in the
file, however long it is** — do not hard-wrap it, the reader does the wrapping. Two
wrapped lines become two separate blocks with a gap between them.

| Markup | What it is |
|---|---|
| `@title` `@subtitle` `@author` `@date` `@style` `@cover` | front matter, used when `description.ext` doesn't override it |
| `# text` | part. Always starts a new spread |
| `## text` | section |
| `### text` | sub-heading |
| plain text | body paragraph |
| `\| text` | tight line — a list line with no paragraph gap after it |
| `- text` | bullet |
| `> text` | indented block, for quotations, stories, marginal notes |
| `~ N text` | verse: a small number N in faint ink, then the text, no paragraph gap. `{r}...{/r}` inside it prints those words in the style's red ink (red-letter Bibles) |
| `[[img:path\|WxH]]` | image, centered, in its own colors. Mission-relative path, `.jpg` or `.paa`. H sets the height (H / 22 text lines: 300 is about 40 % of a page); the width follows the picture's own shape, W is kept for older files |
| `[[field:Label]]` | a line the reader can write on and keep. Labels over 26 characters put the line on its own row under the label, full width |
| `[[box:Label\|N]]` | a large box the reader can write in, N rows tall, full width; Enter starts a new line. The label is optional: `[[box:\|12]]`. About 13 rows fit under a section heading on one page |
| `---` | page break |

Arma structured text tags pass straight through, so `<t color='#aa0000'>` works
if you want it. Everything else is plain text.

**One thing that will bite you.** Don't put a bare `<` or `>` inside body text —
structured text reads them as tags. (Long `[[field:` labels used to run under the
writable line; since November 2026 the reader moves the line under a label over 26
characters.)

**Covers.** `cover` (in `description.ext`, the addon's `gls_books` class or `@cover`) is
the picture on the first page and on a placed book prop. Draw it at the page's shape
(0.74 wide to 1 tall) and save it stretched to a square power-of-two texture
(1024 x 1024): the reader stretches it back over the page. Without one the first
page is blank.

---

## Getting a book to a player

**On a prop.** Place any Document prop and set *Document (custom)* to the book id.
Each prop carries its own book, so a desk can hold six different folders. If the
book has a `cover`, the prop wears it.

**As a carried item.** An Arma inventory item is only a classname and cannot carry
per-item data, so a book your mission invented cannot be an item of its own. Bind
it to one of the blank slots instead:

| Class | Looks like |
|---|---|
| `gls_doc_sheet` | loose typed sheet |
| `gls_doc_notebook` | pocket notebook |
| `gls_doc_letter` | folded letter |
| `gls_doc_manual` | stitched booklet |
| `gls_doc_dossier` | paper folder |

```sqf
["gls_doc_notebook", "example"] call GLS_fnc_bookBind;
```

One book per slot per mission. Five slots, so five mission-made documents can be
carried at once. Pass `""` as the book to clear a slot.

**Built at runtime**, if the text is generated in-mission:

```sqf
["debrief", _text, [["title", "AAR - Operation Tenderfoot"], ["date", "20 DEC 67"]]] call GLS_fnc_bookRegister;
```

---

## Inline instead of a file

For anything short, skip the text file:

```cpp
class gls_books
{
    class note_on_door
    {
        title = "Note";
        text  = "Gone to the other camp. Back before dark. Do not touch the radio.";
    };
};
```

---

## Styles

One ships: `gls_bookstyle_typed`, which is carbon ribbon on cheap stock. It is the
default and you can leave `style` out entirely.

A style is a config block in `cfgBooks.hpp` — paper texture, fonts, ink colors,
text size, page-turn sounds. Adding one means editing the addon, so ask if you
want a second look (a hand-written letter, an enemy document, a modern printout).

---

## What the reader does

Arrow keys, PgUp/PgDn, Space, Backspace, mouse wheel, or clicking the outer edge
of either page turns pages. Home and End jump to the cover and the last page.
**T** opens the contents, built from your `#` and `##` headings and clickable.
**Esc** closes. Nothing is bound to W, A, S or D.

Each page has a pencil line in its footer, and `[[field:]]` lines and `[[box:]]` boxes are writable.
Both are saved to the player's own profile: they survive a mission restart, follow
him between missions, and nobody else sees them. The book also reopens on the page
he left it on.

Every measurement in the layout is a fraction of screen height, and the text size
is fixed in the same units, so the text wraps on the same words for everyone
regardless of resolution, aspect ratio or Interface Size. Page 37 is page 37 on
every player's screen, which means "turn to section 31" puts the whole team in the
same place.

The reader is entirely client-side. No server traffic, nothing to desync, and two
players can read the same book at once. The only networked part is which document
a placed prop holds, which the server sends out once a frame after postInit as a
JIP event.
