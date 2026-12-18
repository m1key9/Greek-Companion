# Attic Greek Companion

A study web app for a first-year Attic Greek course: Groton, *From Alpha to Omega*, Lessons 1–23.
Live at https://m1key9.github.io/Greek-Companion (GitHub Pages, deployed from `main`).

## Working with the owner

- The owner is a student, not a developer. Make requested changes directly and push them live; explain results in plain language.
- **"Don't change anything"** means change only exactly what was asked.
- **Principal parts:** verbs show four principal parts. Do NOT add the 5th (or 6th) until the owner asks.
- Greek accuracy matters: double-check forms, accents and meanings against the course.

## Files

- `index.html` — the whole app: inline CSS, HTML and JS (~4,000 lines). `const DATA = {...}` holds the vocabulary (`V`, 237 words, Lessons 3–23) plus nouns/adjectives/paradigm data (`N`, `A`, `P`).
- `music.js` — background-music note data, loaded only when music is turned on. Format: `window.MUSIC=[{name,src,url,n:"dt,dur,midi,hand,..."}]` (centiseconds, delta-encoded start times; hand 0 = right, 1 = left). Sources: Mutopia Project and piano-midi.de (Bernd Krüger, CC BY-SA 3.0 DE); credits live in the About section. If you change the order of pieces, update `NAMES` in the music module.
- `sw.js` — network-first service worker.
- `manifest.webmanifest`, `icon-*.png` — PWA bits.

## Every deploy

1. Bump the cache name in `sw.js` (`greek-companion-vNN` → next number).
2. Add a changelog line at the top of the Edit history list in `index.html`:
   `<li><time>Mon D, YYYY</time><span>What changed, in plain words.</span></li>`
3. Commit and push to `main`, then check the Pages run:
   `gh run list -R m1key9/greek-companion -L 1 --json status,conclusion`
   (The repo was renamed to `m1key9/Greek-Companion`; both names work.)

## Code conventions

- The page script is **not** strict mode: a `function` declared inside a bare `{ }` block leaks to global scope and can overwrite another one (this once broke the Keyboard tab). Wrap new modules in an IIFE: `(()=>{ ... })();` and expose what's needed on `window`.
- Storage: `load(key, default)` / `store(key, value)` use localStorage with the prefix `vocab-lab-`. Never rename existing keys; users would lose progress.
- Shared helpers: `$`, `esc`, `bare()` (strip accents), `toGreek()` / `digraphs()` / `finalSigma()`, `short()`, `full()`, `splitCf()`, `gHTML()`, `shuffle`, `rnd`.
- Answers from every game go through `markRight(v)` / `markMissed(v)` (or `wsHit(v, good)` where a game has no right-answer hook). These feed the Missed pile and the central word stats (`WS`, Stats tab), which steer word picking via `wpick` / `wshuffle`. New games should report through them too.
- `tally(good)` updates the score strip and triggers sounds/answer effects.
- Keyboard input: Latin letters become Greek (`h` = η; `th` θ, `ph` φ, `ch` χ, `ps` ψ, `ks` ξ). `th`/`ph` look at the next letter: θ/φ before a vowel, h, r or l; τη/πη otherwise. `q` is always θ, `t'h` always τη.

## Main features (where to look)

- **Reference**: forms & paradigms, syntax, search (`RefSearch`), Drill tables (`EndDrill`: verb endings + any paradigm, Singular | Plural layout, "How it's formed" formulas).
- **Dictionary**: Search, Review (adaptive levels; level 3 = pick all that apply / type the English / write the Greek; runs and Hard words), Flashcards, Quiz, Type It, Match, Memory, Prepositions, Declensions, Build a Set, Missed, Stats, Keyboard.
- **Daily**: daily games with a streak and goal.
- Settings: sound effects, background music (8-bit or piano, piece picker, repeat, volume), typing clicks, Sisyphus tab animation, Alexander scenes, answer effects, daily goal.

## Testing

No build step and no test suite in the repo. Check changes with Playwright (Chromium is preinstalled; `require('playwright')` works) against `file:///<repo>/index.html`. Collect `pageerror` events, check desktop and a 390px-wide phone viewport, and make sure there is no horizontal page scroll.
