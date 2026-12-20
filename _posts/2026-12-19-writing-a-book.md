---
layout: post
title: re:teatteri - writing a book
subtitle: generating a book
tags:
  - re-teatteri
  - book
  - pdf
  - epub
  - powershell
comments: false
cover-img: /assets/pics/cover/e1024/e-IMG20241217120758.jpg
thumbnail-img: /assets/pics/thumbnail/e384-direct/lattiamiljoo.jpg
published: true
---

# Generating a book with PowerShell

Imagine moving chapter seven to the beginning of a book. How many files would you have to rename? With the arrangement below, you move one line in the file that lists the chapters. The draft, illustrations and research all keep their names.

This guide borrows the working habits of this project. The first exercise builds a small book in a **new folder**. The last section explains how to build the book in this workspace.

## Find your way around PowerShell

Open a folder in File Explorer, type `powershell` in the address bar and press Enter. Run these commands one at a time.

~~~powershell
Get-Location
Get-ChildItem
Get-ChildItem -Directory
Get-ChildItem -File -Filter '*.ps1'
Get-Command pandoc
~~~

The first command tells you where you are. The next three show everything visible, just the folders and just the PowerShell scripts. If the last command cannot find Pandoc, install Pandoc and reopen PowerShell before building the EPUB.

Use `Set-Location -LiteralPath 'D:\My Books\First Draft'` to change folders. Quotes keep a path with spaces together. A single dot means the current folder, two dots mean its parent and `.\` at the start of a script name tells PowerShell exactly where to look. Press Tab to complete a partially typed name.

## Give each file a home

Here is a starting layout for a novel, biography or technical handbook. Add folders as you need them.

~~~text
MyBook/
  README.md                 How to build the book and what needs attention
  main.tex                  Reading order and shared typesetting choices
  build-epub.ps1            Repeatable export command
  input/                    Original notes, scans and imported drafts
  research/arrival/         Sources and open questions for one chapter
  continuity/               Agreed names, dates, terms and decisions
  guidelines/               Spelling, voice and formatting conventions
  book/
    chapters/arrival.tex    The chapter you edit
    front/                  Title page, preface and acknowledgements
    back/                   Notes, bibliography and appendices
  assets/                   Cover artwork, illustrations and diagrams
  output/                   Generated editions
~~~

Keep the originals intact. If an editor asks why you changed a date, you should be able to open the source and the draft side by side. Keep unanswered questions in research until you have a reason to settle them.

Choose a short, stable name such as `arrival`. Use it again for `research/arrival/` and `assets/arrival/`. For a chronological book, a date such as `2026-03-04` sorts naturally. Add a short suffix if two chapters share a date. Avoid chapter numbers in filenames when the order is still changing.

## Make a two-chapter EPUB

Start in a parent folder where you want to create a new project. Run the following blocks in order in the same PowerShell window. The example uses LaTeX source files and Pandoc. You can make this EPUB without installing a PDF typesetting system.

~~~powershell
$root = New-Item -ItemType Directory -Path '.\MyBook' -ErrorAction Stop
Set-Location -LiteralPath $root.FullName
$folders = 'input', 'research/arrival', 'continuity', 'guidelines',
           'book/chapters', 'book/front', 'book/back', 'assets', 'output'
New-Item -ItemType Directory -Path $folders
~~~

If `MyBook` already exists, stop and choose a fresh name. The next commands write files. `Set-Content` replaces existing text, so run this part only once in the new project.

~~~powershell
@'
\chapter{Arrival}
The first train arrived before the station had a name.
'@ | Set-Content -LiteralPath '.\book\chapters\arrival.tex' -Encoding UTF8

@'
\chapter{The timetable}
The printed timetable gave the journey as forty minutes.
'@ | Set-Content -LiteralPath '.\book\chapters\timetable.tex' -Encoding UTF8

@'
\documentclass{book}
\begin{document}
\input{book/chapters/arrival.tex}
\input{book/chapters/timetable.tex}
\end{document}
'@ | Set-Content -LiteralPath '.\main.tex' -Encoding UTF8
~~~

The markers `@'` and `'@` enclose a block of literal text. Keep the closing marker at the start of its line. This is handy for LaTeX because PowerShell leaves dollar signs in the manuscript alone.

Try a single export before saving a script.

~~~powershell
pandoc main.tex --from=latex --to=epub3 --toc --metadata='title:The First Train' --output=output/sample.epub
if ($LASTEXITCODE -ne 0) { throw 'Pandoc could not build the book.' }
Invoke-Item -LiteralPath '.\output\sample.epub'
~~~

The last line opens the book in the default EPUB application, if one is registered. Check that both chapters appear in the contents. Swap the two `\input` lines in `main.tex` and export again to see how the order changes.

## Save the routine in a script

Save the following code as `build-epub.ps1` alongside `main.tex` in **MyBook**. Change the title and author. If you have a cover, put it in `assets/cover.png`. The script also works without artwork.

~~~powershell
$ErrorActionPreference = 'Stop'
Push-Location -LiteralPath $PSScriptRoot
try {
    New-Item -ItemType Directory -Path 'output' -Force | Out-Null
    $stamp = Get-Date -Format 'yyyyMMdd-HHmmss'
    $destination = "output/MyBook-$stamp.epub"
    if (Test-Path -LiteralPath $destination) { throw "Already exists: $destination" }
    $options = @(
        'main.tex'
        '--from=latex'
        '--to=epub3'
        '--toc'
        '--metadata=title:The First Train'
        '--metadata=author:Alex Smith'
        '--metadata=lang:en-GB'
        "--output=$destination"
    )
    if (Test-Path -LiteralPath 'assets/cover.png' -PathType Leaf) {
        $options += '--epub-cover-image=assets/cover.png'
    }
    & pandoc @options
    if ($LASTEXITCODE -ne 0) { throw "Pandoc failed with exit code $LASTEXITCODE." }
    Get-Item -LiteralPath $destination
} finally {
    Pop-Location
}
~~~

Run `.\build-epub.ps1` each time you want a reading copy. The timestamp keeps earlier editions available for comparison. `$PSScriptRoot` locates the script's own folder. `Push-Location` remembers where you started and `finally` takes you back even if the build fails. Each entry in `$options` becomes one argument, so a title with spaces stays together.

## Useful checks while editing

PowerShell can pass the results of one command to the next through the pipe character `|`. For example, find unfinished passages and then list your three newest editions.

~~~powershell
Get-ChildItem '.\book' -Recurse -File -Filter '*.tex' |
    Select-String -Pattern 'TODO|FIXME|\[check\]'

Get-ChildItem '.\output' -File -Filter '*.epub' |
    Sort-Object LastWriteTime -Descending |
    Select-Object -First 3 Name, Length, LastWriteTime
~~~

Before sharing an edition, open the exact file you plan to send. Follow a contents link, enlarge the text and check an illustration, a footnote and the ending. Check the library thumbnail separately from the opening cover. A reader may cache the thumbnail of a previous import.

If you also publish a PDF, proof it separately. Look at page breaks, margins and running headings. Pandoc reads the LaTeX source directly for EPUB, so a custom command that works in print may need a simpler equivalent for the electronic edition.

Keep a separate backup of your writing and artwork. A folder full of dated EPUBs cannot recover your research notes. Record the filename of the approved edition in `README.md` so that a later experiment does not become the release by accident.

## Building the book in this workspace

### Choose the edition

The restaurant book has its own scripts. Keep the sample script in `MyBook`. Open PowerShell 5.1 or later and change to the project folder.

~~~powershell
Set-Location -LiteralPath 'D:\codex\re_teatteri2026'
~~~

For an **EPUB**, check that PowerShell can find Pandoc, then run the export.

~~~powershell
Get-Command pandoc
.\build-epub.ps1
~~~

For a **PDF**, use Tectonic. Add `-Open` to see the finished proof straight away.

~~~powershell
Get-Command tectonic
.\build-pdf.ps1 -Open
~~~

Each script prints the full path of its finished edition in the project root. Look for `reteatteri2026vYYYYMMDD-HHMMSS.epub` or `reteatteri2026vYYYYMMDD-HHMMSS.pdf`. Use the path printed by the successful build. An older `main.epub` may still be there, and a failed export can leave a partly processed EPUB behind.

### Find the source of a correction

Both editions start with `main.tex`. For example, `\encounter{337}{2026-10-14}` sets the chapter number to 337 and reads three files in order.

1. Edit the account of the visit in `book/chapters/2026-10-14.tex`.
2. Edit the recipes in `book/recipes/2026-10-14.tex`.
3. Edit the wine recommendations in `book/wine_pairings/2026-10-14.tex`.

Moving the encounter line moves all three parts together and preserves the visit number. If a part is missing, check the date against all three filenames. The opening note, *A Note on Reality and Imagination*, lives in `book/about_this_book.tex`. The two finals and the scoring appendix follow the visits in `book/appendices/`.

### Proof the two editions

In the EPUB, follow a contents link to a visit and read through to the recipes and wine pairings. Check the stars and arithmetic in the scoring appendix. Pandoc uses `epub-math.lua` to turn ratings and calculations into readable text.

The cover starts as `preview/epub-cover.png`. After Pandoc finishes, `fix-epub.ps1` converts the embedded cover to JPEG, updates the cover and icon links, dates the signature and tidies temperatures. Check the opening cover and the library thumbnail separately on the intended reader. If the script reports a signature count error, check the signature in the source for missing or duplicate matches before rebuilding. The script expects exactly one.

For the PDF, the build script uses `fonts.conf` while Tectonic runs, then restores the previous font setting. Check the opening pages, the breaks between each visit and its recipes, and the alignment of the scores. After a shared source correction, rebuild both editions and check the same passage in each.


---

[Disclaimer](https://talonendm.github.io/disclaimer)