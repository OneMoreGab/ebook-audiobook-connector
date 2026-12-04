<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/banner-dark.svg"><img alt="audiobook-connector: read a book while its audiobook plays. Tap any sentence to hear the narrator read it." src="docs/readme/banner-light.svg" width="100%"></picture>

<p align="center">
  <img alt="Licence MIT" src="https://img.shields.io/badge/licence-MIT-00694B">
  <img alt="Python 3.10+" src="https://img.shields.io/badge/python-3.10%2B-00694B">
  <img alt="Zero runtime dependencies" src="https://img.shields.io/badge/runtime%20deps-none-00694B">
  <img alt="Works on Kindle, Boox and phones" src="https://img.shields.io/badge/works%20on-Kindle%20·%20Boox%20·%20phone-B07A00">
</p>

## 1 · What it is

**For people who own both the ebook and the audiobook: it joins them, so you can read the page while the narrator reads it to you, and tap any sentence to hear it again.**

Today the two have nothing to do with each other. You read at night, you listen while driving, and neither knows where the other stopped. Point this tool at a folder with one book file and its audio. whisper listens to the audio once, the tool lines every sentence of the book up with the moment it is spoken, and you get a reading page on your own Wi-Fi where the current sentence lights up as it is read. It runs on your machine; your books never leave it.

<img alt="The reader on a laptop: Pride and Prejudice, chapter I. The paragraph being read has a green bar, and inside it the sentence 'Single, my dear, to be sure!' is highlighted. The player at the bottom shows 1:10 of 1:40." src="docs/readme/shot-main.png" width="100%">

<sub>Real screenshot of the reader. **Demo data:** the library in these pictures is three public-domain openings (Pride and Prejudice, Moby-Dick, Alice in Wonderland) that were turned into EPUBs and read aloud by the built-in macOS voice, then built with this tool. The interface labels are in Chinese because the reader was first built for Chinese learners of English.</sub>

## 2 · Architecture

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/architecture-dark.svg"><img alt="Architecture: you supply a book file, audio files and an optional book.json; formats.py, transcribe.py and align.py build it; the library holds data.json with the book's own text and times plus cover and audio links; server.py, package.py or auth.py serve it to readers" src="docs/readme/architecture-light.svg" width="100%"></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/flow-dark.svg"><img alt="One book in seven steps: drop in, check it parses, transcribe, find anchors, time every sentence, build, read" src="docs/readme/flow-light.svg" width="100%"></picture>

## 3 · Screenshots

| The shelf | On a phone: night theme and e-ink theme |
|---|---|
| <img alt="The shelf: three demo books with plain typographic covers, a search box and the device label 'Mac · Chrome'" src="docs/readme/shot-a.png"> | <img alt="Two phone screens showing Moby-Dick, chapter 1: on the left the night theme with the current sentence shaded green, on the right the e-ink theme in pure black and white with the current sentence underlined" src="docs/readme/shot-b.png"> |
| Every device that opens the shelf gets its own reading place in every book, with no sign-in. | 390 px wide phone screens. E-ink removes every shadow and animation and underlines instead of shading. |

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/stats-dark.svg"><img alt="0 runtime dependencies, 5 book formats, 9 audio formats, 874 of 880 demo words aligned. whisper took 17, 14 and 11 seconds for 101, 91 and 81 seconds of demo audio." src="docs/readme/stats-light.svg" width="100%"></picture>

On the author's own library of thirteen full-length audiobooks, the independent text check (below) covered 36,209 paragraphs: median agreement 1.000, 93.9% at 0.90 or better. A seven-volume series, 124 hours of audio, transcribed in 9 hours on an Apple Silicon Mac, about 14× real time.

### Built for language learners

The unit that matters is the sentence, not the paragraph.

| Feature | What it does |
|---|---|
| **Sentence highlight** | The sentence being read is picked out inside the paragraph being read. |
| **Tap to hear** | Click any sentence and the narrator starts there. |
| **Repeat** | A sentence or a paragraph, 1 to 5 times or forever. |
| **Shadowing pause** | Stop after each sentence for 1 to 3 seconds, or as long as the sentence took: hear it, pause, say it back. |
| **Speed** | Down to 0.5×. |
| **Double-click a word** | Pronunciation, Chinese and English glosses, exam lists, frequency rank, and every sentence in *this book* that uses it, each one playable. Needs the dictionary step below. |
| **Vocabulary list** | Exports as TSV for Anki, with the gloss and a real sentence. |

