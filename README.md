# Mike Fortier Jr. — Portfolio Site

## File Structure

```
portfolio/
  index.html          ← Home page
  style.css           ← Shared stylesheet (all pages link to this)
  images/             ← Drop your images here
  work/
    cdn-redesign.html ← CDN case study
    mobile-game.html  ← Game case study
    smart-home.html   ← Smart home case study
```

## Adding Images

Every image slot has an HTML comment showing exactly what to do.
Find lines that look like this:

```html
<!-- Replace with: <img src="images/cdn-hero.jpg" alt="CDN Platform Redesign"> -->
<span class="img-placeholder">Screenshot / detail crop</span>
```

To add an image:
1. Drop your image file into the `images/` folder
2. Delete the `<span class="img-placeholder">...</span>` line
3. Uncomment the `<img>` line and update the filename if needed

Note: Images in the `work/` pages use `../images/` paths (one level up).

### Image list you'll need:

**Home page:**
- `images/cdn-hero.jpg` — CDN project card image
- `images/game-card.jpg` — Game phone frame image
- `images/home-card.jpg` — Smart home tablet image
- `images/photo.jpg` — Your headshot for the About section

**CDN case study:**
- `images/cdn-hero.jpg` — Hero image (can reuse from home)
- `images/cdn-01-git.jpg` — Git workflow / branching UI
- `images/cdn-02-portable.jpg` — Object model / portability
- `images/cdn-03-day0.jpg` — Onboarding in primary interface
- `images/cdn-04-opinionated.jpg` — Recommendations / guidance
- `images/cdn-05-language.jpg` — Terminology comparison
- `images/cdn-06-simplify.jpg` — Settings panel / simplified controls

**Game case study:**
- `images/game-screen-1.jpg` — Phone showcase screen 1
- `images/game-screen-2.jpg` — Phone showcase screen 2 (card/loadout)
- `images/game-screen-3.jpg` — Phone showcase screen 3 (gameplay)
- `images/game-detail-1.jpg` — Gallery: UI detail
- `images/game-detail-2.jpg` — Gallery: Card interface
- `images/game-detail-3.jpg` — Gallery: Menu / effects
- `images/game-detail-4.jpg` — Gallery: Visual style detail

**Smart home case study:**
- `images/home-hero.jpg` — Tablet hero image
- `images/home-tier1.jpg` — Home dashboard view
- `images/home-tier2.jpg` — Room dashboard
- `images/home-tier3.jpg` — Floorplan view

## Deploying to GoDaddy

### If you have GoDaddy web hosting:
1. Log into your GoDaddy account
2. Go to My Products → Web Hosting → Manage
3. Open the File Manager (or use FTP/SFTP)
4. Navigate to the `public_html` folder
5. Upload ALL files maintaining the folder structure:
   - `index.html` and `style.css` go in `public_html/`
   - The `work/` folder goes in `public_html/work/`
   - The `images/` folder goes in `public_html/images/`
6. Make sure mikefjr.com points to your hosting (it probably already does)
7. Visit mikefjr.com to verify

### If you only have the domain (no hosting):
You'll need to add hosting. Options:
- **GoDaddy Economy Hosting** (~$6/mo) — simplest since your domain is already there
- **Netlify** (free) — drag and drop the portfolio folder, then point your GoDaddy domain's DNS to Netlify
- **GitHub Pages** (free) — push to a repo, enable Pages, point your domain's DNS

Netlify is probably the easiest free option. You literally drag the folder onto their dashboard and it's live. Then you add a custom domain in their settings and update your GoDaddy DNS records to point to Netlify.

## Editing Content

All content is plain HTML. To edit text, open any `.html` file in a text editor, find the paragraph you want to change, and edit it directly. The structure is clearly labeled with HTML comments.

## Fonts

The site loads Fraunces and Plus Jakarta Sans from Google Fonts. No local font files needed. They load automatically as long as the site has internet access.
