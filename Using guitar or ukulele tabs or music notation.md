## 1. Guitar and ukulele tablature in plain Markdown

The simpleYes, absolutely! And your Obsidian ￼￼recipes￼￼ vault could be a very good place to keep guitar and ukulele material.

There are several approaches, depending on whether you want ￼￼guitar tablature, conventional musical notation, chord diagrams, or playable music￼￼.st approach requires no plugin whatsoever. Put tablature inside a fenced code block:

**Guitar example**

```text
e|----------------|
B|-----0-----1----|
G|---0-----0------|
D|----------------|
A|----------------|
E|-3--------------|
```

**Ukulele example (GCEA tuning)**

```text
A|---0---2---3---|
E|---0---1---0---|
C|---0---2---0---|
G|---2---0---0---|
```

The code block preserves spacing and uses a mono-spaced font, keeping the strings and fret numbers aligned.

This works on Linux Mint and Android without installing anything. The limitation is that it doesn't produce proper engraved sheet music.## 2. Proper musical notation using an Obsidian plugin

![Treble Staff Notes Pdf _ Free Printable Blank Sheet Music in PDF – DXXJ](https://ts1.mm.bing.net/th?id=OIP.FIjY7nJ-K3I7wOIPU_zEXQHaFu&&pid=15.1)

**[ABC Music Notation](https://community.obsidian.md/plugins/music-code-blocks)**

Converts text written in ABC notation into musical staves, with playback support and tablature options. [[community....bsidian.md]](https://community.obsidian.md/plugins/music-code-blocks)

For example, you could put this inside an Obsidian Markdown note:

````text
```abc
X:1
T:Simple C Major Scale
M:4/4
L:1/4
K:C
C D E F | G A B c |
```
````

With the plugin installed, Obsidian renders this as musical notation instead of displaying the source code.

## 3. Chord sheets and diagrams

The [Sheet Music plugin](https://community.obsidian.md/plugins/sheet-music) is particularly interesting for your guitar and ukulele notes. It supports:

- Chord sheets and chord diagrams
- Strumming patterns
- Musical notation with playback
- Chord transposition [[community....bsidian.md]](https://community.obsidian.md/plugins/sheet-music)

For example, you can write your own chord progressions using notation such as:

```text
[C]    [Am]    [F]    [G]
```

The plugin has its own `chords` code-block format for richer rendering.

## 4. Embedding existing sheet music

If you already have music as a PDF, you can store it in your Obsidian vault and embed it:

```text
![[My Music.pdf]]
```

You can also embed a particular page:

```text
![[My Music.pdf#page=2]]
```

This works without a community plugin. [[obsidian.md]](https://obsidian.md/help/embeds)

---

**My recommendation:** For your Git-synchronised `recipes` vault, start with plain-text tablature for quick guitar and ukulele notes. If you want proper notation or chord diagrams, try **Sheet Music** first.

One detail worth remembering from our Git setup: because you've excluded `.obsidian/` from Git, installing a plugin on Linux Mint won't automatically install it on Android. You would need to enable it separately on both devices for the same Markdown notation to render on both.