<details><summary><b>The reader: keys, fonts, themes, performance</b></summary>

| Key / gesture | Action |
|---|---|
| tap a sentence | play from there |
| double-click a word | look it up |
| select text | save the passage, look it up, or play from it |
| `space` | play / pause |
| `←` `→` | back / forward 5 seconds |
| `j` `k` | next / previous sentence |
| `r` | replay this sentence |
| `d` | practice mode |
| `m` | save this paragraph |
| `w` | look up the selection |
| `/` | search the whole book |
| `t` | chapters |

**Fonts.** Four choices, all already on your device; the reader never downloads one. The default picks the best reading face each platform ships: New York on an iPad or Mac, Bookerly inside the Kindle browser, Literata on Boox and Android. Charter is the sturdiest at small sizes; Georgia has the heaviest strokes, which helps on a low-resolution screen.

**Four themes:** follow-system, day, night and e-ink. The page loads no webfont and no script from anywhere, so it opens in the Kindle experimental browser or on a Boox tablet exactly as on a laptop. Type size, line height, column width and paragraph indent are adjustable and remembered.

**Player:** scrubber, ±5 s, sentence skip, speed and a sleep timer. On a phone the lock screen and headphone buttons drive it through the Media Session API.

**Performance:** off-screen paragraphs are skipped with `content-visibility`, sentence spans are wrapped only near the scroll position, and a word lookup scans on demand. A book of about 8,900 paragraphs and 16,600 sentences loads in about a third of a second.

</details>

## 4 · Install

**On your own network** (Python 3.10+; Apple Silicon uses mlx-whisper, everything else faster-whisper):

```bash
git clone https://github.com/GabrielPower1969/ebook-audiobook-connector.git
cd ebook-audiobook-connector
pip install -e '.[mlx,formats]'           # or '.[cpu,formats]' off Apple Silicon
mkdir -p books/my-book                    # put the book file (.epub/.pdf/.mobi/.azw3) and its audio in here
audiobook-connector build my-book         # transcribe once (cached), align, build
audiobook-connector serve                 # open http://localhost:8765, or the LAN address it prints
```

<img alt="Terminal: building the demo Pride and Prejudice aligns 19 of 19 paragraphs and 343 of 343 words after whisper took 17 seconds; verify-text reports a median agreement of 1.000, 0.981 and 1.000 for the three demo books; the server starts with three books in LAN mode" src="docs/readme/terminal.svg" width="100%">

<sub>Real output of the demo run (long paths shortened to "…"). `python -m audiobook_connector` is the same program as the `audiobook-connector` command.</sub>

**Without Python on the host:** `docker compose up -d` serves `library/`; `docker compose run --rm cli build <name>` builds a book on the CPU (about real time, so a long series is faster to transcribe once on a Mac and copy `cache/transcripts/` across).

**As a folder, no install anywhere:** `scripts/package.py --zip` writes a zip. Unzip it, double-click `index.html`, read. Browsers block `fetch()` on `file://`, so the packager writes every data file twice, once as JSON and once as a `.js` file, and the page chooses by protocol.

| You need | Version | Why |
|---|---|---|
| Python | 3.10+ | Parse, align and serve: standard library only |
| mlx-whisper **or** faster-whisper | `[mlx]` / `[cpu]` extra | Word timings from the audio, once per file |
| pypdf + mobi | `[formats]` extra | Only for `.pdf` and `.mobi` / `.azw3`; EPUB needs nothing |
| ffmpeg | any | mlx-whisper reads the audio through it |
| Docker | optional | Serve or build without installing Python packages |

**Check the book parses before you spend hours transcribing.** A DRM-stripped EPUB can be a few-hundred-word stub while the PDF beside it holds the whole text, and a scanned PDF with damaged OCR is what you would end up reading. `build` prints the paragraph count first (`title: … (19 paragraphs)`); if that number looks wrong, stop and try the other file.

<details><summary><b>All commands and settings</b></summary>

