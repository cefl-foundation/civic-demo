# How the page works: a guide to the code

This page is built like the earlier prototype pages: plain HTML, CSS and JavaScript, no framework and no build step. To change something, edit the file, save it, and refresh the browser. This guide explains what is different about this page, and where to change each thing.

## 1. The three files

| File | Job | Lines |
| --- | --- | --- |
| `index.html` | The words and their order | about 1,450 |
| `css/site.css` | The look | about 6,800 |
| `js/page.js` | The notes switch, starting the films, marking the current tab | about 260 |

## 2. `index.html`: one page made of parts

### Finding a part

Each part starts with a comment in capitals between two rows of equals signs, with its number. Search for the number and the name, for example `11. A CUSTOMISED PATH`, to jump there.

### Each part sits in a box named after the page it came from

```html
<!-- ============================== 1. THE PEOPLE WE COULD REACH ============================== -->
<div class="from-community">
<section class="chapter chapter-white" id="stories" aria-labelledby="stories-title" tabindex="-1">
  ...
</section>
</div>
```

The parts come from four earlier pages, and each of those pages had its own stylesheet. Two of them could use the same class name for different things: `.questions` was a row of cards on one page and a grid of four questions on another. So each part is wrapped in a `<div>` that names its page:

| Class | The page it came from |
| --- | --- |
| `from-repack` | The page for Marketing, Recruitment and International |
| `from-community` | The page about local adults |
| `from-police` | The first page for people in policing |
| `from-police2` | The page for colleagues about policing |

The new parts (5, 10 and 14, and the smart fridge in 3) sit in `from-community` boxes, so they share that page's bands and headlines. Part 2, on the Hub, sits in a `from-police` box for the same reason.

### Ids must be used once

Each part has an `id`, such as `id="stories"`, and a tab jumps to it with `href="#stories"`. The same `id` must not appear twice on a page. Two earlier pages both had a part with `id="questions"`; on this page only part 15 has it.

### The opening, the band after it, and "Why build it twice?"

The page starts with two parts that share one look, from the `from-repack` box: a big headline in two halves, and arches standing on a thick black line. Since 19 November a dark band, "Start as you are. Finish career-ready.", sits between them.

**The opening, "Same teaching. New audiences."** Search for `THE OPENING` to find it. It says who CEFL is, what we built and who it could reach:

```html
<div class="hero-words">
  <p class="reach-lede"> ... the bold line ... </p>
  <p class="reach-small"> ... the small grey line ... </p>
  <ul class="reach-facts"> ... three tags: Free, Any browser, No sign-up ... </ul>
  <p class="reach-short"> ... "Short on time?" and a link to the two-minute version ... </p>
</div>
<div class="reach">
  <figure class="arch-box"> ... "Our coding hub", curved over the arch, and the arch ... </figure>
  <span class="arch-arrow" aria-hidden="true"></span>
  <div class="reach-list">
    <p class="arch-label" id="reach-title">Who it could reach</p>
    <ul class="reach-tags" aria-labelledby="reach-title">
      <li class="reach-navy">Computer Science students</li>
      ...
    </ul>
  </div>
</div>
```

- Its headline is the page's only `<h1>`. A page should have one `<h1>`, so a screen reader knows what the page is about.
- Each label in the list is one `<li>`. Its class gives its colour: `reach-navy`, `reach-plum`, `reach-teal`, `reach-green`, `reach-red` or `reach-maroon`.
- `aria-labelledby="reach-title"` tells a screen reader that the list is called "Who it could reach": the words with `id="reach-title"` just above it.
- The arrow is only a picture, so `aria-hidden="true"` hides it from screen readers.
- Under the small line, the three facts are a list of tags, `<ul class="reach-facts">`, with one `<li>` for each. Each tag stays on one line, so "No sign-up" never breaks at its hyphen. To change a fact, edit its `<li>`; to add one, copy a whole `<li> … </li>`. Their rules start with `.from-repack .reach-facts`, in section 4 of `css/site.css`.
- Under the tags, `<p class="reach-short">` says "Short on time?" and links to the "Not me. Maybe me." band before part 16 (`href="#maybe-me"`). The link stays on one line (`white-space: nowrap`), so on a phone the whole link moves under "Short on time?" instead of breaking in the middle. Its rules start with `.from-repack .reach-short`, in section 4 of `css/site.css`.
- The arch's label, "Our coding hub", curves over the arch like a sign over a doorway. It is a small SVG drawing: the words follow a curve (`<textPath>`). Screen readers skip the drawing (`aria-hidden="true"`) and read the hidden words in `<span class="visually-hidden">` instead. To change the label, change it in both places: in capitals inside `<textPath>`, and in normal letters in the hidden span. Keep it short, about 15 letters, or the words run down the sides of the arch. Its rules are `.arch-label-curved` and `.arch-curve` in section 4 of `css/site.css`, and the words are a little bigger on phones (section 5).

**The band after the opening, "Start as you are. Finish career-ready."** Search for `WHAT WE COULD STAND FOR` to find it. It is a dark navy band that says what the University could stand for: a bold line, five coloured cards, a band with a teal edge for people already in work, and a last line that says whose idea this is. It is new, so it is not in a box named after an earlier page: its rules start with `.stand`, in section 4 of `css/site.css`. To change it, see "Change the “Start as you are” band" in section 5 of this guide.

