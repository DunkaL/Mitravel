# Mitravel

A responsive one-page website for travel inspiration — built with HTML, CSS, and
vanilla JavaScript.

[![Live Demo](https://img.shields.io/badge/Live%20Demo-dunkal.github.io%2FMitravel-73AFBA?style=for-the-badge&logo=githubpages&logoColor=white)](https://dunkal.github.io/Mitravel/)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Swiper](https://img.shields.io/badge/Swiper.js-6332F6?style=flat-square&logo=swiper&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)

## Live Demo

https://dunkal.github.io/Mitravel/

## Preview

[![Mitravel — full-page preview](screenshot.jpg)](screenshot.jpg)

_Click the image to open the full-page screenshot._

## Features

- **Hero slider** — full-screen slides with background videos, play buttons, and
  fade transitions.
- **Become A Travel Pro** — four illustrated cards highlighting travel content.
- **Featured Stories** — large cover story with a sidebar list of additional
  articles.
- **Featured Videos** — centered carousel of video slides with playback
  controls.
- **Newsletter section** — call-to-action block with a subscription form.
- **Inspirations** — responsive grid of image and quote cards.
- **Footer** — navigation columns and an email subscription form.
- **Responsive layout** — adaptive styles for desktop, tablet, and mobile
  screens.
- **Mobile menu** — slide-out navigation toggled by the burger button.

## Tech Stack

| Layer          | Technology                         | Purpose                                                      |
| -------------- | ---------------------------------- | ------------------------------------------------------------ |
| Markup         | HTML5                              | Semantic page structure and all sections                     |
| Styling        | CSS3                               | Custom properties, `@font-face`, Flexbox/Grid, media queries |
| Interactivity  | Vanilla JavaScript (ES6)           | Sliders, mobile menu, video playback controls                |
| Slider library | [Swiper.js](https://swiperjs.com/) | Hero fade slider and featured videos carousel                |
| Mail handler   | PHP                                | Optional server-side email form handler                      |
| Fonts          | Local WOFF/WOFF2                   | Helvetica Neue, Playfair Display, SF Pro/Compact Text        |
| Media          | Local images and MP4 videos        | Hero backgrounds, cards, and featured videos                 |

## Architecture

```text
Mitravel/
├── index.html          # Single-page markup (hero, stories, videos, newsletter, inspirations, footer)
├── css/
│   └── style.css       # Global styles, design tokens, @font-face rules, responsive breakpoints
├── js/
│   └── main.js         # Swiper initialization, menu toggle, video play/pause logic
├── libs/
│   ├── swiper.min.css  # Swiper.js styles
│   └── swiper.min.js   # Swiper.js library
├── img/                # Images, avatars, icons, and SVG arrows
├── fonts/              # Local web fonts (WOFF and WOFF2)
├── videos/             # Background and featured MP4 videos
├── mail.php            # PHP script that sends form data by email
├── screenshot.jpg      # Full-page screenshot used in this README
└── README.md
```