```
audiobook-connector build <dir|name> [--title T] [--author A] [--slug S] [--language en]
                                     [--model large-v3-turbo] [--backend auto|mlx|faster]
                                     [--audio symlink|hardlink|copy]
audiobook-connector transcribe <dir|name>...      # fill the cache only
audiobook-connector serve [--port 8765] [--host 0.0.0.0]
audiobook-connector list

scripts/import-book.py   <src>...          one title: a folder with a book and its audio
scripts/import-series.py <audio> <books>   a multi-volume set, paired in order
scripts/cache-status.py  <book-dir>...     how much is transcribed
scripts/build-ready.py   <book-dir>...     build every book whose audio is ready
scripts/verify-text.py   [<slug>...]       cross-check the text against the audio
scripts/build-dict.py                      dictionary for the words this library uses
scripts/package.py       [--zip]           a folder that runs by double-clicking index.html
scripts/backup.sh        [dest]            library + transcripts + dictionary, verified
scripts/start.command / stop.command       double-clickable start and stop on macOS
```

Environment: `AC_BOOKS` `AC_LIBRARY` `AC_CACHE` `AC_PORT` `AC_HOST` `AC_BACKEND`, plus `AC_ACCESS_TEAM` `AC_ACCESS_AUD` `AC_REQUIRE_AUTH` for Cloudflare Access, or `AC_PROXY_SECRET` for a trusted proxy.

A book folder may carry a `book.json` with `title`, `author`, `series`, `volume`, `narrator`, `language`, `chapters`. `series` and `volume` group a set on the shelf. Chapter titles otherwise come from the audio file names (`Chapter 01 - Down the Rabbit-Hole.mp3`), matched fuzzily and in order against the book's headings, all or nothing: under a 60% match none are used.