**Two parts down, "Why build it twice? Repackage it."** Search for `AFTER THE OPENING` to find it. Until 17 November it was the page's opening. Its headline is now an `<h2>`, because the page's `<h1>` belongs to the opening. In `css/site.css`, the rules that size the opening's headline cover both (`.from-repack .hero h1, .from-repack .hero h2`), so it looks the same as before.

### The two groups and the pictures in part 1

The groups are labels under the headline (`<ul class="group-key">`): mature learners, additional needs, and English as an additional language. Each card has small coloured labels too, such as:

```html
<span class="tag tag-mature">Mature learner</span>
<span class="tag tag-needs">Additional needs</span>
<span class="tag tag-eal">EAL</span>
```

Each card's class gives it the coloured line on top: `postcard-mature` (plum), `postcard-needs` (teal) or `postcard-both` (half and half). To move a person to another group, change their labels and that class, and then the sixth card, `postcard-key`, which says who is in each group.

Each picture is a line icon, drawn once near the top of the page and used by its name:

```html
<span class="person-icon icon-navy" aria-hidden="true"><svg focusable="false"><use href="#l-bus"/></svg></span>
```

- `#l-bus` is the name of the drawing. The others are `l-calendar`, `l-boxes`, `l-code` and `l-care` for the five people, `l-award`, `l-research`, `l-columns` and `l-laptop` for the cards in part 16, and `l-shield` and `l-receipt` for the tasks in part 5. `l-flag`, `l-people` and `l-laptop` are on the contact cards in part 16. Each one is a `<symbol id="l-…">` in the `<svg class="icon-store">` near the top of `index.html`.
- `icon-navy` is the colour of the circle. The others are `icon-plum`, `icon-green`, `icon-teal` and `icon-red`.
- `aria-hidden="true"` hides the picture from screen readers: the words on the card already say who the person is.

### The band before part 16: "Not me. Maybe me."

Search for `NOT ME. MAYBE ME.` to find it. Since 21 November it sits between part 15 and part 16, so it leads into "Who we are" and the contacts. It is the idea in two minutes: a police officer's two thoughts about a career in cyber security, shown as speech bubbles, a drawing of keyboard keys that spell MAYBE ME. while the N, O and T keys fall off, what we would do, and a link, "Talk to us", that jumps to the contacts (`href="#contacts"`). The "Short on time?" link in the opening jumps to it (`href="#maybe-me"`). It uses the dark navy look of "Start as you are" (`class="stand maybe"`), with no number, no tab and no box round it. Its own rules start with `.maybe`, in section 4 of `css/site.css`. To change it, see "Change the “Not me. Maybe me.” band" in section 5 of this guide.

### The arch and the contacts in part 16

The picture next to the headline is `<div class="cefl-arch">`: the round-topped arch of the opening, drawn with `border-radius: 999px 999px 0 0`. Inside it is a globe and a speech bubble, drawn in SVG: English as a foreign language. To change the word in the bubble, change the text of `<text class="cefl-globe-word">`. Next to "Who to talk to", a cup of coffee and two speech bubbles are another SVG drawing (`<svg class="contacts-cafe">`). Both pictures are `aria-hidden="true"`, because they add nothing a screen reader needs.

The contacts are three cards in `<ul class="contact-cards">`, in this order: Katy Robertson-Hohmann, John Lapwood, Monika Pietruch. Each email address is a link that opens an email (`href="mailto:…"`), and each phone number a link that rings it on a phone (`href="tel:+44…"`, the number written without its first 0).

### Someone at a laptop in part 1

The picture is a stage (`<div class="watch-stage">`) with five layers placed on it with `position: absolute`: a pale plum circle, a laptop drawn with CSS with the Hub's film on its screen, the person seen from behind (an SVG), a plant (an SVG), and the desk. The person comes after the laptop in the HTML, so the browser draws it in front.

### Two films side by side in part 2

The last block of part 2, "Working in an international team", shows two films next to each other: the Hub's web task on the left, and Page to Portfolio, our site for home tasks, on the right. Like the other films it is a "show", with a second class, `show-pair`:

```html
<div class="show show-pair">
  <div class="show-title"> ... the small red line and the headline ... </div>
  <div class="show-words"> ... the first paragraph ... </div>

  <div class="pair-item">
    <p class="pair-tag"><span>In the computer room</span> ... Tech Practice Hub</p>
    <figure class="film"> ... the film of the Hub's web task ... </figure>
    <div class="pair-words">
      <p> ... a sentence that ends with a colon ... </p>
      <ul class="robots"> ... two tiles: Go2 and Nao ... </ul>
      <p> ... the last sentence ... </p>
    </div>
  </div>

  <div class="pair-item">
    <p class="pair-tag"><span>At home</span> ... Page to Portfolio</p>
    <figure class="film"> ... the film of Page to Portfolio ... </figure>
    <div class="pair-words">
      <p> ... a sentence that ends with a colon ... </p>
      <ul class="takeaways"> ... three tags ... </ul>
    </div>
  </div>
</div>
```

The show is a grid with two columns, and its four pieces fall into place by their order: the title, the first words, the left film, the right film. On tablets and phones the grid has one column, in the same order.

