# GML: Grid Markup Language

Version 1.16

GML describes a user interface in a few lines of plain text. You say what each element is and which
side of another element it goes on. The parser measures everything and works out the exact cells.

It is made for people and LLMs to read and write, and follows three principles:

1. **Deterministic.** The same file, data and settings always give the same layout.
2. **One step of reasoning.** `n` means above, `s:b1` means below `b1`. No sizes, math or code.
3. **Short and readable.** One element per line, no closing tags, quotes only when needed.

```gml
@gml 1
@db library
tb1 c $books[finished=2026-10]{title,author}
t1 n ## Books · October 2026
b1 s Show covers
b2 s Export
i1 s:b1 Search these books…
```

This is a table in the center, a title above it, two buttons side by side below it, and an input
below the first button.

**Contents:** [Elements](#elements) · [Positions](#positions) · [Element types](#element-types) ·
[Database references](#database-references) · [Text](#text) · [Patches](#patches) ·
[File structure](#file-structure) · [Focus, selection and hover](#focus-selection-and-hover) ·
[Layout rules](#layout-rules) · [Compatibility](#compatibility)

## Elements

An element is one line: `<id> <position> <content>`, separated by single spaces.

```gml
t1 c The quick brown fox
  jumped over the lazy dog.
b1 s Next
```

- **id**: a type prefix and a number (`t1`, `b2`, `tb1`). Each id is unique in the file.
- **position**: where the element goes.
- **content**: the rest of the line. It continues on the lines below that start with two spaces.

## Positions

| Position | Meaning |
| --- | --- |
| `c` | The center. One element per file |
| `n` `s` `e` `w` | Above, below, right or left of the center element |
| `ne` `nw` `se` `sw` | The corners |
| `s:b1` | Below `b1`. Any direction works with any element |
| `@12,-3` | Centered on an exact cell. `0,0` is the center, x grows right, y grows down |

Elements with the same position line up in file order: `n`, `s` and the corners make a row, `e` and
`w` make a column.

```gml
t1 c Main
b1 s Left
b2 s Right
t2 e:t1 Beside the main text
t3 @20,-10 Far away
```

## Element types

| Prefix | Type | Content |
| --- | --- | --- |
| `t` | Text | Text with markdown |
| `b` | Button | A label |
| `i` | Input | A placeholder |
| `tb` | Table | A reference, or rows |
| `ol` `ul` | Numbered or bulleted list | An optional title, then a reference or items |
| `im` | Image | A reference to records with pictures |
| `dg` | Diagram | Mermaid text |
| `cl` | Cloud of cards | A reference, or items |
| `x` | Plug-in element | A plug-in's type, references and options |

A *reference* starts with `$` and fills the element from a database. See
[Database references](#database-references).

**Tables.** The first row is the header.

```gml
tb1 c $books{title,author}
tb2 s
  |Part|Qty
  |Servo|4
  |Battery|1
```

**Lists.** Four spaces make a nested item. Text on the list's own line is its title, not an item.

```gml
ul1 c Shopping
  Fruit
    Apples
  Bread
ol1 e Longest books $books[sort=-pages;n=5]{title}
```

**Images.** One record shows one picture. Anything else shows a gallery of thumbnails. A video shows
a still frame.

```gml
im1 c $media#4
im2 s $media~"cat"[n=12]
```

**Diagrams.** Supported Mermaid types: `flowchart` (or `graph`), `sequenceDiagram`, `classDiagram`,
`stateDiagram`, `erDiagram`, `mindmap` and `pie`. Frontmatter and `%%{init}%%` are errors. A single
value can go anywhere in the text. In a `pie` or `mindmap`, a line that is only a reference adds one
slice or node per record.

```gml
dg1 c flowchart LR
  A[Order placed] --> B{In stock?}
  B -->|yes| C[Ship it]
  B -->|no| D[Back-order]
dg2 s pie
  $books{genre,count}
```

**Clouds.** Items as cards spread around the middle, with no nesting and no title.

```gml
cl1 c
  Ideas
  Errands
  Someday
```

**Plug-in elements.** The type is `plugin.element`, or just the plug-in's name if both are the same.
Then come references and `key=value` options, in any order. Indented lines are passed on as text.

```gml
x1 c map $places{name,address} zoom=12
x2 s todoist.board $tasks[done=no]{title,section} label="This week"
```

**Nesting** (use sparingly). An element without a position can sit inside text, in square brackets.

```gml
t1 c Delete this? [b1 Yes] [b2 No]
```

## Database references

A reference is `$collection[filter]{fields}`. The filter and the fields are optional. `@db` names the
database.

```gml
@db library
t1 c Last read: **$books#17.title**
tb1 s $books[genre=crime,horror;sort=-finished;n=20]{title,finished}
```

| Write | To get |
| --- | --- |
| `$books` | Every record, all fields |
| `$books{title,author}` | Only these fields, in this order |
| `$books[genre=crime]` | Matching records |
| `$books[sort=-finished;n=20]` | The newest 20. `-` means descending |
| `$books#17` or `$books#4,9,17` | Records by number |
| `$books#17.title` | One value, usable inside text |
| `$media~"birthday 2025"` | The closest matches by meaning |

**Filters** use `=`, `!=`, `<`, `>` and `~` (contains). `;` means and, a comma means any of these.
Quote values with spaces: `$books[author~"Le Guin"]`. Write a plain dollar sign as `\$`.

**Dates** are `2026`, `2026-10` or `2026-10-05`, and a partial date means the whole period. These words
work too: `today`, `yesterday`, `tomorrow`, and `this-` or `last-` with `week`, `month` or `year`.
Weeks start on Monday.

**Totals** go in the fields: `count`, `sum(f)`, `avg(f)`, `min(f)` and `max(f)`. Plain fields beside
them make groups, and so do `year(f)` and `month(f)`.

```gml
t1 c You finished **$books[finished=this-year]{count}** books this year.
tb1 s $books{genre,count,avg(pages)}
tb2 e $books[finished=2026]{month(finished),count}
```

**Lists and links.** In a list, the first field is the item and the others are smaller lines under it.
If records have a web address field, each row or item links to it, and the address isn't shown as a
column.

```gml
ol1 c $news[sort=rank;n=5]{title,summary}
```

## Text

| Format | Write |
| --- | --- |
| Heading | `#`, `##` or `###` at the start of a line |
| Bold, italic | `**bold**`, `*italic*` |
| Strikethrough | `~~text~~` |
| Code | `` `code` `` |
| Link | `[text](https://example.com)` |
| Link to a saved view | `[text](#view-name)` |

Each indented line is a line break. Other markdown is shown as plain text.

```gml
t1 c ## Welcome
  This is **bold** and this is a [link](https://example.com).
b1 s [Pricing](#pricing)
```

## Patches

To change a view, write only the lines that change.

| Line | Effect |
| --- | --- |
| `b1 s Saved` | Replaces `b1`, or adds it if it is new |
| `-b2` | Removes `b2` |
| `@title Books` | Sets metadata |
| `-FOCUS` | Clears a state line (also `-SELECTION`, `-HOVER`) |
| `-*` | Clears everything, for a fresh view |
| `#! no change` | Changes nothing |

Removals apply first. A replaced element keeps its place in the file order, and a new one goes last.
Elements whose anchor was removed attach to the center element.

```gml-patch
-b2
b1 s Saved ✓
t2 e Exported 12 books.
```

## File structure

A file has three parts, in this order: metadata, elements, state lines. `#!` starts a comment line.

```gml
@gml 1
@title Books
@zoom 1.5
#! the elements
t1 c Hello
i1 s Your name
FOCUS i1
```

| Metadata | Meaning |
| --- | --- |
| `@gml 1` | The format's major version. The first line of every file |
| `@db library` | The database that references use |
| `@title Books` | The view's title |
| `@view books-oct` | The view's name: lower case letters, digits and `-` |
| `@camera 12,-3` | The cell in the middle of the window. Default `0,0` |
| `@zoom 1.5` | The scale. Default `1` |

Unknown keys are ignored. The camera and zoom change what is on screen, never where elements are
placed.

## Focus, selection and hover

State lines record where the user is. A file has at most one of each.

```gml
@gml 1
t1 c The quick brown fox
tb1 s $books{title,author}
i1 s:tb1 Search…
FOCUS i1
SELECTION t1 4-19 "quick brown fox"
HOVER tb1:r2c1
```

| Target | Means |
| --- | --- |
| `b1` | A whole element |
| `tb1:r2c1` | A table cell, not counting the header |
| `ol1:3`, `cl1:3`, `im1:3` | A list item, card or gallery picture |
| `dg1:B`, `x1:kitchen` | A diagram's node, or a named part of a plug-in element |

A selection is a range: characters (`t1 4-19`, from 0, end not included), cells (`tb1 r2c1-r4c3`) or
items (`ol1 2-5`). Cells and items count from 1 and include both ends. A selection of records may end
with their reference: `SELECTION ol1 2-3 $books#4,9`.

## Layout rules

The grid is made of square cells and has no edge. Each element takes up a rectangle of whole cells,
its measured size rounded up. Renderers choose the cell size and the largest size of each type. They
place elements identically when those settings and the measured sizes match.

1. **Order.** Place `@x,y` elements first, then the center element on `0,0`, then the others in groups.
   A group is the elements with the same anchor and direction. Groups go in file order, each after its
   anchor.
2. **Center.** The center element is the one with `c`, or else the first without an `@x,y` position.
3. **Gap.** Keep one empty cell between elements.
4. **Alignment.** Rows above and below, and columns beside, are centered on their anchor. Corner rows
   start at the anchor's corner and grow away from it. Members line up on the edge nearest the anchor.
5. **Collisions.** If any member of a group would come closer than the gap to a placed element, the
   whole group moves outward one cell at a time until it fits. Corner groups move diagonally.
   `@x,y` elements never move.

An element `w` cells wide and `h` tall is centered on a cell by starting `floor(w/2)` cells to its
left and `floor(h/2)` above it. A row or column is centered the same way, using its total size with
gaps.

**Example.** The first file in this document, with these measured sizes. Ranges include the start and
exclude the end.

| Element | Position | Size | x | y |
| --- | --- | --- | --- | --- |
| `tb1` | `c` | 30×12 | −15 to 15 | −6 to 6 |
| `t1` | `n` | 16×2 | −8 to 8 | −9 to −7 |
| `b1` | `s` | 8×2 | −8 to 0 | 7 to 9 |
| `b2` | `s` | 8×2 | 1 to 9 | 7 to 9 |
| `i1` | `s:b1` | 20×2 | −14 to 6 | 10 to 12 |

## Compatibility

Later 1.x versions only add to the language, so a 1.x file keeps its meaning. An element type that a
parser doesn't know becomes a placeholder with a warning, and the rest of the file works. `g` (graph)
and `tr` (tree) are reserved.

```gml
t1 c This still works
g1 s an element from a later version
```
