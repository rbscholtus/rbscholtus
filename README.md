### Hi, I'm Barend 👋

I build software in Go, mostly tools and retro emulators, and I like taking
projects all the way: tests, CI, docs, and a version you can try in your
browser. I've been coding for many years, and in recent years I build with AI
coding agents too. I'm also versed in Python, I build web apps with Svelte,
Firebase and Supabase, and I test them with Playwright. Over the years I've
also worked with PHP, JavaScript, Java and C/C++.

I work at RMIT University Vietnam on Student Administration Systems, using
Oracle PeopleSoft and previously LiveCode.

#### 🕹️ Emulators and retro computing

- **[Chippie](https://github.com/rbscholtus/chippie)**: a CHIP-8 emulator
  dressed as a 1970s TV. Plays over 300 CHIP-8, SUPER-CHIP and XO-CHIP games
  with the right quirks for each. Go → WebAssembly, tested against the
  Timendus test suite. [▶ Play in your browser](https://rbscholtus.github.io/chippie/)
- **[Space-Invaders](https://github.com/rbscholtus/Space-Invaders)**: an
  emulator of the 1978 Space Invaders arcade machine, rewritten in Go from my
  2010 Java version and compiled to WebAssembly. MAME's sound circuits are
  ported, and the CPU is tested against the 8080 exercisers. Bring your own
  ROMs.
  [▶ Try it](https://rbscholtus.github.io/Space-Invaders/)
- **[go-comx](https://codeberg.org/barendscholtus/go-comx)**: a cycle-accurate
  emulator, in Go, of the COMX-35 vintage home computer (PAL variant).
  [📝 Write-up](https://www.reddit.com/r/retrobattlestations/comments/1teqhom/built_a_cycleaccurate_comx35_emulator/)
- [chippie-rust](https://github.com/rbscholtus/chippie-rust): my first CHIP-8
  interpreter, in Rust with egui, for the browser and the desktop.
  [▶ Try it](https://rbscholtus.github.io/chippie-rust/)
- [cosmacelf.js](https://github.com/rbscholtus/cosmacelf.js): an emulator of
  the 1976 COSMAC ELF microcomputer, in JavaScript.
  [▶ Try it](https://rbscholtus.github.io/cosmacelf.js/)

#### 🌐 Web apps and automation

- **[Slicktimer](https://slicktimer.app)**: a minimalist time tracker with
  instant reports, the spiritual successor to SlimTimer. SvelteKit, Firebase
  and Tailwind, installable as a PWA. *(Private source.)*
- **[tempsecret.link](https://tempsecret.link)**: end-to-end encrypted
  one-time secret sharing: send a password or key through a link that only
  works once. *(Private source.)*

#### 📷 Photography

- **[fujitag](https://github.com/rbscholtus/fujitag)**: finds which Fujifilm
  film simulation recipe each photo was taken with, by matching the camera's
  settings against the Fuji X Weekly recipes (including tweaked ones), and
  writes it into the title, description and keywords that Apple Photos,
  FastRawViewer and Finder show. Go and ExifTool. *(In testing.)*
- **[fujiwatch](https://github.com/rbscholtus/fujiwatch)**: a daily price
  watcher for Fujifilm X-mount gear in Vietnamese camera shops. Runs on GitHub
  Actions, sends alerts, and publishes a Svelte price-history site.
  [📈 Price history](https://rbscholtus.github.io/fujiwatch/)

#### ⌨️ Keyboards

- **[Keycraft](https://github.com/rbscholtus/keycraft)**: a command-line tool
  that analyses, ranks and optimises keyboard layouts, with detailed metrics
  and visualisations. [📊 Layout rankings](https://rbscholtus.github.io/keycraft/)
- [Corne-OLED_Wireless_CNTC](https://github.com/rbscholtus/Corne-OLED_Wireless_CNTC)
  and [Sofle-oled_wireless](https://github.com/rbscholtus/Sofle-oled_wireless):
  my ZMK firmware configs for my wireless Corne and Sofle split keyboards.
<!-- TODO: add the animations for QMK keyboards with a display, once the source is committed. -->

#### 🧰 Tools, teaching and experiments

- [survivalist-gamedata](https://github.com/rbscholtus/survivalist-gamedata):
  a Python tool (on PyPI) that extracts crafting recipes and items from
  *Survivalist: Invisible Strain*. Its output powers my
  [Steam Community guides](https://steamcommunity.com/profiles/76561198290863984/myworkshopfiles/?section=guides&appid=1054510).
- [go-webalizer](https://github.com/rbscholtus/go-webalizer): a web server log
  analyser in Go, with monthly charts and a world map of visitors.
- [piedventure](https://github.com/rbscholtus/piedventure): the BashVenture
  text adventure ported to Python with GPT-4o, as an experiment in AI code
  translation.
- [pandas_notebooks](https://github.com/rbscholtus/pandas_notebooks): the
  notebooks from my *Introduction to Data Analysis with Pandas* workshop at
  OpenTechSummit Vietnam 2019.
- [Image-Coder](https://github.com/rbscholtus/Image-Coder): a Java sandbox for
  students to learn pixel-based image processing by writing small code
  snippets.
- [Sniper3D](https://github.com/rbscholtus/Sniper3D): a 3D engine in Java,
  aimed at a simple but fun sniper game.

#### 🤝 Open-source contributions

- [monkeytype](https://github.com/monkeytypegame/monkeytype), the typing test
  site: added the Focal keyboard layout
  ([PR #6196](https://github.com/monkeytypegame/monkeytype/pull/6196)).
- [chip-8/chip-8-database](https://github.com/chip-8/chip-8-database): added
  the 2 Page Display platform, 26 Octojam games and more ROMs
  ([PRs #30–#34](https://github.com/chip-8/chip-8-database/pulls?q=is%3Apr+author%3Arbscholtus)),
  and reported a bug in the
  [Timendus CHIP-8 test suite](https://github.com/Timendus/chip8-test-suite/issues/38).
- [beetbox/confuse](https://github.com/beetbox/confuse), YAML config files for
  Python: made attributes in `AttrDict` properly writable
  ([PR #120](https://github.com/beetbox/confuse/pull/120)).
- [trbs/pid](https://github.com/trbs/pid), Python PID files with locking: made
  it use the APPDATA and HOME locations on Windows
  ([PR #34](https://github.com/trbs/pid/pull/34)).