Each robot tile is one link to a University Short on YouTube, and it opens in a new tab. Inside the `<a>` there are three things: a small drawing (`<svg class="robot-pic">`), the words (`<span class="robot-words">`, with the name in `<b>` and what it is in `<span class="robot-what">`), and the red play button (`<span class="robot-play">`). The drawings are plain pictures of a four-legged robot and a two-legged robot, drawn in code. They are not pictures of the real Go2 and Nao. Screen readers skip the drawing and the button (`aria-hidden="true"`) and read the link as "Go2, the robot dog (a YouTube Short, opens in a new tab)": the comma and the words in brackets are in the page but hidden from sight (`class="visually-hidden"`).

The two films take turns, so only one moves at a time: see section 4.

### The three prototype tasks in part 5

On the right of each pair in part 5 is a task that is not on the Hub yet. It is built in HTML, not a picture, so its words stay sharp at any size and can be edited:

```html
<div class="mock mock-cyber" role="group" aria-label="A prototype task for people in policing: Where was the phone?">
  <div class="mock-head"> ... the small line and the title ... </div>
  <div class="mock-body"> ... the brief, a picture, the code ... </div>
</div>
```

- `mock-cyber` is navy, `mock-adult` is teal and `mock-access` is the Hub's own black and red.
- The first task's map is a drawing (`<svg class="mock-map" role="img" aria-label="…">`). Its two red times, 21:58 and 22:41, are also in words in the line under it (`<p class="mock-map-key">`) and in the result line: if you change a time, change all three. The line under the map keeps the times readable on a phone, where the drawing is small.
- The second task has no code. Its photo is a drawing too (`<svg class="mock-photo" role="img" aria-label="…">`), with its own description in `aria-label`, just as the task teaches shops to describe their photos with alt text. The three steps are a list, `<ol class="mock-flow">`, and the arrows between them come from the CSS.
- Each task sits inside `<div class="device-tablet">`, which draws the dark tablet frame and its camera dot round it.
- `role="group"` and `aria-label` tell a screen reader that the box is one thing, and what it is.
- In the third task, the red numbers in circles are `<span class="callout" aria-hidden="true">1</span>`. They are pictures for sighted readers, so a screen reader skips them and reads the numbered list under the task instead (`<ol class="mock-legend">`). The browser numbers that list itself, so the numbers stay right if a line is added.

### The five tiles in part 6

Part 6 (“Built for our students. Ready for yours.”) has five counts, each on a red line, then five tiles in `<ol class="built-tiles">`, one for each audience. Each tile is one `<li>` with six parts, always in this order:

1. its number, `<span class="built-num" aria-hidden="true">01</span>` (a screen reader skips it, because the list already counts the tiles);
2. its picture: an `<img>` with its own `alt="…"`, or, in the open tile, the dashed frame `<div class="built-slot" aria-hidden="true">`;
3. its tag: `built-tag` for Prototype, `built-tag built-tag-wip` for Work already in progress (filled in white, because the Hub is real) or `built-tag built-tag-open` for Open (dashed);
4. its title, an `<h3>`;
5. a line about it, `<p class="built-what">`;
6. its path, `<p class="built-path"><span>Path</span> …</p>`.

In the open tile (05) the path is a link instead: `<span>Next step</span> <a href="#contacts">Talk to us: CEFL team</a>`. It jumps to the contacts in part 16.

- The tiles share these six rows (`grid-template-rows: subgrid` in the CSS), so the tags, titles, lines and paths start at the same height in every tile, however long the words above them.
- The pictures in tiles 1 to 3 are prototype pages, in `assets/shots/`: `tile-cyber-control-room.jpg`, `tile-business-daily-job.jpg` and `tile-international-hello.jpg`, each 1040 by 650 pixels. Tile 4 uses the Hub's home page, `assets/films/hub-top-to-bottom.jpg`. A new picture must be 16 by 10, or the tile crops it. If you change a picture, change its `alt="…"` too.
- The small red words on black (the Open tag and the Path labels) use the brighter red of the “What we could stand for” band, `#F43A52`. The page's own red is too dark for small text on black, so it is kept for the big numbers.
- The gap under the counts is short (`margin-bottom: 1.25rem`), so the counts read with the tiles.
- On a laptop the counts and the tiles are five to a row; at 68rem or less, three to a row; on a phone (40rem or less), the counts are two to a row and the tiles one.
- The CSS is in section 4, under the comment that starts `/* Part 6: five counts, then five tiles`.

### Two columns that stack on a phone: parts 5 and 13

Two boxes on this page are two columns side by side on a laptop and one column on a phone: the next ones in part 5 (`<div class="next-cols">`, local on the left, abroad and online on the right) and “Who offers what” in part 13. Part 13’s box looks like this:

```html
<div class="offers">
  <h3 class="offers-title">Who offers what</h3>
  <div class="offers-cols">
    <p class="offer offer-cefl"> ... what CEFL offers ... </p>
    <p class="offer offer-cs"> ... what the School of Computing, Engineering and Creative Industries offers ... </p>
  </div>
</div>
```

- `<h3>` makes “Who offers what” a real heading on its own line, so a screen reader can jump to it.
- `offer-cefl` gives its card a teal line along the top and `offer-cs` a navy one: the same colours as “From CEFL” and “From the School of Computing, Engineering and Creative Industries” in part 14.

The columns come from these rules in section 4 of `css/site.css`:

```css
#paths .offers-cols {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 1.25rem;
}

@media (max-width: 40rem) {
  #paths .offers-cols {
    grid-template-columns: minmax(0, 1fr);
  }
}
```

