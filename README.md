# Free Blogspot Theme

A clean, modern, warm-editorial **Blogger (Blogspot)** XML theme (`b:layoutsVersion='3'`) built for fast, distraction-free blogging with built-in dark mode, zero external JS framework bloat, and no forced Blogger attribution in the footer.

## Features

- **Modern Editorial Layout**:
  - **2-Tier Masthead Header** with top brand strip, blog title & description, pill-shaped search bar, and full-width horizontal navigation bar (`PageList`).
  - **Full-Width Dark Featured Story (`FeaturedPost`)** split hero card at the top of the homepage.
  - **Left Sticky Sidebar + Right Horizontal Article Feed** on desktop, collapsing cleanly to a slide-out mobile drawer on tablets/phones.
  - **Distraction-Free Single Post Reader** (`840px` centered reading column) with a live **Reading Progress Bar**, automatic **Reading Time Badge**, clean typography (`Bricolage Grotesque`, `Plus Jakarta Sans`, `Newsreader`, `JetBrains Mono`), styled blockquotes, tables, and code blocks.
  - **3-Column "More Stories" Shelf** (`PopularPosts`) below articles.
- **Built-in Light & Dark Mode**: Persists user preference in `localStorage` and respects `prefers-color-scheme`.
- **Clean Footer**: Automatically uses your blog title and homepage URL (`data:blog.title` / `data:blog.homepageUrl`) with a smooth "Back to top" button and no `Powered by Blogger` branding.
- **Blogger Theme Designer Ready**: Includes standard `<Variable>` groups so you can customize colors and widths from **Theme → Customize**.

## Installation

1. Download [`free-blogspot-theme.xml`](./free-blogspot-theme.xml) from this repository.
2. Open your **Blogger Dashboard** → **Theme**.
3. *(Recommended)* Click the dropdown arrow next to **Customize** → **Backup** to save your current theme.
4. Click **Customize** dropdown → **Restore** → **Upload** and select `free-blogspot-theme.xml` (or choose **Edit HTML**, replace everything with the contents of `free-blogspot-theme.xml`, and save).

## Customization

- **Colors & Widths**: Go to **Theme → Customize** to adjust `Main Color` (`#d94e28`), background color, post border radius, and sidebar width.
- **Top Navigation Menu**: Go to **Layout → Page List (Top)** to add pages or custom links.
- **Featured Story**: Go to **Layout → Featured Post** to pick a specific post or automatically highlight your latest post.
- **Sidebar Widgets**: Manage **About Editor**, **Explore Topics (Labels)**, and **Archive** directly in **Layout → Sidebar**.

## Repository Contents

```text
free-blogspot-theme/
├── free-blogspot-theme.xml   # Ready-to-upload Blogger XML theme
├── README.md                 # Documentation & setup guide
├── CHANGELOG.md              # Version history
├── LICENSE                   # MIT License
└── .gitignore
```

## License

Released under the [MIT License](./LICENSE). Free for personal and commercial Blogspot blogs.
