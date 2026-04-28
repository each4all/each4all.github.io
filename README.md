# each4all.dev

Public website for **each4all**, a studio of three independent developers.
Single static page, hosted on GitHub Pages with the custom domain
`each4all.dev`.

- **Hero / About / What We Make / Members / Contact / Footer** — single-page layout
- **Vanilla HTML + CSS** — no build step, no JavaScript
- **GitHub Pages** organization site (`each4all/each4all.github.io`)

## Local preview

Just open `index.html` directly in any browser, or serve the directory:

```sh
python3 -m http.server 8000
# → http://localhost:8000
```

## Deployment

### 1. Create the repository

The site is deployed from a GitHub **organization site** repository, which
must be named exactly `each4all.github.io`:

```sh
git init
git add .
git commit -m "Initial site"
git branch -M main
git remote add origin git@github.com:each4all/each4all.github.io.git
git push -u origin main
```

If the repo doesn't exist yet, create it on GitHub first under the `each4all`
organization with that exact name, then run the commands above.

### 2. Enable GitHub Pages

GitHub Pages is enabled automatically for organization site repositories.
After the first push, the site is live at `https://each4all.github.io/`.

To verify:

1. Repository → **Settings** → **Pages**
2. Source: `Deploy from a branch`, Branch: `main`, Folder: `/ (root)`
3. Wait ~1 minute for the first build

### 3. Connect the custom domain `each4all.dev`

The `CNAME` file in this repo already declares the domain. You must also
configure DNS at your registrar.

**A records** (apex `each4all.dev` → GitHub Pages IPs):

```
185.199.108.153
185.199.109.153
185.199.110.153
185.199.111.153
```

**AAAA records** (IPv6):

```
2606:50c0:8000::153
2606:50c0:8001::153
2606:50c0:8002::153
2606:50c0:8003::153
```

After DNS propagation (5 min – 24 h):

1. Repository → **Settings** → **Pages**
2. Custom domain: `each4all.dev` (already populated by the `CNAME` file)
3. Wait for the green check, then enable **Enforce HTTPS**

### 4. Verify before submitting to Apple Developer Program

- [ ] `https://each4all.dev` loads with valid HTTPS certificate
- [ ] Page is publicly accessible (open in incognito / different network)
- [ ] Organization name "each4all" appears in the hero
- [ ] About section explains what the organization does
- [ ] At least one member / project listed (no Lorem Ipsum)
- [ ] Contact email `all@each4all.dev` is reachable
- [ ] Domain matches the organization name registered with D-U-N-S

## Updating content

Edit `index.html` directly. Push to `main` — GitHub Pages rebuilds within
~1 minute.

## File structure

```
.
├── index.html          # All site content
├── styles.css          # Styles (light/dark auto)
├── assets/
│   └── favicon.svg     # Tab icon
├── CNAME               # Custom domain declaration
├── .nojekyll           # Disable Jekyll processing
├── .gitignore
└── README.md           # This file
```