- `#paths` at the front means “inside part 13”, the part with `id="paths"`, so the rule reaches no other part.
- `display: grid` lines the cards up in columns. `repeat(2, minmax(0, 1fr))` makes two columns of the same width: `1fr` is one share of the free space, and `minmax(0, …)` lets a column get narrower than its longest word instead of pushing out of the box.
- `gap` is the space between the cards.
- `@media (max-width: 40rem)` uses the rule inside it only when the window is 40rem (640 pixels) wide or less. There the box has one column, so the cards stack.

Part 5’s `.next-cols` works the same way, with its own rules just above.

The other parts work exactly as on the earlier pages: headlines in two halves (`<span>…</span> <span>…</span>`), films with `controls muted loop playsinline preload="none"`, and links that open in a new tab with `target="_blank" rel="noopener"`. The GUIDE.md of any earlier page explains them line by line.

## 3. `css/site.css`: one stylesheet in five sections

| Section | What it holds |
| --- | --- |
| 1. Colours and fonts | Every colour of every earlier page, in one `:root`, and the headline font |
| 2. Basics | The black strip, the red menu, buttons, headlines, notes: shared by all parts |
| 3. The parts, page by page | Four blocks, one per earlier page |
| 4. What this page adds | The short opening line, the opening's bold line, its three fact tags, the “Short on time?” link under them and its list of who it could reach, the curved label over its arch, the “What we could stand for” band after the opening, someone at a laptop and the films on laptops, the two films side by side with the robot tiles in part 2, the two groups and the pictures of the five people, the smart fridge, the three prototype tasks on tablets and the two columns of next ones in part 5, the five counts and five tiles in part 6, the road in part 9 (and the old number boxes, kept but not used), the film and the three ways on in part 10, the guided task, the “Who offers what” box in part 13, the two big names in part 14, the “Not me. Maybe me.” band before part 16, the arch picture, cards and contacts in part 16, the skyline, the footer |
| 5. Small screens | For the parts this page adds, and the menu on one sliding row on phones |

In section 3 every rule starts with its page's box name:

```css
.from-community .chapter h2 {
  font-size: clamp(2.35rem, 6vw, 4.75rem);
}
```

The space between `.from-community` and `.chapter` means "a `.chapter h2` inside a `.from-community` box". So this rule reaches the headlines of the parts from the page about local adults, and no others. Each block is a copy of that page's own rules with the box name added at the front, so the parts look as they did on their own pages.

### Four small new things in section 4

```css
.nav {
  --tab-pad: clamp(0.85rem, 1.5vw, 1.35rem);
}
```

The menu has eight tabs. `--tab-pad` is the space on each side of a tab's word: at least `0.85rem`, at most `1.35rem`, and in between it grows with the window (`1.5vw` is 1.5% of the window's width). The two rules under it use the same value, so the eight tabs spread across one line on a laptop and the first word still lines up with the logo.

```css
.from-repack .chapter h2.cefl-title span:first-child {
  font-size: clamp(3.4rem, 9vw, 7.25rem);
}
```

This makes the first half of part 16's headline, "CEFL.", about twice the size of the second half. `span:first-child` means "the first `<span>` inside the headline", so the second half keeps its normal size.

```css
.fridge-code code,
.guided-code code {
  white-space: pre;
}
```

The page's rule for `code` keeps a line of code from breaking in two (`white-space: nowrap`). Inside these code blocks, `pre` keeps each line on its own line instead.

```css
.device-laptop-screen video {
  display: block;
  width: 100%;
  height: auto;
}
```

The films in parts 1 and 2 play on laptops drawn with CSS. The film fills the screen's width, and its height follows from the `width` and `height` written on its `<video>`. The film in part 2 was made from a picture of the Hub's Python page, moving slowly down to the last task and back up.

### The opening's arch, arrow and list

```css
.from-repack .reach {
  --arch-w: clamp(9rem, 17vw, 15.5rem);
  display: grid;
  grid-template-columns: var(--arch-w) 3.5rem 16rem;
  column-gap: 0.5rem;
  align-items: end;
}
```

- `.reach` is the box on the right of the opening. `display: grid` puts the arch, the arrow and the list side by side, in three columns.
- `--arch-w` is the arch's width. It is set again here so that this arch is a little narrower than the two in the part under it: at least `9rem`, at most `15.5rem`, and in between 17% of the window's width.
- `grid-template-columns` gives the widths of the three columns: the arch, `3.5rem` for the arrow, and `16rem` for the list.
- `align-items: end` lines all three up at the bottom of the box, so the arch stands on the thick black line, like the arches under it.

On tablets and phones (section 5 of `css/site.css`, the two `@media` blocks that start with `.from-repack .reach`), the box moves under the words and gets smaller. On a phone the list's column is `minmax(0, 1fr)`: whatever room is left beside the arch, so a long label wraps onto two lines instead of pushing out of the page.

### The menu on a tablet

The menu sticks to the top of the window on laptops and on tablets held sideways. Below 62rem (992 pixels) the eight tabs may need two lines, which is too tall to keep at the top, so there the menu scrolls away with the page (`@media (max-width: 62rem)` in section 5: `position: static`, and a smaller `scroll-padding-top`, because there is no menu to hide under). Until 21 November this happened below 68rem, when the menu had twelve tabs. If you add tabs, check that they still fit on one line at 992 pixels; if they don't, change `62rem` to a larger width.

