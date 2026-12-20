# biyolokum.com

This is an archive of Düygü's blog *"Wherever you go, there you are."* (biyolokum.com, 2005–2021), once a
WordPress blog and now a small [Jekyll](https://jekyllrb.com/) site served by GitHub Pages. Every post is a
Markdown file, and its comments are a YAML file next to it.

It maintains all links from the old original, so nothing is lost. BUT, the comments are no longer dynamic (more
on that below).

## Run it on your computer

Yes you can have ailenizin biyoloku render on your very own computer machine.

As long as you have **Ruby** with **Bundler**.

- macOS: the Ruby that comes with macOS is too old :/ Install a current one with [Homebrew](https://brew.sh/)
  (`brew install ruby`) and follow the note it prints to put it on your `PATH`.
- Linux: install `ruby`, `ruby-dev` and `build-essential` (or your distribution's equivalents).
- Windows: use Linux .. or [RubyInstaller](https://rubyinstaller.org/) (the "with Devkit" version).

Check with `ruby -v` and `bundle -v`. Then, in this folder:

```bash
# once: install Jekyll and the GitHub Pages plugins into ./vendor (nothing is installed system-wide)
bundle config set --local path vendor/bundle
bundle install

# every time: build the site and serve it
bundle exec jekyll serve
```

Open <http://127.0.0.1:4000>. While `jekyll serve` runs it rebuilds the site whenever a file changes;
reload the page to see the change. Stop it with `Ctrl-C`.

To only build the site, run `bundle exec jekyll build`; the result is in `_site/` (which is not committed).

The `Gemfile` uses the `github-pages` gem, so the local build uses the same Jekyll version and plugins as
GitHub does. It also lists a few gems (`csv`, `base64`, ...) that Ruby 3.4 no longer includes but Jekyll
3.x needs.

## Where things are

This archival effort required Koray and Meren beyler to turn everything into a simple Jekyll site. The following table
shows where things are in the repo:

| Path | What it is |
|---|---|
| `_posts/YYYY-MM-DD-slug.md` | The posts: title, date, categories and thumbnail on top, the text in Markdown below. |
| `_data/comments/<slug>.yml` | The comments of each post (author, website, date, text in Markdown). The file name is the post's slug. |
| `_data/categories.yml` | Category slugs and the names shown on the site. |
| `index.html` | The main page: all posts by year, with a thumbnail, date, title and comment count. |
| `kategoriler.html` | All categories and their posts. |
| `duygu-the-biyolokum-kimdir.md`, `turkce-bilim-bloglari-ve-web-siteleri-listesi.md` | The two standalone pages. |
| `_layouts/`, `_includes/` | The page templates: the frame of every page, a post with its comments, the sidebar. |
| `assets/css/biyolokum.css` | The style: the colors and pictures of the old WordPress theme on a modern layout. |
| `assets/img/` | The posts' pictures. `assets/images/` holds the theme's (the banner, the background). |
| `_config.yml` | Site settings, including the Markdown options. |

### A post

You can add new posts, and things will work out. Here is an example front matter for a new one:

```markdown
---
title: Ay ben neredeydim bunca zeman?
date: 2027-01-15
categories: [victory-is-mine]
image: /assets/img/19563748b0c18b36.jpg
---

Gel otur bakiim. Anlatacak tonla şey var. ...
```

- `categories` are the slugs from `_data/categories.yml`.
- `image` is the picture on the main page; without it the post gets the kingfisher from the banner.
- A post's address comes from its date and file name: `2013-09-29-okyanus-suyu-damlasinda-harikalar-dunyasi.md`
  is served at `/2013/09/okyanus-suyu-damlasinda-harikalar-dunyasi/`, the address it had on WordPress. The three
  posts whose WordPress address has a `…` or `’` in it set `permalink` (and `slug`) explicitly.
- A few kramdown extras keep the original look: `{: .center}` under a paragraph centers it, `{: .caption}`
  marks a picture with its caption, `![](...){: .missing}` is a picture whose original host is gone (shown faded).
- A line break inside a paragraph is a line break on the page (`hard_wrap` in `_config.yml`), and quotes and
  dashes are printed as typed.

### Comments

Comments are no longer dynamic, and they are simply archived static history. New posts will not have new comments.

`_data/comments/okyanus-suyu-damlasinda-harikalar-dunyasi.yml`:

```yaml
- id: 73618
  author: Biyolokum
  url: http://www.biyolokum.com
  date: 2013-09-29 06:48:00
  body: |
    Kendime not: bi kere yazmaya başlayınca, çorap söküğü gibi geliyormuş.
```

The `id` is the comment's WordPress number, so old links such as `#comment-73618` still work. Very fancy.

It is possible to bring dynamic comments back to the site though, especially if Duygu starts writing again. We
can integrate Disqus for new comments, while maintaining the old comments blah blah.

## History

How did we get here?

- The blog ran on WordPress from 2005 on (old times, no judge). Koray saved it as static HTML pages (`site/`),
  since the server hosted WordPress was coming to an end. Meren then turned the stored content into
  this Jekyll site: 196 posts and 2 pages, converted to Markdown and checked word for word against the saved pages.
- Of 1,180,441 comments, 2,939 genuine ones are kept (2005–2022, plus 2 from 2023). The bot flood from
  2023-06 on, a few older spam comments and trackback pings were dropped.
- 692 of 887 pictures were saved into `assets/img/`. The others were on hosts that no longer exist (old
  Picasa, Blogger, ...); they still point at their old address and are shown faded :/ There are also some
  that require permission from Google Photos. There may be a way to save them, but it will require some
  additional effort from all parties.
