# johannesstaufenberg.com

My personal site. Every change to this repository goes live automatically about a minute later.

## Add a post

1. Open the `_posts` folder and choose **Add file → Create new file**.
2. Name it with the date first, then a short name: `2026-12-15-my-new-post.md`
   The date sets where it shows up in the list. The short name becomes its link: johannesstaufenberg.com/my-new-post/
3. Paste this at the top, fill it in, and write the post underneath:

```
---
title: "My new post"
kind: Writing
summary: "One sentence that says what it's about."
---

First paragraph.

## A subheading

Another paragraph. **Bold**, *italic* and [links](https://example.com) work as usual.

> A pull quote.

- A list item
- Another one
```

4. Click **Commit changes**. That's it.

`kind` is one of `Writing`, `List` or `Visual`. It decides which tab the post shows under.

## Lists

For a `List` post, every bulleted list is shown as rows, like the home page.
Write each item as `Item — note` (with an em dash) to get two columns.
A `##` subheading right above a list becomes a group label.

```
## Books

- The first book — Why I liked it.
- The second book — Why I liked it.

## Films

- A film — One line about it.
```

Each item gets a small icon from the site it links to, loaded live (Wait But Why's logo, Nature's, and so on).
Papers linked through `doi.org` show their journal's icon (NEJM, Nature, Science, The Lancet…).
To pick a different icon, add it as the link's title: `[Title](https://example.com "icon:otherdomain.com")`.

## Images

Every image has one line underneath it: **Source:** and a link to where it came from. Nothing else.

1. Upload the image into the `images` folder (**Add file → Upload files**). JPG, PNG, WebP or SVG.
2. In the post, put it on its own line, with the source on the line right below:

```
![What the picture shows](images/my-photo.jpg)
Source: [Name of the original article](https://example.com/original)
```

For a post's main image (shown under the summary), add these to the top section instead:

```
image: images/my-map.png
source: https://example.com/original
source_title: "Name of the original article"
```

Images span the full width of the page. If an image is your own, leave out the source line.

## Interactive visuals

A visual can be a whole web page, for example one Claude made. Put the HTML file in the `visuals` folder and point the post at it:

```
embed: visuals/my-chart.html
source: https://example.com/original
source_title: "Name of the original"
```

It shows full width under the summary and sizes itself to fit. (A claude.ai link can't be embedded directly; ask Claude to copy the artifact into `visuals` instead.)

## Edit or remove a post

Open the file in `_posts`, then use the pencil icon to edit it or **⋯ → Delete file** to remove it.

## Change the About text

It's near the top of `index.html`, in the section that starts with `<section id="about"`.
