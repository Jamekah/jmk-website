# JMK IT Solutions — Website

Single-page marketing website for JMK IT Solutions, deployed via GitHub Pages.

## Project Structure

```
jmk-website/
├── index.html        ← the entire site (HTML + CSS + JS in one file)
├── 404.html          ← branded "page not found" served by GitHub Pages
├── .nojekyll         ← tells GitHub Pages to skip Jekyll processing
├── .gitignore        ← standard ignores
└── README.md         ← this file
```

The site is a single self-contained HTML file with all CSS and JavaScript inlined. External resources (Google Fonts, brand logos, OpenStreetMap) load from public CDNs at runtime.

## Deployment to GitHub Pages

### 1. Create a GitHub repository

On [github.com](https://github.com/new), create a new **public** repository named `jmk-website` (or any name you like). Don't initialise it with a README — push from local instead.

### 2. Push the files

From this folder:

```bash
git init
git add .
git commit -m "Initial commit – JMK IT Solutions website"
git branch -M main
git remote add origin git@github.com:<your-username>/jmk-website.git
git push -u origin main
```

### 3. Enable GitHub Pages

1. On GitHub, go to your repo → **Settings** → **Pages**
2. Under **Source**, select **Deploy from a branch**
3. Choose branch **`main`** and folder **`/ (root)`**
4. Click **Save**

GitHub will build and deploy within ~1 minute. Your site goes live at:

```
https://<your-username>.github.io/jmk-website/
```

### 4. (Optional) Connect your custom domain

Since you own `jmkits.net`, you can serve the site from there:

1. In your DNS provider, create these records pointing to GitHub Pages:
   - **A records** for the apex domain `jmkits.net` pointing to:
     ```
     185.199.108.153
     185.199.109.153
     185.199.110.153
     185.199.111.153
     ```
   - **CNAME record** for `www.jmkits.net` pointing to `<your-username>.github.io`

2. In your repo, create a file named `CNAME` (no extension) at the root with one line:
   ```
   jmkits.net
   ```
   Or for the `www` subdomain:
   ```
   www.jmkits.net
   ```

3. Push the CNAME file. In **Settings → Pages**, GitHub will detect the domain and let you enable **Enforce HTTPS** once the certificate provisions (usually within a few minutes).

## Editing Content

Everything lives in `index.html`. Open it in your editor — the file is sectioned with comment dividers (`HERO`, `ABOUT`, `SERVICES`, `TECH STACK`, `CONTACT`, `FOOTER`) for easy navigation.

To update content:
- **Text:** edit directly in the HTML
- **Colors:** modify CSS variables in the `:root` block at the top of the `<style>` section
- **Services / tech stack:** add or remove cards in the corresponding sections
- **Map location:** change the `bbox` and `marker` coordinates in the OpenStreetMap iframe `src`

After editing, commit and push — GitHub Pages auto-redeploys on every push to `main`.

```bash
git add .
git commit -m "Update content"
git push
```

## Local Preview

Just open `index.html` directly in your browser — no build step or server required. For accurate testing of relative links and the 404 page behavior, run a quick local server:

```bash
# Python 3
python3 -m http.server 8000

# Or with Node
npx serve .
```

Then visit `http://localhost:8000`.

## Design Notes

- **Theme colours:** Dark navy `#0B1D3A`, gold `#C9A040`, white, with cyan `#38BDF8` accent
- **Fonts:** Cormorant Garamond (headings) + Outfit (body) via Google Fonts CDN
- **Animation:** Canvas-based particle network in the hero, subtle reveal-on-scroll, hover effects on service and tech cards
- **Map:** OpenStreetMap embed pointing to downtown Port Moresby (no API key required)
- **Brand logos:** Loaded from `cdn.simpleicons.org` with automatic monogram fallback if any logo fails

## Browser Support

Modern evergreen browsers (Chrome, Firefox, Safari, Edge — last 2 versions). Uses CSS Grid, Custom Properties, Backdrop Filter, and Intersection Observer.