### The menu on a phone

On a phone the eight tabs would fill three rows above the opening. The last block in section 5 keeps them on one row that slides sideways:

```css
@media (max-width: 40rem) {
  .nav .wrap {
    flex-wrap: nowrap;
    overflow-x: auto;
    scrollbar-width: none;
  }
  .nav::after {
    background: linear-gradient(to right, rgba(200, 16, 46, 0), var(--red) 70%);
  }
}
```

- `@media (max-width: 40rem)` uses these rules only when the window is 40rem (640 pixels) wide or less.
- `flex-wrap: nowrap` keeps the tabs on one line, and `overflow-x: auto` lets that line slide sideways when it is wider than the screen.
- `scrollbar-width: none` (and `::-webkit-scrollbar { display: none; }` for Safari and Chrome) hides the scroll bar. The row still slides with a finger, and the Tab key brings each tab into view.
- `.nav::after` is a strip on the right of the menu that fades from see-through to red, so the cut-off tab shows that there is more to slide to. `pointer-events: none` lets a tap go through it to the tab underneath.
- In the same block, the menu sticks to the top of the window again (`position: sticky`), and `scroll-padding-top: 3.2rem` stops a tab's part from hiding under it. The focus ring is drawn just inside each tab (`outline-offset: -6px`), because a ring outside a tab would be cut off at the edges of the sliding row.

## 4. `js/page.js`

The same file as on the earlier pages, with a new title in its first comment. It finds every film and every tab on the page by itself, so it needs no changes when parts are added or removed. This page has no notes button in its footer and no working notes, so the script simply skips that job.

Since 1 December, two films that sit side by side take turns, so that only one moves at a time. This is in the films part of the file (`startFilms`). The script looks for every `show-pair` with two films in it, and notes each film's neighbour in `neighbourOf`. When both are in view, the left one plays first and the right one waits. A film normally starts again by itself when it reaches its end (`loop`), and then it never tells the page that it has ended. So for these two the script switches `loop` off and listens for the `ended` event instead: at the end of its turn a film starts its neighbour, and if the neighbour is not waiting (it is off the screen, or the visitor paused it by hand) the film plays again itself. If the film that is playing scrolls out of view, the waiting one starts. A film the visitor paused by hand is left alone, as before. People who ask their device for less motion still get still pictures with a play button, and for them both films loop like the others.

Since 21 November the menu part (section 3 of the file, `startMenu`) can mark one tab for more than one part of the page. A tab's own part is the one in its `href`; any others are named in `data-also`, with spaces between them. The script makes a list, `places`, of every part with the number of its tab. As you scroll, `mark()` looks for the parts whose top has passed the reading line, a third of the way down the window, and takes the one nearest to that line: that is the part being read, so its tab is marked. Before, the script simply took the last tab in the menu whose part had passed the line, which only works when every part has its own tab, in page order.

## 5. How to change things

### Change a sentence

**Where:** `index.html`. Search for a few words of the sentence, edit, save, refresh. Keep the tags round the words.

### Remove a part

**Where:** `index.html`. Delete from the part's comment (for example `<!-- ===… 11. FITS A ROTA ===… -->`) down to the closing `</div>` of its box, just before the next comment. If the part had a tab, delete its `<a href="#…">` line under `THE RED MENU` too; if a tab names it in `data-also`, take its id out of that list. The numbers of the parts after it stay as they are until you change their eyebrows (the small red line above each headline).

### Move a part

**Where:** `index.html`. Cut a whole part, from its comment to the closing `</div>` of its box, and paste it between two other parts. Change the numbers in the eyebrows and comments so they run in order.

### Change the menu

**Where:** `index.html`, under `THE RED MENU`. There are eight tabs, one for each chapter of the page:

```html
<a href="#top">Overview</a>
<a href="#stories" data-also="paths">Local people</a>
<a href="#hub">The Hub</a>
<a href="#repackage">Before and after</a>
<a href="#why-policing">Policing</a>
<a href="#together">Working together</a>
<a href="#questions">Questions</a>
<a href="#strength" data-also="maybe-me">Who we are</a>
```

- **The words** between `>` and `<` are what the tab says. Keep them short and different from each other.
- **`href`** is where the tab jumps: `#` and the `id` of a part.
- **`data-also`** names other parts the tab stands for, so it is marked while you read them too: "Local people" for the paths for local adults (part 13), and "Who we are" for the "Not me. Maybe me." band. Several ids go in one `data-also`, with spaces between them.
- **Keep the tabs in page order**, so the menu reads in the same order as the page.
- **To add a tab,** copy a whole `<a …>…</a>` line, paste it in its place in the order, and change its words and `href`. Then check that the tabs still fit on one line on a laptop: if not, make `--tab-pad` smaller (section 3 of this guide).

### Change the two films in part 2

**Where:** `index.html`, in part 2, under the comment `Two films side by side`. Its pieces are set out in section 2 of this guide.

