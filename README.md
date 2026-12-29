# Contingency 2027 — Convention Scenarios

Working repository for Tim Evans' games at **Contingency 2027**.

**Convention:** Contingency (Wyrd Sisters Games Club) · **Wed 27 – Sun 31 January 2027**
· Searles Leisure Resort, Hunstanton · five days of gaming
· Members-only event (£10/yr, £5 concession for GMs & volunteers)
· Advance game booking via **Warhorn**, with on-the-day sign-ups at the event
· Self-catering on-site accommodation, check-in from Mon 25 Jan

**GM commitment:** **twelve games** across fifteen slots (morning / afternoon /
evening, three per day). Friday morning, Saturday morning and Sunday evening are
deliberately clear.

---

## The Slate

| # | Day | Session | System | Game | PCs | Status |
|---|---|---|---|---|---|---|
| 1 | Wed 27 | Morning | CoC — **Gaslight** (1895) | [**THE PERPETUAL ORDER**](games/slot01-gaslight-the-perpetual-order/) | 4 | **v1.1 — pass 2 run, fixes pending** |
| 2 | Wed 27 | Afternoon | Blade Runner RPG | [**AFTERIMAGE**](games/slot02-blade-runner-afterimage/) | 4 | **Port — con-ready (source v3.6.0)** |
| 3 | Wed 27 | Evening | CoC — **Gaslight** (1894) | [**THE SIX O'CLOCK SITTING**](games/slot03-gaslight-six-oclock-sitting/) | 6 | **v2.1 — full rewrite for six, desk pass 1 applied** |
| 4 | Thu 28 | Morning | The Walking Dead Universe (modified) | [**BLACK SUMMER — Last Flight Out**](games/slot04-black-summer/) | 5 | **v1.1 — pass 2 run, fixes pending** |
| 5 | Thu 28 | Afternoon | **ALIEN RPG** — Cinematic | [**CONTINUOUS SERVICE**](games/slot05-alien-continuous-service/) | 5 | **v1.1 — pass 2 run, fixes pending** |
| 6 | Thu 28 | **Evening** | CoC — **Gaslight** (1896) | [**THE LONDON PARTICULAR**](games/slot06-gaslight-the-london-particular/) | 5 | **v1.1 — pass 2 run, fixes pending** |
| 7 | Fri 29 | Morning | — | *clear* | — | — |
| 8 | Fri 29 | Afternoon | CoC 7e — **1920s** | [**VIVA VOCE**](games/slot08-coc-viva-voce/) | 5 | **v1.1 — pass 2 run, fixes pending** |
| 9 | Fri 29 | **Evening** | **Vaesen** | [**THE CURIOUS CASE OF MR PARKER'S DIARY**](games/slot09-vaesen-mr-parkers-diary/) | 4 | **v1.1 — pass 2 run, fixes pending** |
| 10 | Sat 30 | Morning | — | *clear* | — | — |
| 11 | Sat 30 | Afternoon | Blade Runner RPG | [**PAPER CHILDREN**](games/slot11-blade-runner-paper-children/) — companion to AFTERIMAGE | 4 | **v1.1 — pass 2 run, fixes pending** |
| 12 | Sat 30 | **Evening** | CoC 7e — **modern** (1986) | [**CLOSING WEEKEND**](games/slot12-modern-closing-weekend/) | 6 | **v1.1 — pass 2 run, fixes pending** |
| 13 | Sun 31 | Morning | The Dee Sanction | [**THE FAVOUR**](games/slot13-dee-sanction-the-favour/) — sequel to *The Princes Bride* | 5 | **v1.1 — pass 2 run, fixes pending** |
| 14 | Sun 31 | Afternoon | **Outgunned** | [**PROVENANCE**](games/slot14-outgunned-provenance/) | 5 | **v1.1 — pass 2 run, fixes pending** |
| 15 | Sun 31 | Evening | — | *clear* | — | — |

> ### Desk playtest pass 1 — complete, and the fixes are applied, 2026-11-03
>
> **All twelve games have had a full desk pass** from the GM chair, with honest
> seeded dice and every rules claim checked against the book on disk, **and
> every finding has now been applied.** One document per game in its
> `playtest/` directory; findings that cross games, and a record of what the
> fix pass did, are in
> [`docs/playtest-slate-findings.md`](docs/playtest-slate-findings.md).
>
> **The headline from the pass:** the cases were sound — the player-hat ledgers
> ran 7 to 9 out of 10 — and **the defects were concentrated in the system
> crash-course block**, which was materially wrong or incomplete in nine of the
> eleven written scenarios. They were paragraph fixes, and several were copied
> from a sibling file already correct in this repo. Two standing rules
> questions were closed on the way: **The Dee Sanction's step die and Falter**,
> and **Outgunned's success ladder**.
>
> **What the fix pass changed, slate-wide:**
> - **The Call of Cthulhu critical/fumble band** in all five CoC games: 01 is a
>   critical, 100 always fumbles, and 96–00 fumbles only under skill 50.
> - **Fifteen minutes bought back in every game**, almost always out of Act
>   Two, with each scenario's own cut list promoted from contingency to printed
>   default. Nine games now plan 3:15–3:20 against the 3:30 budget instead of
>   committing the whole allowance; **slots 12 and 14 moved their hard stop
>   earlier than the house 2:45**, because their final acts are forty and
>   thirty-five minutes.
> - **Two broken mechanic vocabularies rebuilt from the books** — slot 11's
>   Blade Runner block (which described a dice-pool game) and slot 13's Dee
>   Sanction block and all six of its mechanic tags (which named nothing in the
>   game).
> - **Two scaffold pregen files written** (slots 11 and 13) and **six missing
>   survivor agenda cards** (slot 5).
> - **Fixes pushed upstream** to `slaguru666/Continuum2026` as **AFTERIMAGE
>   v3.6** — advantage/disadvantage, Close Combat, and a frontmatter version
>   that had been wrong since v3.3 — which fixed slots 2 and 11 at once.
>
---

> ### Desk pass 2 — the stress re-runs, 2026-11-03 *(findings written, fixes not applied)*
>
> A stress re-run of **each game's weakest act**, with the act taken from each
> pass-1 document's own *next pass* line rather than chosen fresh — and slot 2
> given a **port verification** instead, because re-playtesting a Continuum
> scenario with six playtest documents of its own would be re-testing finished
> work. **Forty-eight fixes, eleven of them critical, all left for a separate
> pass with a version bump.** Full write-up: `docs/playtest-slate-findings.md`
> §10.
>
> **The good news first: timing is fixed.** Every act measured fits — slot 9's
> Act Two came in at 62 of 70 against pass 1's "over by 5–15 with no slack",
> slot 13's at 66 of 75, slot 14's at 70 of 75, slot 12's Act Three at 38 of
> 40, and slot 1's 80-minute Act Two was absorbed by the new cushion to land
> the session at 3:20. Pass 1's finding 1 is answered. **Three timing problems
> remain and all three are rates, not lengths:** slot 4's LINE empties in four
> minutes of a thirty-minute act, slot 11 has no room for the V-K it forbids
> blocking, and slot 12's hard-stop path lands to the minute with no slack.
>
> **The pattern of the pass, in seven of the twelve games: a pass-1 fix landed
> where it was written, not where it is played.** Slot 3's new FLASH beat has
> no addressee at four or five players; slot 8's Dean was added to the vote
> arithmetic and never to the act he votes in; slot 13's revived Favour lives
> in the scene the scenario cuts first; slot 14's *"2:40 everywhere below"*
> left GM ESSENTIALS, which is above it, still saying 2:45; slot 6's newly
> scheduled reunion collides with a Countdown row the file already carried;
> slot 2's rename reached the source and none of eleven generated files. **A
> fix is finished when every place it is played from agrees with it.**
>
> **And the four-player designed table is where v1.1 breaks** — seven games
> produced findings that exist only there. Pass 1 *ran* at four; pass 1's
> fixes were written against the six-player text.
>
> **Six asserted figures were independently re-measured and all six hold**,
> including slot 1's Sanity budget (3/4/5/6 against "best 3, worst 10, typical
> 5") and slot 3's re-derived session clock, which reproduces to the minute.
> **One rules question is deliberately unresolved:** slot 9's Fear die bonus is
> stated two different ways in two of its own files, and the Vaesen core book
> is not on disk — it needs p. 68 read before either reading is applied.
>
> **Still to do:** apply pass 2's forty-eight fixes, then **pass 3** (player
> chair, contrarian). Nothing has yet been tested at **six players**, and five
> things now wait on that table: slots 3, 6 and 8 at six, slot 4's crowd cards
> in a real hand, and slot 8's viva, which its own resolved question asks for.

**The shape of the slate:** **nine systems across twelve games** — three Cthulhu
by Gaslight, one 1920s Call of Cthulhu, one modern-day Call of Cthulhu, two
Blade Runner, and one each of The Walking Dead Universe, ALIEN, Vaesen, The Dee
Sanction and Outgunned. It is the broadest slate the convention has had and the
most expensive to prepare: five of the twelve are now the only game on the slate
in their system, so nothing shares a rules refresher.

The three Gaslight games are deliberately not three of the same thing: **The
London Particular** is mobile and outdoors across a whole city, and the other
two are each a single room or site.

## The Games

The advertising copy, in full. Also available as a **printable A4 flyer**
([PDF](docs/Contingency-2027-flyer.pdf) · [HTML source](docs/one-page-flyer.html)),
as a **plain-text one-pager** to paste anywhere
([`docs/one-page-simple.txt`](docs/one-page-simple.txt)), and as **30-second
trailers** — each game × 16:9, 9:16 and 1:1 — hosted at
[https://web.oneoffgames.com/trailers/contingency-2027/](https://web.oneoffgames.com/trailers/contingency-2027/) and linked
from each entry in [the Warhorn blurbs](docs/warhorn-blurbs.md).

*This section is generated from the plain-text one-pager — edit that, then run
`python3 tools/sync_onepager.py`.*

<!-- one-pager:start -->

### THE PERPETUAL ORDER
*Cthulhu by Gaslight (1895) · Wed morning · 4-6 players*

A banker's order has paid the rent on vault 114 at a Wapping bonded wharf every quarter since 1794. The wharf was built in 1829. The order has never missed a payment, nobody at the bank has ever met the man who signs it, and nobody has ever opened the door. Today the padlock comes off.

### AFTERIMAGE
*Blade Runner RPG · Wed afternoon · 4 players*

Los Angeles, 2037. A memory designer is dead and Rep-Detect has the case with a whisper attached: rogue replicant. Somebody wanted you to hear that word before you ever saw the room. Nobody here gets to be right. You only get to decide who pays.

### THE SIX O'CLOCK SITTING
*Cthulhu by Gaslight (1894) · Wed evening · 6 players*

You have caught eleven fake mediums, and Mrs Veale will not be difficult. She isn't. Every trick in her house has been broken since September. The tricks are still happening, and tonight a lonely old man is going to ask one of them home.

### BLACK SUMMER: LAST FLIGHT OUT
*Walking Dead Universe · Thu morning · 4-6 players*

New York, six weeks after the fall. The army's last plane leaves a Brooklyn airfield at dawn and boarding needs a stamped chit with your face on it. There are three chits, and there are more of you than that. The queue at the far end is longer than anybody wants to think about.

### CONTINUOUS SERVICE
*ALIEN RPG · Thu afternoon · 4-6 players*

The ore hauler Keelson stopped answering eleven years ago. Your tug has the salvage contract: board her, verify the manifest, rig the tow. The manifest verifies. So does the payroll - forty-one crew, all clocked in, wages accruing since 2175, every shift paid without anyone once asking why. Somebody aboard is still filing the timesheets.

### THE LONDON PARTICULAR
*Cthulhu by Gaslight (1896) · Thu evening · 4-6 players*

Four people have died in four weeks, each on a night of thick fog, each found out of doors with no wound on them. Nothing connects them - not trade, not street, not parish, not kin - and the only office in London that keeps a record of where the fog lay is the Meteorological Office. Tonight's forecast is the worst of the winter, and it will not lift before dawn.

### VIVA VOCE
*Call of Cthulhu, 1920s · Fri afternoon · 4-6 players*

Miskatonic University, March 1927. A doctoral thesis of four hundred and six pages on the drainage of the Miskatonic valley. Three examiners have read it: one is in the Sanatorium and will not stop writing, one has gone deaf to a single specific sound, and the third is perfectly well, which is the one that should worry you. The viva is at three o'clock, and the committee must vote.

### THE CURIOUS CASE OF MR PARKER'S DIARY
*Vaesen · Fri evening · 4-6 players*

The Mythic North, February 1901. A sawmill parish in northern Sweden, in the fortnight of the year when the lake is thickest, and a diary whose last twenty pages are in Mr Parker's hand. He has been dead for four months.

### PAPER CHILDREN
*Blade Runner RPG · Sat afternoon · 4 players*

A records clinician is dead on her own floor with fourteen years of immaculate filing around her. Her killer will not be difficult, and you will have a name by evening. It is what she filed that you will not be able to give back.

### CLOSING WEEKEND
*Call of Cthulhu, modern rules, 1986 · Sat evening · 4-6 players*

Camp Loon Point, Saturday 6 September 1986. The campers went home on Monday, the camp has been sold to a developer, and on Tuesday the bulldozers come for the boathouse. The counsellors stayed behind to close the cabins and have one last night at the lake. This is a slasher and it is played like one: the phone line turns out to be cut rather than down, the wagon will not start, and you should expect to play more than one character.

### THE FAVOUR
*The Dee Sanction · Sun morning · 4-6 players*

Six months ago you left a witch finder at a crossroads with a list in his hand: three villages where the evidence did not add up and the verdict came anyway. Dee took the list. Now Garratt has called in the favour, and what he wants is one name cleared - a woman he hanged in 1581 on evidence he was paid to believe.

### PROVENANCE
*Outgunned · Sun afternoon · 4-6 players*

Aragon, Spain, October 1938. The Ebro front is collapsing, and a German survey column with Condor Legion papers has spent nine days in a dry riverbed sixty kilometres behind the line. They are not digging anything up. They have brought something with them - a twelfth-century reliquary, bought from a Vienna auction house in 1932, with an export licence, a bill of sale, and a provenance file proving it was looted from this valley by Napoleon's quartermasters in 1811. They are putting it back, and they are entirely within their rights.

<!-- one-pager:end -->

---

### Linked games

- **AFTERIMAGE** (Slot 2) and **PAPER CHILDREN** (Slot 11) share one set of four
  pregens, sheets, portraits and the chase quick-reference. They are separate
  cases in the same city and can be played in either order, or singly.
- **THE FAVOUR** (Slot 13) is a sequel to *The Princes Bride* (Continuum 2026)
  and reuses its seven agents. It stands alone for anyone who missed it.

### Parked

[`archive/`](archive/) holds ten games cut as the slate changed, plus the DEAD
AIR trilogy bible: *Another Bloody Treasure Map* (VANITY), *The Protestant Wind*
(the second Dee Sanction), *The Last Fix* and *The Sky Ride* (both Pulp), *The
New Light* (the fourth Gaslight), **all three DEAD AIR games**, and the pointer
to *CLEAN GROUND* (The Custodians / RingBRP, whose scenario lives in the RingBRP
system repo and was never copied here).

**DEAD AIR is off the slate** as of 2026-10-25 — the 1946/1962/2027 Call of
Cthulhu trilogy that held the three evening slots. All three outlines and the
trilogy bible are intact in `archive/` and could return to Slots 7, 10 and 15,
though not as three consecutive nights.

*The Curious Case of Mr Parker's Diary* came **back** from `archive/` in the
same revision and now holds Friday night.

---

## Repository Map

| Path | What it is |
|---|---|
| [`docs/one-page-flyer.html`](docs/one-page-flyer.html) | **Advertising one-pager** — print A4 portrait, or use the rendered [PDF](docs/Contingency-2027-flyer.pdf) |
| [`docs/one-page-simple.txt`](docs/one-page-simple.txt) | **Plain-text one-pager** — one paragraph per game. Paste anywhere |
| [`docs/schedule.md`](docs/schedule.md) | Slot grid, running times, day-by-day GM load, prep deadlines |
| [`docs/warhorn-blurbs.md`](docs/warhorn-blurbs.md) | Player-facing, spoiler-free pitches for Warhorn submission |
| [`docs/production-tracker.md`](docs/production-tracker.md) | Per-game status: scenario, pregens, handouts, art, playtest, print |
| [`docs/house-standards.md`](docs/house-standards.md) | The house one-shot format this repo is written to |
| [`tools/trailers/`](tools/trailers/) | Trailer generator, twelve procedural backdrops, one spec per game — see its [README](tools/trailers/README.md) |
| [`tools/sync_onepager.py`](tools/sync_onepager.py) | Regenerates this README's **The Games** section from the plain-text one-pager |
| [`tools/scaffold_scenarios.py`](tools/scaffold_scenarios.py) | Creates the folder shape and primes the scenario + pregen files from each game's outline. Never overwrites; safe to re-run |
| `promo/` | Rendered trailer masters, 36 files, plus `promo/web/` encodes. **Gitignored** — rebuild from spec |
| [`tools/web_encodes.sh`](tools/web_encodes.sh) | 720p web encodes for hosting — the masters are ~30 MB each |
| — | Trailers are served publicly from [https://web.oneoffgames.com/trailers/contingency-2027/](https://web.oneoffgames.com/trailers/contingency-2027/) |
| `games/slotNN-<slug>/` | One folder per game — see the per-game README |

### Per-game folder shape

```
games/slotNN-<slug>/
  README.md                 status line, file index, remaining prep
  scenarios/                the scenario document(s)
    art/                    scenario illustrations
  characters/               pregens + print-ready sheets
    art/                    portraits
  handouts/                 player-facing props
  reference/                GM quick-reference screens
  playtest/                 desk playtest logs and fix lists
  gm-utility/               GM console modules
  print/                    generated PDFs
```

Directories are created as their content is written; every game starts with a
`README.md` and a scenario outline.

---

## Status

**Every game on the slate is written.** Eleven scenarios were taken from outline
to **v1** on 2026-11-02; the twelfth (AFTERIMAGE) was already convention-ready
and ports. Each v1 is self-contained — a GM holding only the scenario file can
run the game — supersedes its outline, resolves that outline's open questions in
a dated block, and records the new questions that writing it raised.

**v1 means runnable, not playtested.** Nothing on the slate has been through a
desk playtest yet, and the house standard is that a scenario is not
"convention-ready" until it has survived one inside the time budget. That is the
next stage of work, not a caveat on this one.

Pregen rosters exist for the nine games that need new sheets; slots 2, 11 and 13
port theirs. Art is **complete: 46 of 46 assets**, generated from
[`tools/art_queue.tsv`](tools/art_queue.tsv) via `tools/gen_art.sh`, which is
idempotent and can be re-run to fill gaps. Every game that takes art has its
full set. Note for anyone adding prompts: the word **`bare`** silently kills a
Midjourney job — the filter matches substrings, returns no refusal, and the
bridge just times out after 30 minutes. It cost seven assets here, as did
"four **abreast**". Use *leafless / empty / open* instead. **Slots 1 and 3 are art-free by design** — the two
Gaslight single-location games are the slate's ballast, their queue rows are
commented out, and the seven images generated for them in error on 2026-11-02
were deleted.

See [`docs/production-tracker.md`](docs/production-tracker.md) for the order and
the deadlines, and `docs/schedule.md` for how the load is meant to be survivable.

---
*Private convention play materials — not for sale or distribution. All game
systems are the property of their respective publishers.*
