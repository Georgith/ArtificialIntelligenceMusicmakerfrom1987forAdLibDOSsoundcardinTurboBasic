# Comments on AIMUS-I.BAS (Georgith/ArtificialIntelligenceMusicmakerfrom1987forAdLibDOSsoundcardinTurboBasic)

Read the whole 1217-line file. Notes below are split into: what the program actually is, what still holds up, real bugs (several of which explain why it "didn't sound good"), and what the genetic-algorithm version would have needed.

## 1. What the program actually is

Three layers:

1. **Driver layer** — every `SUB` with a `REG BX,n` + `CALL INTERRUPT &H80` pair is a call into the resident Ad Lib music driver, with the function number in BX: 0 = version, 1 = register a status byte address, 2 = load instrument bank, 3 = system clock reset value, 4 = music clock rate, 6 = play, 7 = stop, 8 = reset driver. That's the whole driver API surface, wrapped one-sub-per-function.
2. **Data-passing layer** — `MUSICLOC` / `INSLOC` read the TurboBasic *string descriptor* (`VARPTR`/`VARSEG`, `PEEK` of length low/high and offset low/high) and hand the raw segment:offset of the BASIC string to the driver, which then reads the song out of BASIC's own string space. No copy, no temp file.
3. **Generator + editor layer** — `MAKESONG` (stochastic composer), `INSTRUMENT` (live OPL2 patch editor), `MODISONG` (live song-parameter editor).

**One README correction:** there is no inline assembly in this file. It's all `REG`/`CALL INTERRUPT` — TurboBasic's register-level interrupt interface, which is arguably more interesting, since you're setting up the register block from BASIC and trapping into a resident driver. (The `INT 80h` entry point for the Ad Lib driver is what the code implies; I haven't verified it against Ad Lib's docs.)

## 2. What holds up well, 38 years later

- **The 16-byte instrument packing in `SUB INSTRUMENT` (lines ~926-943) is correct.** It matches the CMF/SBI instrument layout byte for byte: modulator AM/VIB/EG/KSR/MULT, carrier same, mod KSL/TL, car KSL/TL, mod AR/DR, car AR/DR, mod SL/RR, car SL/RR, mod WS, car WS, FB/CNT, then 5 pad bytes. The bit shifts are right too (`&B1000000*KSL` gives bits 6-7 because KSL maxes at 3; `&B10*FB + CNT` puts feedback in bits 1-3 and connection in bit 0). This is the genuinely register-level part of the program and it's accurate.
- **The zero-copy string-descriptor trick** is the good kind of 1988 hack: you sidestep any buffer, any file, and any 64 KB copy by telling the driver where BASIC already put the bytes. It's also the scariest thing in the program — if TurboBasic compacts string space between `MUSICLOC` and `PLAYER`, the driver plays whatever moved into that address. The `CALL MUSICLOC` immediately before `CALL PLAYER` in both editors is the right defensive ordering, so you clearly knew.
- **Data-driven UI.** `TASKARRAY%`/`TASKNAMES$` and `SONGPARMS%`/`SONGPARMS$` hold max value, current value, and screen row/column per parameter, all loaded from `DATA`. The editor loop is then generic: arrows walk the table, up/down clamp against per-item max, and the item repaints itself at its own coordinates. That's a table-driven property editor — the same shape as a modern synth-patch UI — in about 40 lines of BASIC.
- **Retrigger-on-edit.** Both editors re-send the instrument bank and replay a test note on *every* parameter change (`X$="H" OR "P" OR ...`), with a Del-key toggle to suppress it. Immediate audible feedback while tweaking an envelope is exactly the right interaction design, and it's the same thing hardware editors did years later.
- **The hierarchical generator** (note -> minipattern -> pattern -> song, each level with a min/max count randomized per song) is a sensible stochastic grammar, and the 4-byte event encoding means every pattern string is naturally aligned to note boundaries.

## 3. Bugs — the ones that explain why the music was bad

These are worth calling out because the README blames the output on "random note frequencies without regard for chords." That's true, but the code is fighting itself in several places on top of that.

### 3a. The sharps/flats filter is inverted (`MAKESONG`, lines 716-721)

```
CATCH% = NOTE% MOD 12
IF SHARPS%<>1 AND (CATCH% = 2 OR CATCH% = 4 OR CATCH% = 7 OR CATCH% = 9 OR CATCH% = 11) THEN GOTO NOFLATS
```

