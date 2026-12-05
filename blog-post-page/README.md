# Blog Post Page

In this project, you are required to build a single HTML page that represents one blog post.\
The focus is on the structure that a reader, a screen reader, and a search engine will all see.

https://roadmap.sh/projects/blog-post-page

## Goal

- Learn how to mark up long-form content in HTML.
- Build a single blog post page that uses semantic regions.

## Requirements

### 1. Page Regions

- Use `<header>` for the site name and primary navigation.
- Use `<main>` to contain the primary content.
- Use a single `<article>` for the blog post itself.
- Use `<footer>` for closing content, such as copyright.

### 2. Heading Hierarchy

- Use one `<h1>` for the post title.
- Use `<h2>` and `<h3>` for subsections inside the article.
- Do not skip heading levels.

### 3. Text Elements

- Use `<p>` for paragraphs.
- Use `<ul>` or `<ol>` for lists.
- Use `<blockquote>` for quoted text and `<cite>` for
  the source title.
- Use `<code>` for inline code.
- Use `<pre>` with `<code>` for preformatted code blocks.

### 4. Semantic Emphasis

- Use `<em>` for stress emphasis.
- Use `<strong>` for importance.
- Avoid using these elements purely for visual styling.

### 5. Descriptive Links

- Use descriptive link text for every hyperlink.
- Avoid generic phrases such as "click here" or "read more".
- Ensure the link text describes its destination.

### 6. Images and Captions

- Include one image inside the article.
- Wrap the image in a `<figure>` element.
- Use `<figcaption>` to provide a caption.
- Provide descriptive `alt` text on the `<img>` element.
- Remember that a caption is not a replacement for alternative text.

### 7. Head Metadata

Include the following metadata inside the `<head>` element:

- `<title>` — Document title.
- `<meta charset="UTF-8">` — Character encoding.
- `<meta name="viewport">` — Viewport configuration.
- `<meta name="description">` — A brief summary of the post.