- **The words.** Edit them as you would any sentence. The sentence above the robot tiles and the sentence above the three tags each end with a colon, because the tiles and the tags finish them.
- **The tags over the films.** Each is a `<p class="pair-tag">`. The words inside its first `<span>` are on black, and the name after it is plain. Type both in normal capitals: the stylesheet turns them into capitals.
- **A robot tile.** To change where a tile goes, change its `href`. To change its words, change the name between `<b>` and `</b>` and the words in `<span class="robot-what">`. Keep them short, because a tile is narrow. For a third robot, copy one whole `<li> … </li>` and paste it after the last one.
- **The three tags.** Each is one `<li>` in `<ul class="takeaways">`. Add or remove a line to add or remove a tag.
- **A film.** The films are `assets/films/web-task-drone.mp4` and `assets/films/page-to-portfolio.mp4`. Each has a still picture of its first moment with the same name (`.jpg`), which shows before the film starts. To replace a film, save the new film and its picture over the old ones, 1600 by 1200 pixels (4 to 3) and with no sound. Then update two things on its `<video>`: the description in `aria-label`, and the size in "Open the film (MP4, 0.9 MB)".
- **Both films playing at once.** In `js/page.js`, in `startFilms`, delete the block that starts with `document.querySelectorAll(".show-pair")`, down to its closing `});`. Each film then behaves like the other films on the page.
- **One film again.** Delete the second `<div class="pair-item">`, from the comment `On the right` down to its closing `</div>`. The Hub's film keeps the left half, and the right half stays empty.

**The look:** `css/site.css`, section 4, straight after the rules for the laptop in part 2 (`.hub-still figcaption`). The rules start with `.from-police .show-pair`, `.pair-`, `.robots`, `.robot-` and `.takeaways`. The tiles are black with white words (WCAG AAA: 21:1) and turn maroon under the mouse or the keyboard (10.8:1). The rule that puts the two films one under the other on tablets and phones is in section 5.

### Change a prototype task in part 5

**Where:** `index.html`, under `5. FROM THIS TO THIS`, inside the `<div class="mock …">` of that task. Edit the words or the code as you would any sentence. In code, `&lt;` stands for the `<` sign and `&gt;` for the `>` sign, which HTML would otherwise read as part of a tag.

### Change the two numbers in part 7

**Where:** `index.html`, under `7. WHY POLICING: TWO NUMBERS, ONE GAP`, inside `<ul class="why-figs">`. Each number is one `<li>`: the big number is in `<span class="why-fig">`, and the words under it in `<span class="why-fig-words">`. If you change a number, change its source too: in the line `<p class="why-src">` just under the numbers, and in the footer's list of sources.

Keep the space between the two `<span>`s (`</span> <span class="why-fig-words">`). On screen it makes no difference, because the big number sits on its own line. Without it, though, a screen reader or copied text can run the words together ("More than halfof").

The band's dark navy comes from `--night` in section 1 of `css/site.css`, and its rules start with `.why-` in section 4. The red highlight on "It should take ten minutes." is `.why-rule span + span`: the second `<span>` of that line.

### Change the contacts in part 16

**Where:** `index.html`, under `16. WHO WE ARE: CEFL, AND WHO TO TALK TO`, inside `<div class="contacts">`. Each person is one `<li class="contact-card …">`. Change the words, then the address in both places on its line: after `mailto:` and between the tags.

The box has `id="contacts"`: the link "our contact details" in part 15, under "Why computer science?", jumps to it with `href="#contacts"`. If you change the id, change the link too.

### Change who offers what in part 13

**Where:** `index.html`, under `13. CUSTOMISED PATHS: LOCAL ADULTS`, inside `<div class="offers">`. Change the words inside each `<p class="offer …">`. To add a third card, copy one whole `<p class="offer …">…</p>` line, paste it under the second one, and then, in `css/site.css`, in the rule `#paths .offers-cols`, change `repeat(2,` to `repeat(3,`.

### Change who the opening could reach

**Where:** `index.html`, under `THE OPENING`, inside `<ul class="reach-tags">`. Change the words of a label, or copy a whole `<li class="reach-…">…</li>` line and paste it under another to add one. Give it a colour by its class: `reach-navy`, `reach-plum`, `reach-teal`, `reach-green`, `reach-red` or `reach-maroon`. A long label simply wraps onto two lines.

### Change the “Start as you are” band

**Where:** `index.html`, under `WHAT WE COULD STAND FOR`, between the opening and "Why build it twice?".

- **The words.** Edit them as you would any sentence. Type them in normal capitals: the stylesheet turns the small line above the headline, the headline, the card titles and the first words of the teal band into capitals.
- **The headline.** Each half is one `<span>`. The second half is in a brighter version of the page's red.
- **A card.** Each card is one `<li>`, with its title in `<h3>` and its words in `<p>`. Its class gives its colour: `stand-plum`, `stand-navy`, `stand-green`, `stand-red` or `stand-maroon`. On a wide screen the five cards fill one row; on tablets they sit three to a row, and on phones one. To add a sixth card, copy a whole `<li> … </li>`, paste it after the last one, and change its words and class. It will start a second row; to keep one row, change `repeat(5, minmax(0, 1fr))` to `repeat(6, minmax(0, 1fr))` in `.stand-cards`, in section 4 of `css/site.css`, and check that the longest title still fits.
- **The teal band.** It is `<p class="stand-band">`. The words inside `<strong>` are the light teal capitals at its start.
- **The last line.** It is `<p class="stand-credit">`.

**The look:** `css/site.css`, section 4, the rules that start with `.stand`. The four colours used only in this band are at the top of `.stand { … }`:

