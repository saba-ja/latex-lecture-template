# Darkboard — Lecture Presentation Template

A dark-themed [LaTeX Beamer template](https://github.com/mundya/unofficial-university-of-manchester-beamer) for lecture materials, using colors from [3Blue1Brown's manim](https://github.com/3b1b/manim).

## Sample Template:
See: [lecture.pdf](./lecture.pdf)

## Quick Start

1. Edit `lecture.tex` with your content
2. Compile:
   ```
   latexmk -pdf lecture.tex
   ```

## Structure

```
lecture.tex          Main presentation file
latexmkrc            Build configuration
theme/               Theme files
  beamerthemedarkboard.sty         Main theme
  beamercolorthemedarkboard.sty    Color definitions
  beamerfontthemedarkboard.sty     Font settings
  beamerinnerthemedarkboard.sty    Title page, bullets
  beamerouterthemedarkboard.sty    Frame titles, footer, background
```

## Usage

```latex
\documentclass[aspectratio=169]{beamer}
\usetheme[framenumber, totalframenumber]{darkboard}
```

### Theme Options

- `framenumber` — show frame number in bottom-right
- `totalframenumber` — show total (e.g., 3/10), requires `framenumber`

### Colors

All colors use the `db` prefix. Shade variants go from E (darkest) to A (lightest):

```latex
\textcolor{dbBlueC}{Blue text}
\colorbox{dbRedC}{Red box}
```

Available families: Blue, Teal, Green, Yellow, Gold, Red, Maroon, Purple, Grey (each with E/D/C/B/A shades). Plus standalone colors: dbOrange, dbPink, dbCoral, dbCyan, dbLime, dbLavender, and more.

See the last slide of `lecture.tex` for a visual color reference.

## Credits

- Theme structure inspired by [Andrew Mundy's Unofficial University of Manchester Beamer Theme](https://github.com/mundya/unofficial-university-of-manchester-beamer)
- Color palette from [3Blue1Brown's manim](https://github.com/3b1b/manim)

## License

MIT — see [LICENSE.md](LICENSE.md)