With MIDI numbering, pitch class 0 = C, so the naturals are {0,2,4,5,7,9,11} and the black keys are {1,3,6,8,10}. The test rejects {2,4,7,9,11} — i.e. it **throws away D, E, G, A and B and keeps C, C#, D#, F, F#, G#, A#**. So with "SHARPS? = no" you get a chromatic/black-key soup instead of a diatonic scale. The intended test is `CATCH% = 1 OR 3 OR 6 OR 8 OR 10`. This one line is probably the single biggest contributor to the atonal result, and it's a two-character-per-term fix.

Related: `GOTO NOFLATS` is an unbounded retry loop. Set PITCHDEVIATION to 0 (the UI allows it) on a rejected center note and the program hangs.

### 3b. `INITSONG`'s documented defaults never reach the array

`SUB INITSONG` assigns `CLOCKSPD%=96`, `TEMPO%=120`, `CENTERNOTE%=44`, `MAXCHAN%=15`, `MINCHAN%=12`, `MAXPATTERNS%=6` ... — 22 carefully commented values, all into **local variables that are never written into `SONGPARMS%`**. What actually ends up in the array is the loop at lines 249-253: every parameter gets max 127 and current value **5**, with only items 7 (centre note) and 9 (strike force) overridden to 64.

Consequences with a fresh start:
- `MAXCHAN% = MINCHAN% = 5`, so `CHANNEL% = INT(RND*(5-5)+5)` is **always channel 5** — every note plays on one channel, no polyphony, despite the whole point of the Ad Lib board. The intended 12-15 range is also the one that matches the rhythm-mode percussion channels the song header selects.
- `MAXPATTERNS% = MINPATTERNS% = 5`, `MAXMINIPATS% = MINMINIPATS% = 5`, etc. — every min/max pair collapses, so `INT(RND*0 + 5)` removes *all* structural variation. The song is 5 patterns chosen from 5 identical-length candidates, and the "slight variations" the README describes can't happen.

Fix is mechanical: store each initial value into `SONGPARMS%(n,4)` (and a real per-item max into `(n,1)`) instead of into a local.

### 3c. Rhythm parameters are computed and discarded (`MAKESONG`, lines 725-732)

`NOTELENGTH%` is calculated from CLENGTH/LENGTHDEVIATION and then never used. Every event is emitted with a hardcoded delta of 3:

```
CHR$((3)AND &B01111111)+CHR$((&H90)+CHANNEL%)+CHR$(NOTE%)+CHR$(STRIKE%)
+CHR$((3)AND &B01111111)+CHR$((&H90)+CHANNEL%)+CHR$(NOTE%)+CHR$(0)
```

So every note is exactly 3 ticks long with a 3-tick gap — a metronome. `FRONTDELAY`, `BACKDELAY`, `CLENGTH`, `LENGTHDEVIATION`, `CLOCKSPEED` and `TEMPO` are all read out of the array at the top of `MAKESONG` and then unused; actual tempo only ever changes via PgUp/PgDn (`HZ%` -> driver function 4). Uniform rhythm on one channel with a chromatic pitch set is going to sound bad no matter how good the pattern grammar is — the melody generator was never the main problem.

### 3d. `MAXPATSNOTES` typo (line 710)

```
PATSNOTES%=INT(RND*(MAXPATSNOTES-MINPATSNOTES%)+MINPATSNOTES%)
```

`MAXPATSNOTES` (no `%`) is a *different*, never-assigned single-precision variable = 0. So the expression is `RND*(0-5)+5`, i.e. 0-5 notes per minipattern instead of 22-25. Classic BASIC sigil bug, and it silently shrinks every pattern by ~5x.

### 3e. `MAKESCALE` throws away the scale it just built (lines 433-451)

The nested `FOR TY` / `FOR SCALE = 20 TO 120 STEP 10` loop appends a full ascending scale to `MUSIC$`, adds the end-of-track meta event, and then line 450 does:

```
MUSIC$=CHR$(1)+CHR$(&HC0+1)+CHR$(1)
MUSIC$=MUSIC$+CHR$((3)AND &B11111110)+CHR$((&H90)+1)+CHR$(60)+CHR$(120)
```

