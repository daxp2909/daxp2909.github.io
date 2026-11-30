# How to update daxp2909.github.io

Your site is one static `index.html` + image files. No build step, no framework.
Deploying = copying these files into the repo and pushing.

---

## Files in this folder

| File | What it is |
|---|---|
| `index.html` | The whole website (HTML + CSS + JS in one file) |
| `profile.jpg` | Your sketch portrait in the hero |
| `hopeline.jpg`, `sarthiai.jpg`, `flow.jpg`, `tenderai.jpg`, `whynot.jpg` | Project sketches (620 px wide, ~90–180 KB each) |
| `preview.png` | 1200×630 social-share image (LinkedIn / WhatsApp link previews) |
| `Dax_Patel_CV.pdf` | Resume, served directly from the site |
| `fonts.css` + `fonts/` folder | The 6 handwriting font files, self-hosted (no Google Fonts call → faster, works offline) |

> The old repo used extensionless files called `I1`, `I2`, `I3`. Those are now proper
> `.jpg` files with real names — easier to replace and better for caching/SEO.

---

## Option A — GitHub website (no terminal, easiest)

1. Go to **https://github.com/daxp2909/daxp2909.github.io**
2. Click **Add file → Upload files**.
3. Drag in every file from this folder.
4. Commit message: `Update portfolio: new projects, achievements, resume, SEO`
   > Upload the **`fonts` folder too** (drag it in — GitHub keeps the folder structure).
5. Commit. GitHub Pages rebuilds in ~1 minute. Hard-refresh the live site
   (**Ctrl/Cmd + Shift + R**) so you see the new version, not the cached one.

To delete the old files (`I1`, `I2`, `I3`, `profile.png`): open each file in the repo,
click the trash icon, commit. They're no longer referenced.

## Option B — git command line

```bash
git clone https://github.com/daxp2909/daxp2909.github.io.git
cd daxp2909.github.io
# copy the files from this folder into the repo folder
git add -A
git commit -m "Update portfolio: new projects, achievements, resume, SEO"
git push origin main
```

---

## What to change when something changes

All of it lives in `index.html`. Search for the text you see on the page.

| You want to change | Search for |
|---|---|
| Availability text | `availabilityText.textContent` |
| Experience / new job | `<section id="experience"` then copy an existing `<div class="timeline-item">` block |
| New project | `<section id="projects"` then copy a `<div class="case-study">` block and swap the title, tags, text, image |
| Project image | replace the `.jpg` file, keep the same filename (or update `src="..."`) |
| Skills / tool levels | `<section id="skills"`, change `data-level="80"` (0–100) |
| Resume | replace `Dax_Patel_CV.pdf` with the new PDF, same filename |
| New achievement | `<section id="achievements"`, copy a `<div class="win-card">` |
| Social-share image | replace `preview.png` (keep it 1200×630) |
| Email address | search `daxp2909@gmail.com` (appears in ~6 places) |
| Colours / fonts | the `:root{ ... }` block at the top of `<style>` |

**Preview locally before pushing:** double-click `index.html`. It opens in your browser
and works offline (fonts need internet). If something looks broken, fix and re-upload.

---

## Things worth doing once

1. **Custom domain (optional but strong).** If you buy `daxpatel.in` or similar:
   repo → Settings → Pages → Custom domain. Then add a file named `CNAME`
   containing just `daxpatel.in`. Your site becomes `daxpatel.in` instead of
   `daxp2909.github.io` — much better on a resume.
2. **Google Search Console.** Your verification meta tag is already in there.
   After you update, use "URL inspection → Request indexing" so Google picks up the new copy.
3. **LinkedIn.** Point your LinkedIn "Website" field at the live URL, and paste the URL
   into a LinkedIn post once — it will pull `preview.png` as the card image.
4. **Formspree/FormSubmit.** The contact form posts to `formsubmit.co`.
   The first submission triggers a confirmation email — approve it once, or form
   submissions will silently not arrive.
5. **Analytics.** Google Tag Manager (`GTM-KJNSN2CM`) is installed. If you never set up
   a GA4 tag inside GTM, nothing is being recorded. Worth 10 minutes to finish.

---

## Keeping the project images consistent

This is the thing that breaks first when you add a project. Every new sketch
arrives with its own paper colour, black point, line weight and shape. Five
images from five sources look like a folder, not a portfolio.

**Rule: never drop a raw image into `index.html`. Run it through the tool first.**

```bash
# one-time
pip install pillow numpy

# style one or more images into 3:4 cards
python3 tools/make_sketch.py my-new-sketch.png -o .

# or into a subfolder, then move it in
python3 tools/make_sketch.py new1.png new2.jpg -o sketches
```

The tool applies, identically to every image:

| Step | What it guarantees |
|---|---|
| trim margins | no white letterbox bars baked into the card |
| fit-or-crop to 3:4 | same card shape; wide drawings are padded, never chopped |
| paper `#f7f5f3` | matches your site's `--paper`, so padding is invisible |
| black `#2d2d2d` | matches `--pencil-dark`, so ink weights agree |
| bounded gamma | ink coverage pulled toward one target (~8%) |
| shared grain + vignette | same paper texture across the set |

Every step is a monotone per-pixel map, which is why it can't produce banding.

### If you would rather use a real illustrator

Draw or commission at **3:4 portrait**, black ink on white, and keep
**line width consistent** across all five. Then the script only has to normalise
paper and tone — you get the best result that way. The single biggest
inconsistency in the current set is line weight, and no filter can truly fix that
without redrawing. This script gets you to "clearly one family"; a human gets you
to "obviously one hand".
