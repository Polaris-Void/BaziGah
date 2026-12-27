# Publishing brief — BaziGah (بازی‌گاه)

You are my personal AI agent, connected to my GitHub account through MCP.
Publish the project exactly as specified below. Do not improvise, do not
rename anything, and do not add or remove files. When you are done, report
back the repository URL, the GitHub Pages URL, and the release URL.

## Files you have been given (6 files)

Upload **all six files to the root of the `main` branch**. No folders,
no subdirectories, no extra files (no LICENSE, no .gitignore, no
SECURITY.md — nothing beyond these six):

| File | What it is |
| :--- | :--- |
| `index.html` | The whole app — BaziGah, 27 bilingual math games in one offline HTML file |
| `README.md` | Documentation (English) |
| `README.FA.md` | Documentation (Persian) |
| `PREVIEW.png` | Hero image — English interface |
| `PREVIEW.FA.png` | Hero image — Persian interface |
| `prompt.md` | This brief |

Do not edit the contents of any file. Upload them byte-for-byte as given.
For reference, `index.html` is 504,423 bytes with SHA-256:

```
358ff5f07dcde1f83b561d04cffe9af339edd7ff8dd38f389fabc5ddbdb54b22
```

## Step 1 — Create the repository

- **Owner:** `Polaris-Void` (my account)
- **Repository name:** `BaziGah` — exactly this spelling and capitalization
- **Visibility:** Public
- **Default branch:** `main`
- Do **not** initialize it with a README, .gitignore, or license template;
  the six files above are the entire initial content.
- If a repository named `BaziGah` already exists on the account, **stop and
  report it to me**. Do not overwrite, delete, or force-push anything.

## Step 2 — Description and topics (tags)

Set the repository **description** to exactly this text:

```
BaziGah — بازی‌گاه: 27 bilingual (EN/FA) math games & interactive labs in one 100% offline HTML file. No install, no network, no tracking — just open and play.
```

Set the repository **topics** to exactly these tags (lowercase, as written):

```
math-games
educational-games
math-education
interactive-learning
persian
farsi
bilingual
rtl
offline
single-file
html5-game
vanilla-javascript
no-dependencies
geometry
algebra
fractals
```

## Step 3 — Upload the files

Commit all six files to the **root of `main`** in a single commit if your
tools allow it, otherwise in as few commits as possible. Suggested commit
message:

```
Initial release — BaziGah v5: 27 bilingual math games, single-file, 100% offline
```

After uploading, verify that the repository root contains exactly:
`index.html`, `README.md`, `README.FA.md`, `PREVIEW.png`,
`PREVIEW.FA.png`, `prompt.md` — and nothing else, in no folder.

## Step 4 — Enable GitHub Pages

- Enable **GitHub Pages** for the repository.
- **Source:** Deploy from a branch
- **Branch:** `main`, folder `/ (root)`
- The site will be served at `https://polaris-void.github.io/BaziGah/`
- Set that URL as the repository's **website/homepage** field.
- Wait until the Pages deployment finishes, then open the URL and verify
  the BaziGah hub loads (title: “BaziGah — بازی‌گاه”, 27 game cards).

## Step 5 — Publish release v5

Create a GitHub **Release** with exactly these properties:

- **Tag:** `v5` — create this tag on the `main` branch (latest commit)
- **Release name / title:** `v5` — exactly this, nothing more
- **Target:** `main`
- **Asset:** a copy of the uploaded `index.html`, renamed to **`BaziGah.html`**
  (the repository name + `.html`). The asset must be byte-for-byte identical
  to `index.html` — same 504,423 bytes, same SHA-256 given above. Only the
  file name changes.
- Do not mark it as a pre-release. It is the latest release.
- If a tag or release named `v5` already exists, **stop and report it to
  me**. Do not delete or replace it.

Use exactly these release notes:

```markdown
# BaziGah v5 — بازی‌گاه

A pocket arcade of **27 math games** in a single HTML file — English & Persian, night & day, 100% offline.

Download **`BaziGah.html`** below and double-click it. No install, no network, no tracking — the games, fonts and sounds are all inside the file. It also runs from a USB stick or on a phone.

- 27 games in 5 categories: Arithmetic, Geometry, Integers & Algebra, Logic & Strategy, Interactive Labs
- Fully bilingual EN ⇄ فارسی with native RTL, Persian digits and bilingual search
- Night & day themes, procedural sound, favorites and local records
- Deep links to any game, e.g. `#lang=fa&theme=dark&game=sieve`

---

شهربازی جیبیِ **۲۷ بازی ریاضی** در یک فایل HTML — فارسی و انگلیسی، شب و روز، صددرصد آفلاین.

فایل **`BaziGah.html`** را از پایین دانلود و دابل‌کلیک کنید. بدون نصب، بدون شبکه، بدون ردیابی — بازی‌ها، فونت‌ها و صداها همه داخل خود فایل‌اند. از روی فلش یا روی گوشی هم اجرا می‌شود.

- ۲۷ بازی در ۵ دسته: حساب، هندسه، اعداد صحیح و جبر، منطق و راهبرد، آزمایشگاه تعاملی
- کاملاً دوزبانه فارسی ⇄ English با راست‌چین بومی، ارقام فارسی و جست‌وجوی دوزبانه
- تم شب و روز، صدای ساخته‌شده، علاقه‌مندی‌ها و رکورد محلی
- لینک عمیق به هر بازی، مثلاً `#lang=fa&theme=dark&game=sieve`
```

## Step 6 — Verify and report

Before reporting back, check every item:

- [ ] Repository `Polaris-Void/BaziGah` exists and is public
- [ ] Description and all 16 topics are set exactly as specified
- [ ] Root of `main` contains exactly the six files, in no folder
- [ ] `README.md` renders on the repository home page with the preview
      image and badges visible
- [ ] GitHub Pages is enabled from `main` / root and
      `https://polaris-void.github.io/BaziGah/` loads the arcade
- [ ] Repository website field points to the Pages URL
- [ ] Release `v5` exists with tag `v5`, title `v5`, and one asset named
      `BaziGah.html` identical to `index.html` (504,423 bytes)

Then report to me, in Persian, with the three links: repository, GitHub
Pages site, and the v5 release.