- `--stand-pink` (`#F43A52`): the small line above the headline and the headline's second half. It is a brighter version of the page's red: the page's own red is too dark to read on navy at small sizes, and this one passes WCAG AA there (4.8:1).
- `--stand-grey` (`#C9C9D6`): the last line.
- `--stand-teal` and `--stand-teal-light`: the band's edge and its first words.

The band's navy is `--night`, the same as part 7. The card colours are the page's own (`--plum`, `--navy`, `--green`, `--red`, `--maroon`), from section 1.

**To remove the band:** delete from its comment down to its closing `</section>`, just before the `AFTER THE OPENING` comment. It has no box (`<div>`) round it and no tab, so there is nothing else to delete.

### Change the “Not me. Maybe me.” band

**Where:** `index.html`, under `BEFORE 16: NOT ME. MAYBE ME.`, between part 15 and part 16. Its parts, from top to bottom:

```html
<div class="maybe-top">
  <div class="maybe-story">
    <p class="eyebrow"> ... the small line: The idea in two minutes ... </p>
    <h2 id="maybe-title"><span>Not me.</span> <span>Maybe me.</span></h2>
    <p class="maybe-lede"> ... the person to picture ... </p>
    <div class="maybe-thoughts">
      <p class="maybe-label maybe-label-first"> ... The first thought ... </p>
      <p class="maybe-bubble maybe-first"> ... the teal bubble ... </p>
      <p class="maybe-label maybe-label-second"> ... A moment later, a second voice ... </p>
      <p class="maybe-bubble maybe-second"> ... the light grey bubble ... </p>
    </div>
    <p class="maybe-wins">The second thought usually wins.</p>
  </div>
  <svg class="maybe-keys" ...> ... the keyboard keys ... </svg>
</div>
<div class="maybe-more">
  <p> ... the left column ... </p>
  <div> ... the right column, ending with "Talk to us" ... </div>
</div>
```

- **The words.** Edit them as you would any sentence. Type the small line above the headline, the headline and the two labels in normal capitals: the stylesheet turns them into capitals.
- **The headline.** Each half is one `<span>`. The second half is in the band's brighter red.
- **The two thoughts.** Each label is a `<p class="maybe-label …">` and each bubble a `<p class="maybe-bubble …">`. `maybe-first` is the teal bubble on the left, and `maybe-second` the light grey one on the right. The little tail under each bubble comes from the stylesheet (`.maybe-bubble::after`), so there is nothing to add for it in the HTML. The colon hidden in each label (`<span class="visually-hidden">:</span>`) is only for screen readers, so they read "The first thought: Perhaps that could be me."
- **Words that must not break at a hyphen.** "self-checkout" and "ten-minute" are inside `<span class="maybe-nobreak">`, so each stays on one line. Do the same for any new hyphenated word that breaks badly.
- **The drawing.** `<svg class="maybe-keys">` is a picture of keyboard keys, drawn in code. Screen readers skip it (`aria-hidden="true"`), because the headline already says "Maybe me." Each key is one line: a dark rectangle for its edge, a lighter one on top of it for its face, and a `<text>` for its letter. To change a letter, change it between `<text …>` and `</text>`. The red keys spell MAYBE ME.; the three dark squares with a small cross are the empty sockets; the last three lines are the N, O and T keys falling off, each turned by `rotate(…)`. The key colours are in `<defs>` at the top of the drawing (`maybe-red`, `maybe-dark` and `maybe-light`), and `maybe-drop` is the shadow under the falling keys.
- **"Talk to us".** It is `<p class="maybe-cta">`. Its link jumps to the contacts in part 16 (`href="#contacts"`). The arrow is hidden from screen readers (`aria-hidden="true"`).

**The look:** `css/site.css`, section 4, the rules that start with `.maybe`, just after the `.stand` rules. On a laptop the story and the drawing sit side by side (`.maybe-top`), and so do the two columns under the thin line (`.maybe-more`). On tablets and phones (section 5) everything is one column, and the drawing comes after the story. The words are a little smaller than in "Start as you are", and only the labels, "The second thought usually wins." and "Talk to us" are bold. The `.maybe` rule tells Macs to draw the white words a little thinner (`-webkit-font-smoothing`), because on a dark background they otherwise look bolder than they are, and asks the browser not to leave one word alone on the last line of a paragraph (`text-wrap: pretty`). The colours are the band's own: `--stand-teal` and `--stand-grey` for the labels and bubbles, with `--night` words in the bubbles (WCAG AAA: 7.1:1 and 11:1), and `--stand-pink` for "Talk to us". To make "Talk to us" teal instead, change `color: var(--stand-pink);` to `color: var(--stand-teal);` in `.maybe-cta a`.

**The link to it from the opening:** "Short on time? Read the two-minute version" is `<p class="reach-short">`, under the three fact tags in the opening. Its link is `href="#maybe-me"`, the band's id. If you change the id, change the link too.

**To remove the band:** delete from its comment down to its closing `</section>`, just before the `16. WHO WE ARE` comment. Then delete the `<p class="reach-short">` line in the opening, or its link will go nowhere. The band has no box (`<div>`) round it and no tab, so there is nothing else to delete.

### Change the tab icon

**Where:** `assets/brand/favicon.png` (64 by 64 pixels) and `assets/brand/apple-touch-icon.png` (180 by 180, for phones), both made from the University's red mark. The two `<link>` lines that use them are in the `<head>` of `index.html`.

