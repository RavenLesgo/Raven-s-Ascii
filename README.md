# Raven's Ascii App

Convert any image into colored ASCII art right in your browser. No installs, no dependencies, no server — just open and drop a picture.

## Features

- **Drag & drop** or file picker — load an image in one action
- **Color mode** — every character is colored to match the original pixel
- **Adjustable width** — from 40 to 300 characters, live re-render
- **Auto-contrast** — stretches brightness so dark areas don't turn into mush
- **70-level character table** — smooth transitions from dense (`@`) to sparse (` `)
- **Export** — save the result as plain `.txt` or color `.html`
- **Works everywhere** — desktop, tablet, mobile; Chrome, Firefox, Edge, Safari

## Usage

1. Open `index.html` in any modern browser.
2. Drop an image onto the dashed area, or click **Open Image**.
3. Adjust **Width** and toggle **Color** to taste.
4. Click **Save TXT** or **Save HTML** to export.

That's it. Everything runs locally in your browser — images are never uploaded anywhere.

## How it works

1. The image is drawn onto an off-screen `<canvas>` scaled down to the chosen width.
2. Pixel brightness is computed with the standard luma formula `0.299R + 0.587G + 0.114B`.
3. Brightness values are auto-contrasted across the full 0–255 range.
4. Each pixel maps to a character from a 70-level density table.
5. In color mode, each character is wrapped in a `<span>` with the pixel's `rgb()` color.
6. The result is rendered into a `<pre>` block; export just serializes that HTML or plain text.

## Character table

```
@$B%8&WM#*oahkbdpqwmZO0QLCJUYXzcvunxrjft/\|()1{}[]?-_+~<>i!lI;:,"^`'. 
```

Ordered from densest (darkest) to lightest.

## Tech stack

- Plain HTML + CSS + vanilla JavaScript
- No frameworks, no build step, no dependencies
- Single file: `index.html`

## Hosting

Static site — deploy anywhere:

- **Netlify Drop**: drag `index.html` onto [app.netlify.com/drop](https://app.netlify.com/drop)
- **GitHub Pages**: push to `main`, enable Pages in Settings → Pages

## License

MIT — do whatever you want.
