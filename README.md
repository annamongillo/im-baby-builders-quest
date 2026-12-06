# I'm Baby: The Builder's Quest

An interactive, self-paced tutorial for rebuilding [**I'm Baby**](https://github.com/annamongillo/im-baby), a scroll-to-grow-up pixel game about how babies learn words in 36 languages, with a scrollytelling data section underneath.

It's written in plain language for complete beginners: every technical term is explained the first time it appears, and every line of code has a note saying what it does. It's designed to be ADHD-friendly: short steps with checkboxes, a checkpoint for every step, XP and ranks, a focus mode and a 20-minute sprint timer.

## How to use it

Open `index.html` in any modern browser. It's a single self-contained file and works offline. Your progress saves automatically in that browser.

To publish it as a website: **Settings → Pages → Deploy from a branch → `main` / root**. It will appear at `https://annamongillo.github.io/im-baby-builders-quest/`.

## What's inside

| Level | Topic |
|---|---|
| 0 | Set up Python, VS Code, Git and the browser console |
| 1 | Download the data |
| D | **The Data Codex**: every source, file and column, coverage, caveats and citations |
| 2–3 | Python: age of acquisition, word classes, `story_data.json`, weighted log odds |
| 4–6 | HTML, CSS and JavaScript for Python people, with live playgrounds |
| 7 | Inject the data into the page with a Python build script |
| 8–11 | The pixel world: canvas, scroll-to-age, word tags, HUD, word list, levels, dialog, sound |
| 12–13 | SVG scrollytelling charts, and making it work on phones |
| 14 | Ship to GitHub Pages and embed in a portfolio |

## Data sources

The tutorial teaches the pipeline behind I'm Baby. The data itself isn't included here.

- **Wordbank** (Stanford Language and Cognition Lab): parent-reported MacArthur-Bates CDI checklists. Frank, M. C., Braginsky, M., Yurovsky, D., & Marchman, V. A. (2017). Wordbank: An open repository for developmental vocabulary data. *Journal of Child Language*, 44(3), 677–694. https://doi.org/10.1017/S0305000916000209
- **FrequencyWords** (Hermit Dave), from the OpenSubtitles2018 corpus (Lison, Tiedemann & Kouylekov, 2018). Word lists under CC BY-SA 4.0.
- **Weighted log odds** method: Monroe, B. L., Colaresi, M. P., & Quinn, K. M. (2008). *Political Analysis*, 16(4), 372–403. https://doi.org/10.1093/pan/mpn018

## Credits

Fonts embedded in the page: Pixelify Sans and Silkscreen, both under the SIL Open Font License 1.1.