### Change the pictures in the arches

**Where:** `assets/arches/`. Each picture is a laptop under a round picture, 512 pixels wide and 592 high:

- `what-cefl-built.jpg`, in the opening, shows the Hub's home page ("Code it.").
- `what-we-built.jpg`, in the part under it, shows a task on the Hub.
- `what-it-could-be.jpg`, next to it, shows a cyber security task, “Spot the strange log-in”, which part 5 showed until 22 November 2026.

A new picture must have the same size and name, or the arch crops it. If you change a picture, change its description too: in `index.html`, the `alt="…"` of its `<img>`, under `THE OPENING` or `AFTER THE OPENING`.

### Change the smart fridge

- The picture: `assets/scenes/smart-fridge.svg`, a drawing written in SVG. Open it in a text editor: the words on the fridge's screen and the phone are the `<text>` lines.
- The words and the code: `index.html`, under `3. HOW WE TEACH: WORDS FIRST, AND THE SMART FRIDGE`, inside `<div class="fridge-show">`.

### Change the skyline at the end

- The picture: `assets/scenes/dawn-skyline.svg`, Luton at dawn, a drawing written in SVG. From left to right: terraced houses, the Town Hall and its clock tower, St Mary's church, more terraced houses, an old hat factory with its chimney, the DART running up the hill, and London Luton Airport, with a plane climbing away.
- The sign on the terminal says LONDON LUTON AIRPORT. To make it say LLA, open the SVG in a text editor, cut `display="none"` from the line with `id="sign-lla"` and paste it into the line with `id="sign-full"`.
- Its description: the `alt="…"` of `<img class="end-skyline">` in `index.html`, just above `THE FOOTER`.

### The Watch and Goodbye steps in part 10

**Where:** `index.html`, under `10. TRY IT: A GUIDED FIRST TASK`.

- **Watch** plays the film of the first drive, `<video class="guided-film" …>`, the same film as in part 3. The `.guided-film` rule in section 4 of `css/site.css` gives it its thin dark frame.
- **Goodbye** is a list of three ways to go on, `<ul class="guided-next">`. Each way is one `<li>`, and its red arrow comes from the CSS. To make one a link, put its words inside `<a href="ADDRESS">…</a>`.

The empty video places (`<div class="video-slot">`) are gone from the page, but their style is still in section 4, in case you need one again.

When a guided video is on YouTube, you can replace the whole `<video class="guided-film" …> … </video>` in the Watch step with a link, for example:

```html
<p class="guided-link"><a class="button button-red" href="https://www.youtube.com/watch?v=VIDEO-ID" target="_blank" rel="noopener">Watch the video<span class="visually-hidden"> (opens YouTube in a new tab)</span></a></p>
```

Replace `VIDEO-ID` with the video's own code from its address.

### Working notes

Working notes are not kept on this page. Anything in this repository is public, even when it is hidden on screen, so notes about what to check or add live in a private file instead.

### Add the Hub link in part 10

The "Open the Hub" button in part 10 is switched off for now, with "Opens when testing ends" under it. It is the page's only link to the Hub.

**Where:** `index.html`, under `10. TRY IT`. Search for `Opens when testing ends`. Replace that whole line:

```html
<p class="guided-link"><span class="button button-off">Open the Hub</span><span class="link-later">Opens when testing ends</span></p>
```

with this one, putting the Hub's address in place of `ADDRESS`, between the quotation marks:

```html
<p class="guided-link"><a class="button button-red" href="ADDRESS" target="_blank" rel="noopener">Open the Hub<span class="visually-hidden"> (opens in a new tab)</span></a></p>
```

- `<a … href="…">` makes it a link again, and `button-red` gives it back its red colour.
- `target="_blank"` opens the Hub in a new tab, and the hidden words "(opens in a new tab)" tell a screen reader so.
- Then, in part 9, change the first stop's label from `In class now` back to `Open now`: search for `pill-open`.

### Change a colour

**Where:** `css/site.css`, section 1, inside `:root { … }`. Change the value after the colon; everything that uses that colour changes with it.

## 6. Put it online with GitHub Pages, from the terminal

Before you start: make an empty repository on GitHub, in the account or organisation where the page should live, with no README. Its name becomes part of the address. On GitHub's free plan, Pages needs the repository to be public.

Then, in the terminal, go into the page's folder (replace the path with yours if the folder is somewhere else, and `ACCOUNT` and `REPOSITORY` with yours):

```
cd ~/projects/civic-demo
ls -a
git init
git add .
git commit -m "Add the civic and community demo page"
git branch -M main
git remote add origin https://github.com/ACCOUNT/REPOSITORY.git
git push -u origin main
```

- `ls -a` lists everything in the folder, hidden files too. Check it shows only the page's own files and folders, including `.nojekyll`, before you commit.
- `git add .` stages every file in the folder, so add nothing to the folder that should not be public.

Then on GitHub: open the repository, Settings, Pages. Under "Build and deployment" choose "Deploy from a branch", branch `main`, folder `/ (root)`, and Save. After a minute or two the address is `https://ACCOUNT.github.io/REPOSITORY/`.

To change the page later: edit the files in the same folder, then

```
git add .
git commit -m "Say what you changed"
git push
```

The live page updates a minute or two after the push.