`=`, not `+=`. So `SCALE$` is only ever a program change plus a single middle-C — the test "note" everywhere in both editors. That's arguably fine as a patch-audition tone, but the scale code above it is dead, and the `SUB` name and the `PRINT "MAKING SCALE"` are now lying. Worth a comment either way.

### 3f. Smaller ones

- **Off-by-one in pattern selection:** `INT(RND*(MINIPATS%-1)+1)` and `INT(RND*(PATTERNS%-1)+1)` can never return the last element. Should be `INT(RND*MINIPATS%)+1`.
- **Delta mask inconsistency:** `MAKESONG` masks deltas with `&B01111111` (correct for a CMF variable-length quantity), `MAKESCALE` uses `&B11111110`, which clears bit 0 and would turn a delta of 3 into 2. Harmless as written, wrong if the constant ever becomes a variable.
- **Empty song playable in `MODISONG`:** pressing Ins sets `MUSIC$=SONG$` unconditionally. `SUB INSTRUMENT` guards the same path with `IF SONG$="" THEN CALL MAKESONG`; `MODISONG` doesn't, so Ins before `*` sends a zero-length string to the driver.
- **`SONG$` has no end-of-track event.** The `&HFF &H2F` terminator is commented out at lines 777-778, so the driver's end detection depends on running off the string.
- **Help screen key mismatch:** `SUB HELPER` advertises "Hit HOME to return" but its exit test is `Right$(s$,1)<>"K"` — that's the LEFT arrow; HOME is `"G"`. Also the only way *into* help is `Right$(s$,1)=";"` (F1), which the main menu never mentions.
- **`READ`/`DATA` coupling:** `INITINST` and `INITSONG` share one global DATA pointer and each consumes exactly its own block, so correctness depends entirely on `CALL INITINST` preceding `CALL INITSONG` and on every count matching. I checked the counts — 29 triples, 29 names, 29 position pairs, 24 song names, 24 position pairs, all exact — but one `RESTORE label` per sub would make it robust instead of lucky.
- **Dead-code markers:** `%COMPILE = 0` + `$IF %COMPILE ... $ENDIF` fences off the entire CMF-file reader (`ACTION:` through `ENDDER:`) — including the only code that ever *polls* `MSTATUS%`, whose address the live program still registers at startup. `CLOSE #1` at `endd:` also refers to a file the live path never opens. And yes, `bullshit=bullshit+1` with its empty `FOR tsx` loop is still in the shipping path.
- **Defaults for TL are 0 (`INITINST`, line 149):** items 12 and 14 are forced to 0 while everything else defaults to max/3. Total level 0 is *maximum* volume on OPL2, so the default patch starts as loud as possible on both operators.

## 4. On the genetic-algorithm plan

The architecture is already most of the way there, which is the interesting part historically:

- `PATTERN$()` and `MINIPATT$()` are variable-length strings of fixed 4-byte events. Crossover is therefore trivially safe at any multiple of 4 — no need for a separate genome representation, the phenotype *is* the genome. That's a nicer property than most GA-music code has.
- Mutation operators fall out naturally: perturb the note byte (+/- a scale step), the velocity byte, or the delta byte; duplicate/drop a minipattern; swap two minipatterns in a pattern.
- What's missing is only the outside loop: (a) persistence — nothing ever writes a pattern pool to disk, so every `*` press starts from scratch and there is no population; (b) a fitness store — no array or file holds the user's keyboard rating per pattern; (c) selection. With `DATA`-free file I/O already demonstrated in the dead CMF block, all three were within reach of the 1988 code.

If the goal is to make it evolve as originally intended, the minimum honest path is: fix 3a/3b/3c/3d so the *generator* produces musically distinguishable candidates at all (otherwise selection has nothing to select on), then add a pattern pool file plus a rating keystroke.

## 5. If you want to run it

TurboBasic 1.0 in DOSBox will compile this, but nothing will play without an Ad Lib driver TSR providing the `INT 80h` service — DOSBox emulates the OPL2 *chip*, not Ad Lib's software driver. Two options: (a) find the original Ad Lib `SOUND.COM`-era driver TSR, or (b) replace the seven `CALL INTERRUPT` subs with direct OPL2 port writes (`&H388`/`&H389`) and drive the sequencer from BASIC timing, which loses the driver's clock but works on any OPL2 emulation. Option (b) is also the version that would port cleanly to Python + an OPL emulator if you ever want the "converted to run on other systems" treatment you mention in the solar-system repo README.
