# Hey!! 🤖

![This is fine](https://media0.giphy.com/media/v1.Y2lkPTc5MGI3NjExbXd1eDlxMnFsbHhzMjlhaG5uMzd3NG11dTlqYTh4aWNqczJ5dng0byZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/2UCt7zbmsLoCXybx6t/giphy.gif)

# rashidraihan.github.io

My personal portfolio and blog, live at [rashidraihan.github.io](https://rashidraihan.github.io/).

Built with plain HTML, CSS, and JavaScript. No framework, no build step.

## Features

- Dark theme throughout, with a different colour theme and faint line-art background on each page (circuits, cars, nature, plus one per blog post that matches what the post is about)
- Blog with a working tag filter (`blog.html?tag=python`, etc.)
- RSS feed at `/rss.xml`, with a styled preview page for browsers
- Randomly-colored hover effects on links and tags
- Fully responsive layout

## Structure

```
index.html          Homepage
blog.html            Blog post listing, grouped by year
socials.html         Links to other places I'm online
blog/                Individual blog posts
images/projects/     Screenshots used in blog posts
rss.xml              RSS feed
rss-style.xsl        Makes rss.xml render as a readable page in-browser
styles.css           Layout, page colour themes, background layer
doodles.css          The background drawings (one per theme)
script.js
```

## Running locally

No build step needed. Clone the repo and open `index.html` in a browser,
or serve it with any static file server, for example:

```
python3 -m http.server
```

## License

Feel free to look around or borrow ideas.