# vis-platformnotes-doc

**The canonical Tandy / Memorex VIS platform checklist**, carried from one
documentation pipeline to the next and added to by each.

→ **[vis-platform-notes.md](vis-platform-notes.md)**

Each VIS title I document will produce two things: a repository about that disc,
and whatever it taught me about the *format*. The second kind of finding does not
belong to any one title, and keeping a copy of it in every pipeline is a recipe
for three copies that disagree. This repository is the single copy. Pipelines
link here rather than fork it.

## Where this one starts, which is not where the others did

**The machine is partly known and its discs are not.** That is an unusual place
to open a platform checklist from, and it is why this document uses three marks
rather than one.

Four months of homebrew on this console, from late April 2026 — an [OPL3
synthesizer](https://github.com/vs-sr-dev/vis-synth), a [media
browser](https://github.com/vs-sr-dev/vis-fileviewer) and a native
[*Wolfenstein 3D* port](https://github.com/vs-sr-dev/vis-wolf3d) — produced a
great many real measurements about the *console*: its timers, its audio
hardware, its display path, its input, and a long list of things that do not work
the way the SDK says. None of it came from opening a retail disc. It came from
writing code, running it, and watching it fail.

| Mark | Means |
|---|---|
| **[N of 5]** | Measured on retail pressings. **Five are in hand and three are documented**; the denominator moves as more are opened. |
| **[authoring]** | Proven by writing code that runs on the machine. Real measurement, wrong direction — it says what the console does, not what a published disc contains. To date the "machine" has been MAME's VIS driver, not silicon; the console itself is genuinely scarce. |
| **[unverified]** | From the Tandy SDK documents, and not measured at all. |
| **[visPC]** | Measured on visPC, a from-scratch emulator that boots the real ROM independently of MAME. A second instrument, not silicon; where it and MAME disagree the document says so. *(First used for the PIT retraction in §6.)* |

**A mark is never promoted because nothing contradicted it.** An `[authoring]`
finding does not become `[3 of 3]` because it ought to hold on a retail disc.

The three-mark scheme is not bureaucracy. The `[authoring]` category has already
been wrong twice in ways only running code could reveal, and both corrections are
in the document in place, with the wrong version still visible: a **PCM DAC this
document recorded as absent** and that turns out to sit at `0x220`–`0x22f` behind
raw DMA channel 7, and a **display flag read as `NOWAIT` for a whole session**
that was `STRETCH 2X` the entire time.

## What it covers

| Section | |
|---|---|
| 1 | What the machine is — an 80286 running **Modular Windows in ROM**, so a title is a **Win16 NE application**, not a boot image; the two hard limits (`tlaunch` ignores `AUTOEXEC`, `LoadLibrary` raises "insert main disc") — **and a retail pressing that contradicts all of it, stated as a contradiction** |
| 2 | **`CONTROL.TAT`** — the vendor block, **84 bytes byte-identical across three unrelated discs**, naming the tool that wrote it (**`Maketat`**), its build version and its date, with the title field where the leftovers live |
| 3 | ISO 9660, and reading a disc that is really an uninstalled Windows install tree |
| 4 | Censusing the disc — including **two independent dates per pressing**, which no other platform here offers |
| 5 | The display path: nine documented `DVA` modes, one proven, **zero measured on retail**; GDI against DispDib; and the flag that was read wrong for a session |
| 6 | Audio: OPL3 at `0x388`/`0x389`, **the DAC this document said did not exist**, and ~~the PIT that runs at **≈596 kHz** so every constant borrowed from PC arithmetic is off by two~~ **the PIT that runs at 1.193 MHz after all — a retraction: the "half rate" was time discarded by a homebrew music scheduler** |
| 7 | The hand controller — virtual keys `0x70`–`0x79`, no `WM_KEYUP`, and why **`HC.DLL` in the import table detects a title that reads the controller** |
| 8 | The executables: NE headers, and an **import table that is a capability list, for free** — plus **what to do when the binary turns out to be MZ**, which is what the first documented disc shipped |
| 9 | Under 1 MB of DOS arena — the constraint every commercial title was also written under, and what it predicts about their discs |
| 10 | Baselines — **five rows, three of them filled from measurement**, and eight columns the documented discs made me want |
| 11 | Order of work — the machine half established, the disc half proposed |
| 12 | The hash lists — **three exist and all three crossed to zero**, and the byte-level comparison this section asked for finally ran: two discs' `WIN.INI` differ by **one byte** |

## Discs it is drawn from

**Three documented, two more in hand.** The other two have given up their
`CONTROL.TAT` (section 2) and nothing else. The full write-up for each lives in
the family index:
**[vis-gamelist-doc](https://github.com/vs-sr-dev/vis-gamelist-doc)**.

| Disc | Year | `Maketat` | What is known |
|---|---|---|---|
| **[Sherlock Holmes: Consulting Detective, Vol. I](https://github.com/vs-sr-dev/vis-sherlockholmes-doc)** | **1992** | **1(12) 31-Aug-92** | **ICOM Simulations. Documented end to end. 193 files, 445,760,838 bytes, and it contains no Windows executable at all — see the box in section 1** |
| **[Race the Clock](https://github.com/vs-sr-dev/vis-racetheclock-doc)** | **1992** | **1(12) 31-Aug-92** | **Mindplay / Methods & Solutions. Documented end to end. 3,625 files, 374,094,820 bytes, and it is the Win16 NE application section 1 always said a VIS title would be — cut thirteen days after the disc above, by the same tool build** |
| **[The Secrets of Hosea Freeman](https://github.com/vs-sr-dev/vis-thesecretsofhoseafreeman-doc)** | **1992** | **1(13) 9-Oct-92** | **Top Ten Software. Documented end to end. 1,161 files, 236,496,896 bytes. A treasure hunt through a New Bedford whaling house and museum, and the first pressing to ship a `.DLL`, to import `DISPDIB` and to carry 16-bit audio — cut thirteen days after the disc above, by the same mastering house, and the first documented disc on the later tool build** |
| Atlas of U.S. Presidents | 1992 | 1(12) 31-Aug-92 | Applied Optical Media. Title field claims `Ver. 1.0` |
| Bible Lands, Bible Stories | 1992 | 1(12) 31-Aug-92 | Context/InterMedia. **A retail pressing whose title field calls it a prototype demo** |
| Fitness Partner | 1992/93 | 1(13) 9-Oct-92 | Computer Directions. Title field says **`V.90`** — a pre-1.0 version number, shipped |

### And what the second disc did to this document

**It confirmed section 1 where the first disc contradicted it, and neither box
was deleted.** A note with one sample for and one against is in better shape
than a note with one sample, and the section says so instead of picking a
winner.

| | |
|---|---|
| §1, *a VIS title is a Win16 NE application* | **[2 of 5] confirmed.** `NE` at 0x400, Windows 3.10, `shell=rtc.exe` in the disc's own `SYSTEM.INI` |
| §2, the third field | **the correction is withdrawn and replaced.** This document's table put **two different fields in one column**: `fdiv` at `0x0B0` is on both documented discs, and what was tabulated is the **program list at `0x1A3`**. And the total length is **`463 + list length` on 5 of 5** |
| §2, the 84-byte block | **`[4 of 4]` → `[5 of 5]`** |
| §2, the ATTENTION statement | **2 of 2**, same `0xA0` non-breaking space |
| §7, *`HC.DLL` in the imports detects a controller-reading title* | **first retail confirmation.** 89 relocation fixups, exactly one by name: `HC` → `HCCONTROL` |
| §8, the NE method | **applies in full for the first time** — segments, imports, resources, strings, a `.DEF` description and six exported window procedures |
| §8, the `WIN87EM` trap | **a retail title imports it and does not ship it.** Either the ROM has it or the note is over-stated |
| §6, the DAC | **`port=220 channel=7 int=7` in a retail `SYSTEM.INI`** — this document's own three numbers, from the other direction |
| §9, the 1× budget | **`dwMaxBytesPerSec` = 153,600 on 1,208 of 1,208 files**, and **80.2861 % of the disc is copies of itself** |
| §3, the expectation list | **four sixths confirmed**, and **1,208 `.AVI`** where the list says `.FLI` and `.FLC` |
| new | a ROM module called **`TVUI`**, and three fingerprints of the **Meridian Data** mastering chain (§4) |

### And what the first disc did to this document

**It broke section 1 and section 8, and neither was rewritten.** The
contradiction is stated *as* a contradiction, in place, with the original text
intact, because an `[authoring]` finding about what the console *does* is not
falsified by what a publisher *shipped*. What the disc earned is a `[1 of 4]`
column, a fourth baseline row, and a named test for the next pressing. Those
`[1 of 4]` marks are left as they are; the second disc did not exercise most
of them.

| | |
|---|---|
| the 84-byte identity block | **`[3 of 3]` → `[4 of 4]`.** Four studios, four subjects, one block |
| the third field, read as `minwin <drive>` | ~~**corrected.** On the fourth disc it reads **`fdiv`** — no path, no drive letter. Three samples described a pattern and did not name a field~~ **— and that correction is itself withdrawn by the fifth disc, above** |
| the title field's "leftovers" pattern | **one disc weaker.** Three of four are now ordinary |
| §12 Q5, *how much of a disc is Windows?* | **closed: none of it.** 0 % Windows code; 0.0038 % Windows-format bytes |
| §5 Q2, *which `DVA` mode?* | **does not close.** That title never calls `EnterDVA`; it sets VGA mode 13h through the BIOS |
| §6 Q3, *does a title use the DAC?* | **half.** It ships 32.1420 % of itself as 22,050 Hz PCM — and names neither `0x220` nor `0x388` |
| §9, *expect the disc to be shaped by the memory limit* | **confirmed on every clause**, and it is this document's best prediction |
| two things §2 had never seen | an **authorisation statement**, and a **two-program launch list** — the strongest reading yet of what `CONTROL.TAT` is *for* |

## The result this repository already has

The leading **84 bytes of `CONTROL.TAT` are byte-identical on all five discs**:

```
Copyright (c) 1992 Tandy Corporation. All Rights Reserved.
md5 ed9bfc904220e409f04c0772f1797ff7   (first 84 bytes)
```

Five studios, five subjects, one block — written by Tandy's mastering tool
rather than by anybody who made a title, and it has now survived two discs from
outside the reference-title corner of the library. This is the VIS's answer to the CD-i
publisher's bumper and the Amiga CD `.TM` block, it is the platform's cheapest
identity check, and it cost one afternoon of comparing three small files.

**And the fifth disc closed the length question.** Every one of the five files
is `463 + the length of its NUL-terminated program list at 0x1A3`, exactly —
473, 473, 474, 474 and 483 — which replaces both the drive-letter explanation
this document carried and the correction the fourth disc offered. See section 2.

The same file also stamps **which build of `Maketat` pressed the disc, and
when** — and two builds six weeks apart are visible across five discs, four of
them sharing `1(12) 31-Aug-92`.
That is a mastering-chain fingerprint of exactly the kind section 3 of the Amiga
CD notes is built on: it dates the pressing process independently of whatever the
title claims about itself.

And it has already produced a leftover, in the field nobody reviews: **the retail
*Bible Lands* pressing describes itself as `Bible Prototype Demo`**, and the
retail *Fitness Partner* calls itself version `.90`.

### And what the third disc did to this document

**It confirmed section 1 a second time and showed that the confirmation is not
one thing.** Two Windows VIS titles, thirteen days apart, and they do not use
the same runtime.

| | |
|---|---|
| §1, *a VIS title is a Win16 NE application* | **[3 of 5] confirmed again — with two NE binaries, and the second is the platform's first `.DLL`.** And the two Windows discs share almost nothing else: `TVUI` on one and not the other, MCI strings on one and `waveOut` on the other, GDI on one and `DispDib` on the other |
| §2, the 84-byte block | **six of six by md5, and for the first time three of three *byte for byte*.** The first differing byte against *Race the Clock* is offset **84** exactly |
| §2, the length model | **`463 + list length` on 6 of 6**, and the sixth is the first prediction outside the 473..483 band it was fitted on: **486** |
| §2, `fdiv` at `0x0B0` | **3 of 3**, still unexplained |
| §2, the ATTENTION statement | **3 of 3** — it is a platform-wide stamp |
| §2, the twelve binary bytes | **the `2F` agreement is gone (`C1` here) — and byte 6 equals byte 8 on all three discs** |
| §4, the Meridian fingerprints | **`MD20` yes; the free-extent record read for the first time, at the address `MD20` names, with `114,952 + 517 = 115,469`; a fourth fingerprint found — a free-space bitmap sector with exactly 517 set bits.** And **the hundredths counter is not one**: 997 of 1,161 records carry a single value |
| §5, the display path | **the first retail `DISPDIB` import** — and open question 2 is deliberately left at *nine documented, one driven, zero observed* |
| §5, DIB orientation | **new: 546 of 546 bitmaps declare bottom-up and are stored top-down.** No arithmetic check can see it |
| §6, the DAC | **`port=220 channel=7 int=7` on a third disc**, plus the first 16-bit audio and the first retail binary to name `waveOutOpen` and `waveOutWrite` |
| §8, `WIN87EM` | **2 of 2, across two compilers** — Borland here, Microsoft C there |
| §9, the 1× budget | mean 0.6531×, **and the first single file to exceed 1×** at 1.1974× |
| §10, the baselines | **a third row, and three columns: moving-picture format, compression, and the undocumented ROM call each disc makes** |
| §12, the hash lists | **a third zero**, and **the byte-level comparison this section has asked for since before the first VIS pipeline** — two `WIN.INI` that differ by one byte at offset 132 |
| §11, the order of work | **a step 0: render one picture and play one sound and send them to somebody, before counting anything.** The third disc arrived unidentified and was identified in ten minutes that way |

Two new questions came with it: **what `INT 2Fh AH=81h` does** — a seven-byte
program in a retail launch list makes exactly one such call — and **why every
one of that disc's script files carries the Apple II ProDOS 8 QUIT code's
message table.**

## Contributing from a pipeline

When a title turns up something about the *format* rather than the title:

1. Add it to the relevant section here rather than to the title's repository.
2. **Respect the three marks.** `[unverified]` → `[authoring]` needs code that
   ran; `[authoring]` → `[N of 3]` needs retail discs. The two are not
   interchangeable and the whole value of this document is that it says which is
   which.
3. **Move the denominator.** When the fourth disc arrives, every `[3 of 3]`
   becomes `[3 of 4]` or `[4 of 4]` — re-derive the ones your disc exercises and
   re-declare the rest in place with a note. Two sessions of postponing a mark
   turn it into furniture.
4. If a finding contradicts what is written, **correct the text and say so in
   place.** This document already has two such corrections and both are more
   useful with the history attached than without.
5. Update the baseline table in section 10 and the order of work in section 11,
   and publish `notes/sha1-all.txt` for your disc (section 12).

State what is measured and what is inferred, and keep the measurements in the
document. Half of what makes a disc interesting is the list of things that are
measurably odd and not yet explained.