**Dictionary** (optional, for double-click lookups): [ECDICT](https://github.com/skywind3000/ECDICT) (MIT) is 66 MB of CSV; `scripts/build-dict.py` keeps only the words your books use, resolves inflections to the base form, and splits the result into one file per letter, so a lookup fetches about 100 KB.

```bash
mkdir -p cache/dict && curl -L -o cache/dict/ecdict.csv \
  https://raw.githubusercontent.com/skywind3000/ECDICT/master/ecdict.csv
scripts/build-dict.py
```

**Backup:** `scripts/backup.sh /path/to/backups` saves `cache/transcripts/` (hours of compute) and `library/`, including `library/_progress/` (reading positions and saved passages, which exist nowhere else). `books/` is left out unless you pass `--with-books`. The script reads the archive back before it reports success.

</details>

<details><summary><b>On the open internet, behind a Google sign-in</b></summary>

A Cloudflare Tunnel puts the reader on a hostname without forwarding a port; Cloudflare Access puts Google sign-in in front of it and hands the app a signed token. [`auth.py`](audiobook_connector/auth.py) verifies that token itself (RS256, standard library only) and turns it into an email, which is the key reading position is stored under. Requests that look like they came through Cloudflare but carry no valid token are refused rather than treated as anonymous. `docker compose --profile public up -d` starts the tunnel next to the reader.

A second mode puts it behind a site you already run: a reverse proxy that proves itself with a shared secret (`AC_PROXY_SECRET`) may assert the user in a header. When that secret is set, every request without it is refused, LAN included.

</details>

## 5 · The architecture in plain words

Think of it as **a karaoke machine for books**. Karaoke needs the lyrics and the song, and a timing sheet that says which word is sung when. Here the book is the lyrics, the audiobook is the song, and the tool writes the timing sheet. Crucially, the lyrics on screen always come from the book; the machine only *listens* to the song to learn the timing.

| Part | In plain words | Where in the code |
|---|---|---|
| The reader of books | Opens EPUB, PDF and MOBI files and cuts them into paragraphs. | [`formats.py`](audiobook_connector/formats.py), [`epub.py`](audiobook_connector/epub.py) |
| The listener | Runs whisper on each audio file and writes down every word with its time. Never does the same file twice. | [`transcribe.py`](audiobook_connector/transcribe.py) |
| The matcher | Finds phrases that appear exactly once in the book and once in the audio, and uses them as pins to time everything between. | [`align.py`](audiobook_connector/align.py) |
| The builder | Glues it together and writes `data.json`: the book's text plus times. | [`__main__.py`](audiobook_connector/__main__.py) |
| The counter clerk | A small web server for your Wi-Fi: files, audio seeking, reading positions per device. | [`server.py`](audiobook_connector/server.py) |
| The door | Optional check of who is signing in from the internet. | [`auth.py`](audiobook_connector/auth.py) |
| The page | Two HTML files, no build step, no outside requests. | [`app/index.html`](audiobook_connector/app/index.html), [`app/reader.html`](audiobook_connector/app/reader.html) |
| The inspector | Uses the transcript as a witness to check the page matches the audio. | [`scripts/verify-text.py`](scripts/verify-text.py) |

**Follow one book:** you put `pride-and-prejudice.epub` and `Chapter 01 - Chapter I.mp3` in `books/pride-and-prejudice/`. `formats.py` reads 19 paragraphs from the EPUB. `transcribe.py` runs whisper on the MP3 (17 s for 101 s of audio) and saves 343 timed words to the cache. `align.py` looks for runs of 6, then 4, 3 and 2 words that appear once on each side, keeps the longest chain that stays in order, and gives each paragraph and sentence a start and end time: 343 of 343 words aligned. The builder writes `library/pride-and-prejudice/data.json`. `server.py` serves it, and when you tap "Single, my dear, to be sure!" the reader seeks the audio to that sentence's start.

**Why it is built this way:**
1. **It fails closed.** An anchor counts only if it is unique on both sides; anything ambiguous is thrown away, not guessed. A paragraph with no anchor gets no time and shows grey and unclickable. Better no timing than a wrong one.
2. **You only ever read the book's words.** `data.json` has nowhere to store transcript text, so whisper's mistakes cannot reach the page. [`scripts/verify-text.py`](scripts/verify-text.py) checks it from the other side.
3. **The device, not the IP, is the key.** On a LAN each device gets a random id in a ten-year cookie. IP addresses move with DHCP, phones randomise their MAC per network, and neither is visible from inside a container.
4. **Nothing to install for the reader.** No runtime dependencies, no webfonts, no build step, so the same page runs on a laptop, a phone, a Kindle browser or straight from a folder.

<details><summary><b>Limits</b></summary>

- Tested on English books. CJK tokenisation exists in `align.py` but is unverified.
- PDF input is heuristic. Scanned PDFs with damaged OCR are not usable, because the page shows the book's own text. Check before you transcribe.
- Alignment needs the same edition on both sides. An abridged audiobook against an unabridged text aligns poorly; `build` warns below 20% word coverage.
- The aligner's number map covers 0 to 10, so "seven hundred and thirteen" in the book against "713" in the transcript loses that anchor.
- Without Cloudflare Access there is no authentication. LAN mode is for a network you trust.
- No test suite yet. `align.align()` is a pure function and the obvious place to start.

</details>

---

<details><summary><b>中文速览</b></summary>

**一句话：** 你有电子书，也有它的有声书：这个工具把两者对上，读书时朗读同步高亮当前那一句，点任意一句就从那句开始播。全在你自己的电脑和局域网里跑，书不出门。

**怎么装：** `pip install -e '.[mlx,formats]'`（非 Apple 芯片用 `'.[cpu,formats]'`），把书（epub / pdf / mobi / azw3）和音频放进 `books/<名字>/`，`audiobook-connector build <名字>`，再 `audiobook-connector serve`，局域网里任何设备打开它打印的地址。不想装 Python：`docker compose up -d`。拷给别人：`scripts/package.py --zip`，解压双击 `index.html` 就能读。

**架构一句话：** 像给书做卡拉 OK：书是歌词，有声书是歌，whisper 只负责听出“哪个词在几秒”，屏幕上的每个字都来自书本身。只有在书和音频里都恰好出现一次的短语才当锚点，没有锚点的段落宁可不给时间，也不给错的。

- 为英语学习设计：整句或整段复读、跟读停顿、0.5 倍速、双击查词（音标、中英释义、考纲标签、本书里每一处原句）、生词本导出 Anki。
- 四种主题：跟随系统 / 日间 / 夜间 / 墨水屏；不加载任何外部字体和脚本，Kindle 和文石 Boox 浏览器也能开。
- 每台设备各自记住每本书读到哪，不用登录；钥匙是 cookie，不是 IP 或 MAC。
- 截图里的书库是演示数据：三本公版书的开头，用 macOS 自带语音朗读后由本工具构建。

</details>

<sub>MIT licence · © 2026 Gabriel Chen · Christchurch, New Zealand</sub>
