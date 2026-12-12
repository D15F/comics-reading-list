# Comics reading list

ComicBookLover / ComicRack `.cbl` reading lists for Marvel and DC reading orders. CLU imports these files directly, and so does any other reader that accepts the same XML (Komga included).

Lists are grouped by publisher. The number at the start of each filename is the reading order, so the next event can be added as `marvel/03-….cbl` or `dc/08-….cbl` without renaming what is already here.

```
marvel/
  00-pre-avengers-disassembled-context.cbl
  01-avengers-disassembled.cbl
  02-avengers-doomsday-supplements.cbl
dc/
  00-crisis-on-infinite-earths.cbl
  01-post-crisis-foundations.cbl
  02-zero-hour-and-90s-classics.cbl
  03-infinite-crisis-saga.cbl
  04-final-crisis-to-flashpoint.cbl
  05-new-52-essentials.cbl
  06-rebirth-to-death-metal.cbl
  07-infinite-frontier-to-dc-all-in.cbl
```

## How an issue is identified

`Volume` is the year the ComicVine volume started. `Year` is that issue's cover year. `Series` is the ComicVine volume name. Where present, each book also carries the ComicVine volume id and issue id, which is what CLU matches first when the library was tagged from ComicVine.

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

## Marvel reading order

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

## DC reading order

A comprehensive, chronological 340-issue DC Universe reading order spanning *Crisis on Infinite Earths* (1985) through *DC All In* (2024–2025), combining major universe-shaping Crisis events with essential foundational runs.

1. **`dc/00-crisis-on-infinite-earths.cbl`** (12 issues) — *Crisis on Infinite Earths* (1985) #1–12.
2. **`dc/01-post-crisis-foundations.cbl`** (36 issues) — *The Man of Steel* (1986) #1–6, *Batman: Year One* (*Batman* 1940 #404–407), *Batman: The Dark Knight Returns* (*Batman: The Dark Knight* 1986 #1–4), *Watchmen* (1986) #1–12, *Batman: The Killing Joke* (1988) #1, *A Death in the Family* (*Batman* 1940 #426–429), and key *Death and Return of Superman* issues.
3. **`dc/02-zero-hour-and-90s-classics.cbl`** (50 issues) — *Zero Hour: Crisis in Time* (1994) #4–0, *Kingdom Come* (1996) #1–4, *Batman: The Long Halloween* (1996) #1–13, *JLA* (1997) #1–4, *Batman: Hush* (*Batman* 1940 #608–619), and *Superman: Birthright* (2003) #1–12.
4. **`dc/03-infinite-crisis-saga.cbl`** (97 issues) — *Identity Crisis* (2004) #1–7, *Green Lantern: Rebirth* (2004) #1–6, *Countdown to Infinite Crisis* #1, *The OMAC Project* #1–6, *Rann-Thanagar War* #1–6, *Villains United* #1–6, *Day of Vengeance* #1–6, *Infinite Crisis* (2005) #1–7, and *52* (2006) #1–52.
5. **`dc/04-final-crisis-to-flashpoint.cbl`** (37 issues) — *Sinestro Corps War* (*Green Lantern: Sinestro Corps Special* #1, *Green Lantern* 2005 #21–25, *Green Lantern Corps* 2006 #14–19), *Final Crisis* (2008) #1–7 + *Superman Beyond* #1–2, *Blackest Night* (2009) #0–8, *Brightest Day* #0 & #24, and *Flashpoint* (2011) #1–5.
6. **`dc/05-new-52-essentials.cbl`** (46 issues) — *Justice League* (2011) #1–6, *Batman* (2011) #1–11 (Court of Owls) & #13–17 (Death of the Family), *Justice League* #15–17 (Throne of Atlantis) & #22–23 (Trinity War), *Forever Evil* (2013) #1–7, *Justice League* #40–50 (Darkseid War), and *DC Universe: Rebirth* (2016) #1.
7. **`dc/06-rebirth-to-death-metal.cbl`** (29 issues) — *The Button* (*Batman* 2016 #21–22, *The Flash* 2016 #21–22), *Dark Nights: Metal* (2017) #1–6, *Doomsday Clock* (2017) #1–12, and *Dark Nights: Death Metal* (2020) #1–7.
8. **`dc/07-infinite-frontier-to-dc-all-in.cbl`** (33 issues) — *Infinite Frontier* (2021) #0–6, *Dark Crisis* (2022) #1–7, *Lazarus Planet: Alpha* & *Omega* (2023), *Knight Terrors: First Blood*, *Knight Terrors* #1–4, *Night's End* (2023), *Titans: Beast World* (2023) #1–6, *Absolute Power* (2024) #1–4, and *DC All In Special* (2024) #1.

## Importing into CLU

Open Reading Lists in CLU and upload the `.cbl` file (Upload CBL). CLU uses `<Name>` as the list title and matches each `<Book>` to a file in the library.

Matching uses the ComicVine issue id on `<Database Name="cv">` when the file's ComicInfo has that id. Otherwise CLU matches the series name and issue number, and uses `Volume` as the year the series started and `Year` as the cover year.

A list uploaded from disk has no remote copy, so CLU does not offer Sync for it. Uploading the same file again creates a second list.
