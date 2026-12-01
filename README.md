# Podcaster

A static mock-up of a small podcast app, built with **HTML5 and CSS3 only** (no JavaScript, no CSS frameworks, no preprocessors) for the DIW module.

The visual style is inspired by risograph-printed illustrations: forest-green ink on cream paper, a dotted blue sky, and coral and mustard accents. Every podcast cover is an original illustration made for this project.

## 🔗 Live demo

**[View Podcaster on GitHub Pages](https://nerenererr.github.io/podcaster/)**

## Views

| View | File | Contents |
|---|---|---|
| Podcast list | `index.html` | Podcast-count badge, search field (visual only), and a 4-column grid of 12 podcast cards with circular covers that overlap the top of each card |
| Podcast detail | `podcast.html` | Sidebar with cover, title, author and description, an "Episodes: 12" card, a table of episodes (Title, Date, Duration), and recommendations |
| Episode detail | `episode.html` | The same sidebar (linked back to the podcast), the episode title, an HTML description and a native `<audio controls>` player |

All three pages share a header with the **Podcaster** logo (a link to `index.html`), the main navigation, and a loading indicator in the top-right corner. The indicator is animated with `@keyframes` and fades out after about one second using `animation-fill-mode: forwards`.

## Folder structure

```
podcaster/
├── index.html          # Podcast list
├── podcast.html        # Podcast detail
├── episode.html        # Episode detail
├── css/
│   └── styles.css      # All styles, ordered by sections
└── README.md
```

All media is hosted on **Cloudinary** and linked by URL, so nothing is stored in the repository: the podcast covers (`cover01` … `cover12`), the background illustration (`hills`), the favicons (`favicon`, `favicon32`, `appleTouchIcon`), the episode audio (`episode01`) and the screenshots in this README.

## How to view it

- **Online:** open the [live demo](https://nerenererr.github.io/podcaster/).
- **Locally:**
  1. Clone the repository:
     ```bash
     git clone https://github.com/YOUR_GITHUB_USER/podcaster.git
     ```
  2. Open `index.html` in Chrome, or right-click it in VS Code and choose **Open with Live Server**.

## Technical highlights

- **Semantic HTML:** `header`, `nav`, `main`, `aside`, `section`, `article` and `table` (with `thead`, `tbody`, `caption` and `scope`), one `h1` per page, `lang`, `alt` text and meta tags. All pages pass the W3C validator with no errors.
- **Layout:** Flexbox for the header and the sidebar + content layout; CSS Grid for the podcast grid. The header stays fixed and only the main panel scrolls.
- **CSS organisation:** camelCase names for classes, ids and custom properties (e.g. `podcastCardImage`, `--colorInk`), colours and design tokens in `:root`, and a single stylesheet split into numbered sections.
- **Interaction:** `:hover`, `:focus-visible` and `:active` on links, cards and the search field, with `transition` on the card effects.
- **Responsive:** the grid always shows 4 fluid columns that shrink with the screen, the sidebar stacks above the content below 900 px, and the header turns into a top bar.
- **Accessibility:** text contrast of at least 4.5:1 (3:1 for large headings), a visible focus ring with at least 3:1 contrast, a visually hidden `label` for the search field, and support for `prefers-reduced-motion`.

## Screenshots

### Podcast list
![Podcast list](https://res.cloudinary.com/dbtuho5h0/image/upload/v1796133860/Captura_de_pantalla_2026-12-01_101914_nwikr7.png)

### Podcast detail
![Podcast detail](https://res.cloudinary.com/dbtuho5h0/image/upload/v1796133861/Captura_de_pantalla_2026-12-01_101929_oj2vg4.png)

### Episode detail
![Episode detail](https://res.cloudinary.com/dbtuho5h0/image/upload/v1796133861/Captura_de_pantalla_2026-12-01_101947_oa0irt.png)
