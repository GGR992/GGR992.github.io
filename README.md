# Gabi Rosu – CV website

This repository is Gabi's personal CV website. When it is public and GitHub Pages is on,
it is live at **https://ggr992.github.io/**.

## What is in here

| File | What it is |
|---|---|
| `index.html` | The whole website: text, design and a little script, all in one file. |
| `Gabi_Rosu_CV.pdf` | The PDF that the "Download CV (PDF)" buttons give to visitors. It is the same page, printed. |
| `.nojekyll` | An empty file that tells GitHub to publish the files exactly as they are. Leave it alone. |

There is nothing to install and nothing to build.

## How to change some text (in the browser, no tools needed)

1. Open https://github.com/GGR992/GGR992.github.io and click `index.html`.
2. Click the pencil icon (top right of the file, "Edit this file").
3. Press `Ctrl + F` and type the text you want to change, for example your email address.
   Change it in **every** place it appears (the email is in 4 places: near the top in the
   `application/ld+json` block, in the print line under your name, and twice in the Contact section).
4. Click the green **Commit changes...** button, then **Commit changes** again.
5. Wait 1 to 2 minutes and refresh https://ggr992.github.io/ to see the change.

## How to update the PDF after changing the text

1. Open https://ggr992.github.io/ in Chrome or Edge.
2. Press `Ctrl + P`. Set **Destination** to **Save as PDF**, and under **More settings** untick
   **Headers and footers**.
3. Save it as `Gabi_Rosu_CV.pdf`.
4. In this repository click **Add file → Upload files**, drop the new PDF in, and commit.
   It replaces the old one.
