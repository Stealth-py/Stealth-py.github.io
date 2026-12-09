# Neemesh Yadav — homepage

A single-page academic site. GitHub Pages builds it automatically; no plugins, no build setup.

## Updating (the only files you'll touch)

| To change…            | Edit                       |
|-----------------------|----------------------------|
| Bio                   | `index.md`                 |
| News                  | `_data/news.yml` (add at top) |
| Publications          | `_data/publications.yml` (add at top) |
| Name, tagline, links  | `_config.yml`              |
| Photo / CV            | replace `images/profile.jpg` / `files/Neemesh_CV.pdf` |

**Add a news item:** put this at the top of `_data/news.yml`
```yaml
- date: Dec 2026
  text: Our paper on X was accepted to **ACL 2027**!
```

**Add a paper:** put this at the top of `_data/publications.yml`
```yaml
- title: "Paper title"
  authors: "Neemesh Yadav, Coauthor One, Coauthor Two"   # your name is bolded automatically
  venue: ACL 2027
  year: 2027
  links:
    paper: https://aclanthology.org/...
    arxiv: https://arxiv.org/abs/...
    code: https://github.com/...
```
You can edit these right on github.com (pencil icon) and the site updates in a minute or two.

## Publishing
1. Replace the contents of your `stealth-py.github.io` repo with this folder (keep `.git` if you're doing it locally).
2. In the repo: **Settings → Pages → Build and deployment → Deploy from a branch**, pick your default branch and `/ (root)`.

## Preview locally (optional)
```bash
gem install jekyll
jekyll serve      # then open http://localhost:4000
```

## Styling
All styling is in `assets/style.css`. The accent colour is `--accent` at the top. Dark mode follows the visitor's system setting.
