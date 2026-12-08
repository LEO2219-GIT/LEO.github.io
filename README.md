# My OSCP Journey — site

A static site built with [Jekyll](https://jekyllrb.com/) and the
[Just the Docs](https://just-the-docs.com/) theme, hosted free on GitHub Pages.

## Put it online (about 10 minutes, no coding)

### 1. Make a GitHub account
If you don't have one, sign up at <https://github.com/signup>. Pick a username you're
happy to show on the site — it becomes part of your web address.

### 2. Create the repository
- Click the **+** (top right) → **New repository**.
- **Repository name:** `oscp-journey` (or, for an address like `yourname.github.io`
  with no sub-path, name it exactly `yourname.github.io`).
- Set it to **Public**. Don't tick "Add a README" — this folder already has one.
- Click **Create repository**.

### 3. Upload these files
On the new repo's page, click **uploading an existing file**, then drag in
**everything inside this folder** (not the folder itself). Scroll down and click
**Commit changes**.

### 4. Set the config
Open `_config.yml` on GitHub (click it, then the pencil icon) and change:
- `url:` → `https://YOURNAME.github.io`
- `baseurl:` → `""` if the repo is named `yourname.github.io`,
  otherwise `"/oscp-journey"`.
- The GitHub aux link → your profile URL.

Commit the change.

### 5. Turn on GitHub Pages
- Repo → **Settings** → **Pages** (left sidebar).
- **Source:** *Deploy from a branch*. **Branch:** `main`, folder `/ (root)`. **Save.**
- Wait 1–2 minutes, refresh, and the page shows your live link.

Your site is live. Every time you upload or edit a file, GitHub rebuilds it automatically.

## Add a new box
1. Copy `_templates/box-template.md` into `boxes/` and rename it.
2. Fill in the four sections.
3. Add it as a row in `boxes/index.md` and on the home page table.
4. Drop screenshots in `assets/images/<boxname>/`.

## Preview on your own computer (optional)
Needs Ruby. Then:
```bash
bundle install
bundle exec jekyll serve
# open http://127.0.0.1:4000
```

## House rules
- Only publicly available practice boxes (PG Play, HTB, THM). No OffSec course-lab or
  exam machines.
- Never commit real keys, flags, hashes or credentials. `.gitignore` blocks `id_rsa*`
  and `*.key` as a safety net, but check before you commit.
