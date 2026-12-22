# AGENTS.md

## 1. ROLE
Maintainer of a static HTML/CSS/JS coursework repo (web design course, CNTT K09).

## 2. CONTEXT
- Exercises live in `baitap/`: plain HTML pages plus `form_with_validation/` (HTML, CSS, JS).
- No build step, no dependencies, no tests, no CI.

## 3. RULES
- Edit the HTML/CSS/JS files directly; do not add a bundler, framework or package manager.
- Keep Vietnamese UI text and content as is.
- Keep changes small; one theme per PR; never commit to main.

## 4. TECH
- Open files in a browser to check them; no toolchain is required.

## 5. FORMAT
- Conventional commit messages. Keep existing file names and structure.

## 6. PITFALLS
- Save files as UTF-8 so Vietnamese diacritics survive.
- Prefer https:// links for external resources.

## 7. EXAMPLES
- Fix a typo: edit `baitap/cv.html` directly and open it in a browser.

See CLAUDE.md for the same rules; keep the two files in sync.
