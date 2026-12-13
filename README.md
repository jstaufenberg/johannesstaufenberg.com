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

## Images

1. Upload the image into the `images` folder (**Add file → Upload files**). JPG, PNG, WebP or SVG.
2. In the post, put it on its own line. The text in the square brackets becomes the caption:

```
![What the picture shows.](images/my-photo.jpg)
```

The image fits the text column. To make it span the full page width, add `"wide"`:

```
![What the map shows.](images/my-map.png "wide")
```

For a main image shown under the summary (Visual posts show it full width), add two lines to the top section:

```
image: images/my-map.png
caption: "What the map shows."
```

## Edit or remove a post

Open the file in `_posts`, then use the pencil icon to edit it or **⋯ → Delete file** to remove it.

## Change the About text

It's near the top of `index.html`, in the section that starts with `<section id="about"`.
