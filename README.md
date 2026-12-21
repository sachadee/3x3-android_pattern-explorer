# 3×3 Pattern Explorer 

An interactive, mobile-friendly gallery of **389,112 valid Android-style 3×3 dot patterns explorer**, from 4 through 9 dots. Built with HTML, CSS, SVG, and vanilla JavaScript. No dependencies or build step.

## Features

- Chart of valid pattern counts for lengths 4–9
- Single-pattern viewer with numbered dots and previous/next/random controls
- Gallery with 20, 50, or 100 patterns per page
- Responsive 2-column phone, 3-column tablet, and 5-column desktop gallery
- Tap to open an enlarged modal; swipe or use arrow keys to browse
- Jump to a gallery page or choose a random page
- Indexed pattern generation without storing all patterns in memory


![](/images/pattern.jpg) ![](/images/pattern2.jpg)


## Run locally

Download or clone this repository and open `index.html` in a modern browser. No server or installation is required.

## Live Demo

https://sachadee.github.io/3x3-android_pattern-explorer/

## Google pageSpeed Insights

https://pagespeed.web.dev/analysis/https-sachadee-github-io-3x3-android_pattern-explorer/5mt0zq3shrdk2xl93715xk?utm_source=search_console&form_factor=mobile&hl=fr

## Pattern rules

- Each dot can be visited only once.
- A straight move passing through another grid dot is allowed only if that intermediate dot was already visited.
- Connection order matters.
- Only patterns containing 4–9 distinct dots are included.

| Dots | Valid patterns |
| ---: | ---: |
| 4 | 1,624 |
| 5 | 7,152 |
| 6 | 26,016 |
| 7 | 72,912 |
| 8 | 140,704 |
| 9 | 140,704 |
| **Total** | **389,112** |

## Project layout

```text
3x3-pattern-explorer/
├── index.html
├── README.md
├── LICENSE
├── .gitignore
└── .github/
    └── workflows/
        └── deploy.yml
```

## License

MIT.
