# Changelog

All notable changes to Bezel Film are listed here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [1.2.2] - 2026-12-27

### Fixed

- Captions and the progress bar now show over custom scenes with a solid background. Before, the scene covered them, and the checks didn't notice.

## [1.2.1] - 2026-12-16

A security patch: the repo no longer installs tar 7, so its high-severity alerts are gone.

### Changed

- The checks can be started by hand from the Actions tab.
- Dependencies updated, including bezel-charts 1.16.2 and playwright-core 1.66.0.

### Security

- The repo no longer installs tar 7, clearing the five open high-severity tar alerts. `package.json` now overrides `onnxruntime-node` (used by the narration voice) from 1.21.0 to 1.30.0, which doesn't use tar. The voice sounds the same.
- npm only applies overrides in the project you install in, so projects that install Bezel Film from npm still get tar 7 until `kokoro-js` moves to transformers 4. SECURITY.md shows how to add the same override, explains why the risk is low (tar only runs at install time on Linux x64, to read GPU files from Microsoft's own feed) and how to skip those files with `ONNXRUNTIME_NODE_INSTALL_CUDA=skip`.

## [1.2.0] - 2026-11-26

A tidy-up from making real films with Bezel Film: captions that stay out of the picture, covers you can choose, renders that never hang silently, and better first drafts.

### Added

- A `cover` setting chooses where the cover image comes from: `{ "scene": "reveal" }`, by a scene's id or its number, with `at` for seconds into it.
- `kit.grid` now gives its edges as `left`, `right`, `top` and `bottom`. `x(cols)` and `y(rows)` sit a gutter past the edge, which was easy to trip over.
- The checks now warn about words that sit where the captions show.

### Changed

- A long sentence's caption now shows in parts of up to two lines, each for its share of the words, so captions never grow up into the picture.
- `kit.safe` now keeps clear of two lines of captions, measured from the captions themselves. In square and 4:5 frames that's a few pixels more room than before.
- The cover is now taken three quarters of the way through the first scene, once everything has arrived. It used to be taken two seconds in, before most custom scenes had finished building.
- With `--for` and one platform, `-o` can name the video itself, e.g. `-o promo-linkedin.mp4`. It used to make a folder with that name. With several platforms, `-o` must be a folder, and says so if it isn't.
- The README now opens with a promo film about Bezel Film, made with Bezel Film from npm: what it is, the styles, every platform's shape, the sound, the agents it works with, how to start and how it keeps everything private. Its film file and scenes are in `docs/promo`, and `npm run demo` renders it. It replaces the welcome film, which `init` still makes for every new folder.

### Fixed

- A frame that stops drawing no longer hangs a render for ever. It's tried once more, then the render stops and names the scene and the moment.
- `draft`:
  - It no longer takes a list from far down a README, or from notes and sources, as the project's features.
  - It drops Markdown line breaks and escapes from the narration.
  - It counts the commands it shows ("takes two commands").
  - It only uses example code from a getting-started section.

## [1.1.0] - 2026-11-26

Chalkboard, a bonus style, makes twenty-one: a lesson worked out in chalk, line by line, with a felt eraser between ideas and the sound of chalk on the board.

### Added

- **Chalkboard**, a bonus style: a lesson worked out in chalk on a dark green slate. A stick of chalk writes the working up line by line with dust falling off it, diagrams are ruler-straight, and a felt eraser wipes the board between ideas. With its guide for agents and an example film, "How far can you see to the horizon?".
- A `chalk` font pairing: Fredericka the Great and Kalam, bundled from Fontsource.
- A `chalk` sound effect: a stroke of chalk on a board, a CC0 recording by Breviceps.
- In the scene kit: `kit.erase` rubs out a drawing with a felt eraser, `kit.dust` lets dust fall from a point, and `kit.drawing` takes `pen: "chalk"` for a stick of chalk and `dust: true` for dust falling as it writes.
- A gallery of all twenty-one styles in the README, and Chalkboard in the README banner and social preview.
- A custom scene's sounds can take `line`, to count from when a sentence starts so the sound stays on its words, and `for`, to repeat a sound across a span, a little different each time.

### Fixed

- Narration with a decimal or a version number, like "about 4.65 kilometres" or "v1.0.2", was split into sentences at the dot. That broke the captions there and put `kit.at(i)` on the wrong sentence for the rest of the scene. A sentence now ends only where its punctuation is followed by a space.

## [1.0.0] - 2026-11-25

All twenty styles are in. Bezel Film now makes twenty different kinds of film, from whiteboard explainers and pop-up books to neon signs and green-screen terminals, and every example film works on phones, in feeds and on YouTube. From this release on, film files and the scene kit follow semantic versioning: anything that works in 1.0.0 keeps working until 2.0.0.

### Added

- The last four styles made for custom scenes, each with a guide for agents and an example film:
  - **Neon**: glass tubes that sputter on at night, glowing on a dark brick wall.
  - **Dark keynote**: a product launch on a black stage, where the product's screens are the star.
  - **Pixel game**: a 90s video game, with pixel sprites, text boxes, menus and level-ups.
  - **Retro terminal**: green text on an old monitor, with typed commands, logs and a blinking cursor.
- More in the scene kit: neon tubes (`kit.neon`), phone, laptop and browser frames to show an app in (`kit.device`), pixel art from text (`kit.pixels`) and typed text with a cursor (`kit.typing`).
- Two new font pairings: `pixel` (Press Start 2P and VT323) and `terminal` (VT323), bundled from Fontsource.
- A "Design for every shape" section in the scenes guide: how to lay out a scene so it works on a phone, in a feed and on YouTube.
- A gallery of all twenty styles in the README, and a new README banner and social preview showing films in different styles.
- `npm run example:shapes` previews every example film made with custom scenes in 16:9, TikTok, 4:5 and square frames and fails if any check fails. It takes about 15 minutes, so it's for before a release rather than every push.

### Changed

- Words set with `kit.text` that would run past the safe area's sides or bottom now shrink just enough to fit, down to 60% of their size. Words that already fit are untouched; `fit: false` turns it off.
- `kit.shape` now calls 4:5 frames `"square"`, as the rest of Bezel Film always has. It used to call them `"tall"`.

### Fixed

- The example films for Custom scenes, Whiteboard, Stick figures, Isometric world, Blueprint, Data on paper, the 1950s and 1930s cartoons, Manga, Pop-up book, Crayon book, Origami, Paper lantern, Watercolour, Swiss poster, Pop art, Risograph, Neon, Dark keynote, Pixel game and Retro terminal now lay out properly in TikTok, Reels and Shorts (9:16), 4:5 and square frames, not only 16:9.
- A custom scene could measure its words before the page's fonts had loaded, so on a busy computer the marker pen could start in the wrong place and words could shrink when they didn't need to. Every bundled font now loads before any scene is built.

## [0.9.0] - 2026-11-25

Four bold and graphic kinds of film: a watercolour journal, a Swiss poster, pop art and risograph. The scene kit gains watercolour washes, a layout grid, comic starbursts and speech bubbles, and overprinting ink layers to build them with.

### Added

- Four more styles made for custom scenes, each with a guide for agents and an example film:
  - **Watercolour**: a nature journal that paints itself, with soft washes, fine ink lines and notes in the margins.
  - **Swiss poster**: a strict grid, big neutral type and one signal red, snapping into place on the beat.
  - **Pop art**: comic dots, bold outlines, starbursts and speech bubbles that punch in.
  - **Risograph**: a zine printed one ink at a time, with bright inks overlapping into new colours, slightly out of register.
- More in the scene kit: watercolour washes that bloom from a point (`kit.wash`), a layout grid (`kit.grid`), comic starbursts (`kit.burst`), speech and thought bubbles (`kit.bubble`) and overprinting ink layers (`kit.ink`).
- A new font pairing, `swiss`: Inter for headings and body, with Inter Bold now bundled.

## [0.8.0] - 2026-11-24

Four paper and craft kinds of film: a pop-up book, a crayon picture book, origami and cut paper lit from behind. The scene kit gains paper cut-outs, pop-ups, crayon colouring-in, origami folds and soft glows to build them with.

### Added

- Four paper and craft styles made for custom scenes, each with a guide for agents and an example film:
  - **Pop-up book**: card cut-outs with white rims spring up off a storybook page, layer by layer.
  - **Crayon book**: wax crayon on dark paper, scribbled in as you watch, with soft watercolour washes.
  - **Origami**: folded paper that folds, crease by crease, into each idea.
  - **Paper lantern**: cut paper layers lit from behind at night, drifting past each other.
- More in the scene kit: paper cut-outs with a rim and shadow (`kit.cutout`), pieces that stand up off the page (`kit.popup`), crayon colouring-in (`kit.scribble`), paper flaps that fold over a crease (`kit.fold`) and soft glows (`kit.glow`).

## [0.7.0] - 2026-11-24

Four more kinds of film: hand-drawn data on graph paper, two eras of cartoon and manga. The scene kit gains original cartoon characters, comic panels, speed lines and screentone to build them with.

### Added

- Four more styles made for custom scenes, each with a guide for agents and an example film:
  - **Data on paper**: charts drawn mark by mark in coloured pencil on graph paper, with hatched fills and notes.
  - **1950s cartoon**: flat colour and geometric characters, moving pose to pose on twos.
  - **1930s cartoon**: bendy black-and-white characters bouncing to the beat on flickering, grainy film.
  - **Manga**: comic panels that slam in on the beat, with speed lines, screentone and sound-effect lettering.
- More in the scene kit: cartoon characters with squash and stretch (`kit.toon`, rubber hose or flat), held-step timing (`kit.stepped`), comic panels (`kit.panels`), speed lines (`kit.speedLines`) and screentone and hatching fills (`kit.tone`).
- Styles can put their grain and vignette over custom scenes, as the 1930s cartoon does.

### Fixed

- The check that a scene draws the same picture every time no longer fails over a few pixels of edge smoothing, which can differ with what was drawn just before. Real flicker is still caught.
- The readability check reads words in their own box (a caption, a label, a strip) against that box, not the page behind it.
- The speed check warms up once before timing, so a slow first frame no longer gives a false warning.

## [0.6.0] - 2026-11-24

Films can now look like different kinds of film. Your agent can draw whole scenes in code, and the first four styles made for it turn any idea into a whiteboard explainer, a stick-figure story, a small isometric world or a technical drawing.

### Added

- Four new styles, each a different kind of film, with a guide for agents (`bezel-film guide <style>`) and an example film:
  - **Whiteboard**: a marker pen draws and writes each idea as it's spoken.
  - **Stick figures**: stick people act the idea out on notebook paper.
  - **Isometric world**: a small world where blocks rise and things move through it.
  - **Blueprint**: technical drawings plotted in white on blue paper.
- Custom scenes: an agent can write a whole scene in code, in a small file next to the film (`"type": "custom", "file": "scenes/intro.js"`), with `props` for its words and numbers and `sounds` to land with its movement. Custom and ready-made scenes mix in one film.
- The scene kit every custom scene builds with: the safe area, the style's colours and fonts, when each sentence is spoken, springs and easing, and lines and words that draw themselves with an optional marker pen. Plus 5,491 line drawings (`kit.icon()`, Tabler Icons, MIT), hand-drawn shapes (`kit.rough`), posable stick figures (`kit.figure`), isometric blocks, tiles and trees (`kit.iso`), technical measurements (`kit.dimension`), and `kit.stage()` and `kit.text()` for layout.
- `bezel-film preview`: stills of every scene and a contact sheet in seconds, so an agent can look at its work before rendering.
- Checks on custom scenes, in `preview` and before every render: the same moment must always draw the same picture, words stay inside the safe area and readable, and frames draw quickly. Each problem names the scene, the file and the fix. A typo is reported with its file and line.
- `bezel-film guide`: a director's guide to planning a film (hook, script, shots, sound and a quality bar), the scene kit's reference, and each style's own guide.
- A `font` setting with eight font pairings: `grotesk`, `editorial`, `condensed`, `bold`, `technical`, `friendly`, `handwritten` and `mono`. Each style has its own, and a film can choose another.
- Fonts cover Latin Extended as well as Latin, so names such as Ştefan, Zoë and Łódź show in the film's own font.
- `bezel-film styles` lists the styles (and which have a guide) and the font pairings; `bezel-film icons <word>` finds line drawings.
- Each style is a folder with its own CSS, SVG filters and guide, so new styles don't touch the renderer. Styles say whether they're light or dark, and charts follow. See `styles/README.md`.
- Tests check every style's text and colours stand out enough from its background (WCAG AA).
- Example films for custom scenes and each new style in `examples/`, and a custom scene in the CI smoke render.

### Changed

- The `custom` scene, listed but never rendered before, now takes `file` (a `.js` file in the film's folder) instead of `module`.
- The `style` list comes from the folders in `styles/`. `product-launch`, which was listed but never rendered, is gone, so `validate` now catches it.
- Fonts ship inside the package in `fonts/`: only the files films use, about 1.3 MB, each with its licence. The Fontsource packages are no longer installed with Bezel Film.
- Stickers use the code font's real bold rather than one the browser draws, so their edges are crisper.
- `init` adds the preview folders to `.gitignore`.

### Fixed

- Captions keep white text in light styles, where they used to take the style's dark text colour.

## [0.5.2] - 2026-11-21

Stickers for closing cards, and a third example film.

### Added

- `outro` scenes take `links`: up to four links or commands shown as slightly tilted yellow stickers, popping in one after another, e.g. an npm and a PyPI install command side by side.
- A third example film, `examples/bezel-charts`: Bezel Charts told in under a minute and a half for LinkedIn, from why it was made to where to get it, showing off six chart types. Its figures come from the Bezel Charts README and changelog, and from the researched data in World in Charts.

### Fixed

- Headings revealed word by word now keep words joined by a non-breaking space together, so a name such as "Shaz Moghaddam · London" can't be split across lines.

### Security

- The repository now uses sharp 0.35.5, which fixes high-severity issues in the image libraries it bundles (libvips, libheif and librsvg). sharp comes in through the voice engine (kokoro-js and Hugging Face transformers), which still ask for 0.34, so an npm override moves it up. Bezel Film never gives sharp an image to open, so installed copies were not exposed.

## [0.5.1] - 2026-11-20

Point Bezel Film at a project and get a first film.

### Added

- `bezel-film draft <source>` writes a first film about a project from its folder, a README file or a GitHub repository (`owner/repo` or its link). It reads the README, `package.json` or `pyproject.toml`, the changelog and, for GitHub, the star count, then drafts a title, what it does (from the feature list), how to start (the install command and a short example), how far it's come (from the changelog), what's next (from the README's roadmap), its stars and a call to action. Scenes it has nothing for are left out. The draft is a starting point: coding agents are told to rewrite it into a story, and it never overwrites a file.
- Windsurf's compact instructions are shorter, which leaves room for what's to come.

## [0.5.0] - 2026-11-20

Product stories: three new scenes for telling where a project has been, where it's going and where in the world it happens.

### Added

- `map` scenes: pins with labels, countries coloured in (or shaded by a number, with a legend) and curved arcs between places. Name places in plain words, such as "Nairobi", "Paris, France" or "the UK", or give coordinates. Everything is looked up in the package's own copy of [Natural Earth](https://www.naturalearthdata.com) (public domain), so it works offline, and a typo gets a "did you mean" suggestion. The camera flies from the whole world to the `focus` (a region, a country or a city) or to fit everything shown, then countries fill in, pins pop and arcs draw as the narrator reaches them. On tall and square frames the camera crops in from the sides to fill the frame, never cutting anything off.
- `timeline` scenes: up to six dated events along a line, oldest first, each with an optional detail line. Each stop appears as the narrator reaches it, and the line draws itself to meet it, blending from one stop's colour to the next.
- `roadmap` scenes: up to six steps marked `done` (ticked), `in-progress` (a gently pulsing ring) or `planned` (faded, on a dashed road), each with an optional `when`. The line draws as far as the work has got.
- Timelines and roadmaps run left to right on wide frames and top to bottom on square and tall ones. All three new scenes get the spring motion, sound effects and motion blur.
- A second example film, `examples/northside-story`, with a timeline, a map and a roadmap.

### Changed

- Windsurf's instructions are now a compact version of the shared ones (its rule files are capped at 6,000 characters), so every other agent keeps the full platform table and mood guidance.
- `npm run stills` takes scenes whose items arrive with the narration (points, timelines, roadmaps and maps) just before they end, with every item showing.

## [0.4.3] - 2026-11-20

Motion blur, completing Stage 3: things in motion blur as a film camera would catch them, and settle back to sharp.

### Added

- Motion blur. In `lively` and `punchy`, things in motion are blurred along the way they move, as a film camera would catch them, and are sharp again the moment they stop. Each frame measures where everything was half a frame earlier (a little more for `punchy`) and blurs only what moved. `calm` has no blur, so it still looks exactly as it did. Covers are always sharp.
- `--quality high` for `render`: true motion blur, with each frame blended from five snapshots across the shutter. The most natural look, for final versions; it takes about five times as long.
- `npm run motion` now also checks motion blur: present while things come in, absent in `calm` and in stills.

### Changed

- Releases now publish to npm from GitHub Actions when a GitHub release is published, using npm trusted publishing: no tokens or logins, and each version carries a provenance statement linking it to the exact build. The workflow checks the tag matches the version and that every music track is in the tag first.

## [0.4.2] - 2026-11-20

Recorded music and real nature sounds: hand-picked pieces for every mood, and field recordings under ambient films.

### Added

- Recorded music. Each mood now has a few hand-picked pieces, and a film gets one, chosen from its title. They're public-domain recordings from FreePD, levelled to the same loudness as the composed music without squashing their dynamics.
- `music.track` setting, to choose a piece yourself: any recorded track, or `composed`.
- The recordings download once during `bezel-film setup` and `init` (about 30 MB), from the release's own copy in the repo, each checked against its fingerprint. If one can't be had, the film uses composed music and says how to get it.
- `npm run music` rebuilds the tracks and nature loops from their sources, each pinned to a commit and checked against its fingerprint.

### Changed

- Nature sounds under ambient music are now real field recordings (CC0 or public domain), with two or three recordings of each sound, picked from the title. They ship in the package as seamless 45-second loops (4 MB in all).
- The `dramatic` and `ambient` moods now use recorded music. `calm`, `upbeat`, `epic` and `reflective` keep composed music as one of their options. Set `"music": { "track": "composed" }` for the composed music in any mood.

## [0.4.1] - 2026-11-19

Sound effects: real recordings that land with the movement, and step back while someone is speaking.

### Added

- Sound effects that land with the movement: a whoosh or sweep between scenes, a tap as a big number, chart or code appears, a pop for chips and buttons, a click for quote marks and web addresses, a swish for each point, and ticks while a number counts up, ending in a small chime as it lands.
- `sfx.volume` setting, from `0` (off) to `1`. Defaults to `0.5`, which keeps them subtle.
- Sound effects play more quietly while someone is speaking.
- Every sound is a real recording from CC0 (public domain) packs by Kenney, Sparklin Labs and artisticdude, shipped in the package as lossless FLAC (272 KB in all). See `sounds/CREDITS.md`.
- `npm run sounds` rebuilds them from their sources, each pinned to a commit and checked against its fingerprint.

### Changed

- Films now have sound effects by default. Set `"sfx": { "volume": 0 }` for the v0.4.0 sound.
- Count-up timings now live in one place, shared by the picture and the sound, so ticks and the landing chime always match the number on screen.

## [0.4.0] - 2026-11-19

Spring motion: things settle into place with a little life, and every frame is still exact.

### Added

- Spring motion. Things settle into place with a small, natural overshoot, worked out as real spring maths and drawn with CSS, so every frame is still exact.
- `motion` setting, for the whole film or one scene: `calm`, `lively` or `punchy`. The `data-story` style uses `lively`.
- Headings appear word by word in `lively` and `punchy`. Long headings get tighter gaps, so they never drag.
- Each kind of element has its own entrance: numbers, cards, chips and buttons grow in, list points slide in from the side.
- Big numbers land with a small pulse, and count up on a curve that settles more decisively.
- `npm run motion` saves frame strips of every entrance and checks rendering is exact.

### Changed

- Films move with `lively` motion by default. Set `"motion": "calm"` to keep the v0.3.0 look, which is unchanged.

## [0.3.0] - 2026-11-19

Made for social: one film, ready for TikTok, Reels, Shorts, Instagram, LinkedIn, X, WhatsApp and YouTube.

### Added

- Platform presets: set `format.preset` to `tiktok`, `reels`, `shorts`, `instagram`, `linkedin-mobile`, `linkedin-desktop`, `linkedin-square`, `x`, `whatsapp` or `youtube`, and the film gets the right shape and size.
- Safe zones: on TikTok, Reels and Shorts, titles, numbers, charts and captions stay centred and clear of the app's names and captions, and of its buttons apart from TikTok's lower right corner. `render --show-safe-zones` shades the covered areas so you can check by eye.
- Layouts for tall and square frames, with larger text for phones. Long numbers, words and web addresses shrink to fit, long code lines wrap, and a scene with too much in it scales down rather than spilling off the frame.
- `render --for tiktok,reels,x` (or `--for all`) makes a version for each platform from one film, sharing the voice and music.
- A cover image next to every video, taken from the opening scene. `--no-cover` skips it.
- `bezel-film formats` lists the presets.
- The 4:5 shape and 720p resolution. WhatsApp videos are kept under 16 MB.
- `validate` and `render` warn when a film is too long for its platform.
- `init` adds cover images to `.gitignore`, alongside videos.

## [0.2.0] - 2026-11-19

One command to start: `npx bezel-film init` sets everything up and makes your first film.

### Added

- `npx bezel-film init` sets up a folder in one step: installs Bezel Film, adds instructions for your coding agents (ticking the ones it finds), does the one-time downloads and makes a welcome film so you can see it work. `--yes`, `--agents` and `--no-sample` let agents and scripts run it too.
- Shared instruction files like `AGENTS.md` only get a marked Bezel Film section, which `init` updates in place. Your own text is never touched.
- The agent instructions now start with setup: if Bezel Film isn't installed, the agent runs `init` first. Films live in `films/<name>/`.
- A welcome film, and a README demo built from it with `npm run demo`.

### Changed

- The README now starts with the demo and a three-step guide to your first film, with the technical reference further down.
- Charts leave room for captions, so a long caption never covers a chart's labels.
- The Cursor rule now applies to film files in any folder.

### Fixed

- `validate` says "1 scene", not "1 scenes".
- `npm pack` now builds first, so a packed copy always has the latest code.

## [0.1.0] - 2026-11-18

The first release: describe a film in one JSON file, and Bezel Film renders it to an MP4 with voiceover, captions and music.

### Added

#### Films

- Film spec (version 1): film-wide settings for style, format, voice, music and captions, plus a list of scenes.
- Eight scene types: `title`, `stat`, `chart`, `points`, `code`, `quote`, `outro` and `custom`.
- Chart scenes that map directly onto Bezel Charts chart types.
- `data-story` style, with its colours, type and motion.
- `bezel-film validate` with readable errors and a rough running time.
- JSON Schema for film files, for autocomplete and checking in editors.
- Northside Coffee example film.

#### Rendering

- `bezel-film render` turns a film file into an MP4 with voiceover and captions, for the `data-story` style.
- Frame-by-frame capture on a frozen clock, including Bezel Charts' animations, so films are smooth and identical on any computer.
- Faster rendering, with several browser pages drawing frames at once.
- `bezel-film setup` to do the one-time downloads (voice model and headless browser) up front.
- Rendering runs fully offline after setup: the browser is blocked from opening any network connection.
- ffmpeg is found automatically, or fetched on install, so there's nothing extra to install.

#### Voice

- Local Kokoro voice, voiced one sentence at a time, so each scene lasts exactly as long as its narration.
- Choose a female or male voice with `voice.gender`, or any Kokoro voice with `voice.voice`.
- `bezel-film voices` records a short line in eight recommended voices, so you can hear them before choosing.

#### Music

- Music composed for every film, in six moods: calm, upbeat, dramatic, epic, ambient and reflective. The same film always gets the same music.
- Recorded piano, strings, harp and timpani from the VS Chamber Orchestra: Community Edition (CC0), shipped in the package.
- The music dips automatically whenever the voice speaks, and fades out with the picture.
- Ambient music sits on a nature sound: rain, sea waves, a stream or wind in the leaves, set with `music.nature` or picked from the title.
- Use your own track with `music.source: "file"`.

#### Coding agents

- Instructions for Claude Code, Codex, Gemini CLI, Cursor, GitHub Copilot and Windsurf, generated from one source.
- The agent asks one short round of questions first, including voice, captions and music, then writes and checks the film file.

#### Project

- CI checks on every push and pull request, including a render smoke test, plus Dependabot.

[Unreleased]: https://github.com/ShazMoghaddam/bezel-film/compare/v1.2.2...HEAD
[1.2.2]: https://github.com/ShazMoghaddam/bezel-film/compare/v1.2.1...v1.2.2
[1.2.1]: https://github.com/ShazMoghaddam/bezel-film/compare/v1.2.0...v1.2.1
[1.2.0]: https://github.com/ShazMoghaddam/bezel-film/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/ShazMoghaddam/bezel-film/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/ShazMoghaddam/bezel-film/compare/v0.9.0...v1.0.0
[0.9.0]: https://github.com/ShazMoghaddam/bezel-film/compare/v0.8.0...v0.9.0
[0.8.0]: https://github.com/ShazMoghaddam/bezel-film/compare/v0.7.0...v0.8.0
[0.7.0]: https://github.com/ShazMoghaddam/bezel-film/compare/v0.6.0...v0.7.0
[0.6.0]: https://github.com/ShazMoghaddam/bezel-film/compare/v0.5.2...v0.6.0
[0.5.2]: https://github.com/ShazMoghaddam/bezel-film/compare/v0.5.1...v0.5.2
[0.5.1]: https://github.com/ShazMoghaddam/bezel-film/compare/v0.5.0...v0.5.1
[0.5.0]: https://github.com/ShazMoghaddam/bezel-film/compare/v0.4.3...v0.5.0
[0.4.3]: https://github.com/ShazMoghaddam/bezel-film/compare/v0.4.2...v0.4.3
[0.4.2]: https://github.com/ShazMoghaddam/bezel-film/compare/v0.4.1...v0.4.2
[0.4.1]: https://github.com/ShazMoghaddam/bezel-film/compare/v0.4.0...v0.4.1
[0.4.0]: https://github.com/ShazMoghaddam/bezel-film/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/ShazMoghaddam/bezel-film/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/ShazMoghaddam/bezel-film/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/ShazMoghaddam/bezel-film/releases/tag/v0.1.0
