# Chord Key Changer

Windows app for worship song chord charts:

- **Change Key** — changes the key of a chart (**PDF** or **Word .docx**) without touching fonts, colours or layout.
- **Make Chart** — builds a new chart in the house layout from lyrics + chord screenshots (Claude API reads the screenshots).

Available as a Windows exe and an **Android apk** — both on every release.

## Use
Full guide: [USER_GUIDE.md](USER_GUIDE.md)

1. **Drag the chord chart onto the window**, or click **Browse...**.
2. The **current key** is detected from the `Key:` line (or the file name, or the first chord as a fallback) and marked with a dot.
3. Click the new key under **Change to** (arrow keys work too).
4. **Convert...** → choose where to save (name is pre-filled, e.g. `F Key - Song.pdf`).

The window follows the Windows light/dark app theme and scales with per-monitor DPI.

Download the latest `Chord Key Changer.exe` from **[Releases](../../releases)**. First run: Windows SmartScreen may warn because the exe is unsigned → *More info → Run anyway*.

## Make Chart
Paste lyrics, add chord screenshots (drag-drop, **Add images…**, or **Paste image** after Win+Shift+S), enter a Claude API key once, **Read with AI**, check, **Create Word…**. Details and the chart text format: [USER_GUIDE.md §7](USER_GUIDE.md#7-make-chart-new-chart-from-screenshots).

## Chord spelling (house rule)
`C  C#  D  D#  E  F  F#  G  G#  A  Bb  B` — **Bb is the only flat**; Db→C#, Eb→D#, Ab→G#.

## What it changes
- Only chords on chord lines, plus the note in the `Key:` heading. A chord line is one made
  mostly of chords (`| C/G`, `Am7`, `(D/C)`); section labels (`Intro:`, `*Ending:`) and marks
  like `(4n)` don't count against it. Lyrics, titles, jianpu numbers and labels are untouched —
  the `A` of "We Wish You A Merry Christmas" stays an `A`.
- A PDF keeps a chord in several pieces — Word sets `C#m` as `C`, a raised `#`, and `m` — and
  splits ordinary words the same way (`C` + `hristmas`). Pieces are joined into words before
  anything is read as a chord, and the new chord goes back into the same pieces: the root stays
  full size and a raised sharp stays raised (`G#m` → `F#m`), or empties (`C#m` → `Bm`).
- A sharp or flat that is new in the target key (`E` → `F#`) is set the way the chart sets its
  others: in a chart with small raised accidentals it gets the same size and lift, read from the
  chart itself; in a chart that writes them inline it stays inline. The `Key:` heading stays plain.
- PDF: rewrites chord text, nudges following chords right if a chord gets wider (C→Bb), and fills in missing glyph widths (`b`, `#`) in the font's width table so nothing overlaps.
- If the chord font is an embedded subset missing a symbol, the app warns — convert the .docx instead.

## PDFs from Mac apps
PDFs written by macOS (`Quartz PDFContext` — Pages, Preview, Print to PDF) are laid out
differently from Word's and are handled on their own path:

- Each run sits in its own re-encoded font subset, so the character codes are not ASCII;
  the real text is read through the font's `/ToUnicode` map.
- Quartz breaks text even more freely than Word; the same word joining applies (see above),
  and a superscript extension like the `7` in `Em⁷` stays where and how it was.
- A subset only carries the glyphs the document already used, so a new key often needs a
  letter that is not in the file at all (`B`, `b`, `#`). Those chords are re-set in
  Helvetica — one of the 14 standard PDF fonts every viewer has, metrically identical to
  the Arial these charts use — so nothing needs embedding.
- Runs are positioned by the full graphics-state transform, since Quartz places some text
  by the `cm` around it rather than by its own text matrix.

## Build
Pure Go standard library, no dependencies.

```bash
# Windows exe (from any OS)
GOOS=windows GOARCH=amd64 go build -trimpath -ldflags "-s -w -H windowsgui" -o "Chord Key Changer.exe" .

# Command-line test harness (Linux/macOS)
go build -o chordkey .
./chordkey "G Key - Song.pdf" out.pdf F          # transpose
./chordkey chart song.txt "G Key - Song.docx"    # chart text -> Word chart
ANTHROPIC_API_KEY=... ./chordkey ai song.txt [lyrics.txt] shot1.png shot2.png
```

## Releases
**Every push to `main` is tested, built and published automatically** as its own release
(`build-<n>`), marked latest. The newest exe is always at
[Releases → latest](../../releases/latest).

To publish a named version as well, push a tag (either case works):

```bash
git tag v1.2.0 && git push origin v1.2.0
```

A failing `go test` stops the run before anything is published.

## Files
| File | Purpose |
|---|---|
| `gui_windows.go` | Windows window and custom-drawn UI, Open/Save dialogs (Win32, no libraries) |
| `chartui_windows.go` | Make Chart page: text box, screenshots, clipboard, Read with AI, Create Word |
| `chart.go` | Chart text parser and .docx writer (house layout) |
| `ai.go` | Claude API call (screenshots → chart text) and saved settings |
| `dib.go` | Clipboard bitmap → PNG |
| `android/` | Android app (Java UI) + `gobind/api.go` bridge; engine bound with gomobile |
| `transpose.go` | Chord transposition, key detection, PDF + DOCX conversion |
| `pdf.go` | Minimal PDF reader/writer (xref tables/streams, object streams) |
| `cli.go` | Command-line harness for testing on non-Windows |
