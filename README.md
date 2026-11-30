# Comics reading list

ComicBookLover / ComicRack `.cbl` reading lists for a Marvel events order. CLU imports these files directly, and so does any other reader that accepts the same XML (Komga included).

Lists are grouped by publisher. The number at the start of each filename is the reading order, so the next event can be added as `marvel/02-….cbl` without renaming what is already here.

```
marvel/
  00-pre-avengers-disassembled-context.cbl
  01-avengers-disassembled.cbl
  02-avengers-doomsday-supplements.cbl
```

## How an issue is identified

`Volume` is the year the ComicVine volume started. `Year` is that issue's cover year. `Series` is the ComicVine volume name. Each book also carries the ComicVine volume id and issue id, which is what CLU matches first when the library was tagged from ComicVine.

```xml
<Book Series="Avengers West Coast" Number="52" Volume="1989" Year="1989">
  <Database Name="cv" Series="18494" Issue="114087" />
</Book>
```

The West Coast ongoing changed its cover title to *Avengers West Coast* with #47. ComicVine records that as two volumes, and these lists follow the split:

| Issues | Series | Volume (start year) | Year (cover) | ComicVine volume |
| --- | --- | --- | --- | --- |
| *The Vision and the Scarlet Witch* #12 | The Vision and the Scarlet Witch | 1985 | 1986 | 3517 |
| *West Coast Avengers* #42–#45 | West Coast Avengers | 1985 | 1989 | 3521 |
| *Avengers West Coast* #50–#52 | Avengers West Coast | 1989 | 1989 | 18494 |
| *Avengers* #500–#503 | Avengers | 1998 | 2004 | 7084 |
| *Avengers Finale* #1 | Avengers Finale | 2005 | 2005 | 23569 |

*Avengers* #500–#503 are ComicVine's 1998 *Avengers* volume, the series that resumed legacy numbering at #500. *Avengers Finale* #1 is ComicVine's 2005 one-shot (cover date January 2005; it reached shops in November 2004).

## Reading order

### 00 — Pre-Avengers Disassembled: Scarlet Witch and Vision

Context for Wanda and the Vision before *Avengers Disassembled*. **Essential** issues are the twins story the event pays off. **Optional** issues are the birth of the twins, Vision Quest, and the bridge into that story.

1. **Optional.** *The Vision and the Scarlet Witch* (1985) #12 (September 1986). Wanda gives birth to Thomas and William.
2. **Optional.** *West Coast Avengers* (1985) #42 (March 1989). "Vision Quest" begins. The Vision goes missing.
3. **Optional.** *West Coast Avengers* (1985) #43 (April 1989). "Vision Quest."
4. **Optional.** *West Coast Avengers* (1985) #44 (May 1989). "Better a Widow…"
5. **Optional.** *West Coast Avengers* (1985) #45 (June 1989). "New Faces." Vision Quest ends with the Vision restored, and without his emotions.
6. **Optional.** *Avengers West Coast* (1989) #50 (November 1989). "Return of the Hero." The original Human Torch returns. Bridge into the twins story.
7. **Essential.** *Avengers West Coast* (1989) #51 (November 1989). "I Sing of Arms and Heroes." Agatha Harkness tells Wanda the children vanish when she stops thinking about them. Master Pandemonium takes the twins.
8. **Essential.** *Avengers West Coast* (1989) #52 (December 1989). "Fragments of a Greater Darkness." The twins are fragments of Mephisto, and Agatha wipes Wanda's memory of them.

### 01 — Avengers Disassembled

The core of Era 1. Every issue in this list is essential. Tie-ins (*Spectacular Spider-Man*, *Iron Man*, *Thor*, *Captain America*, *Fantastic Four*, *Excalibur*) can be added later as their own list.

1. **Essential.** *Avengers* (1998) #500 (September 2004). "Chaos," part 1.
2. **Essential.** *Avengers* (1998) #501 (October 2004). "Chaos," part 2.
3. **Essential.** *Avengers* (1998) #502 (November 2004). "Chaos," part 3.
4. **Essential.** *Avengers* (1998) #503 (December 2004). "Chaos," part 4.
5. **Essential.** *Avengers Finale* (2005) #1 (January 2005). Epilogue in the wreckage of Avengers Mansion.

### 02 — Avengers: Doomsday Comic Supplements

188 issues: Doom background (*Books of Doom*, *Triumph and Torment*), *Civil War*, *Infinity Gauntlet*, *House of M*, *One World Under Doom*, then Hickman's *FF*/*Avengers*/*New Avengers*/*Infinity* road to *Secret Wars* (2015).

## Importing into CLU

Open Reading Lists in CLU and upload the `.cbl` file (Upload CBL). CLU uses `<Name>` as the list title and matches each `<Book>` to a file in the library.

Matching uses the ComicVine issue id on `<Database Name="cv">` when the file's ComicInfo has that id. Otherwise CLU matches the series name and issue number, and uses `Volume` as the year the series started and `Year` as the cover year.

A list uploaded from disk has no remote copy, so CLU does not offer Sync for it. Uploading the same file again creates a second list.
