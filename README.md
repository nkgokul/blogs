# Blogs

Blog posts by Gokul N K, published with GitHub Pages at <https://nkgokul.github.io/blogs/>.

## Add a post

1. Create `_posts/YYYY-MM-DD-title.md`.
2. Start it with this front matter, then write the post in Markdown:

   ```
   ---
   layout: post
   title: "Your title"
   date: 2026-12-13 20:30:00 +0530
   author: Gokul N K
   ---
   ```

3. Commit and push to `main`. GitHub Pages rebuilds the site in about a minute.

A post dated in the future is not published until that time.

## Preview on your machine

```
bundle install
bundle exec jekyll serve
```

Then open <http://localhost:4000/blogs/>.
