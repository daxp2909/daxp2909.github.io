# Publishing — 3 minutes

Everything below is already in this folder (or in `dax-portfolio.zip`).
GitHub Pages rebuilds automatically about a minute after you commit.

---

## Fastest route: drag & drop on GitHub

1. Open **https://github.com/daxp2909/daxp2909.github.io**
2. Click **Add file → Upload files**
3. Drag in **all** of these — including the `fonts` and `tools` folders:
   - `index.html`
   - `profile.jpg`, `hopeline.jpg`, `sarthiai.jpg`, `flow.jpg`, `tenderai.jpg`, `whynot.jpg`
   - `preview.png`
   - `Dax_Patel_CV.pdf`
   - `fonts.css` + the `fonts/` folder
   - `tools/make_sketch.py` (optional but handy)
4. Commit message: `Update portfolio`
5. Click **Commit changes**, wait ~1 minute, then hard-refresh the live site
   (**Ctrl/Cmd + Shift + R**) so you don't see the cached copy.

**Then delete the old files** — open each and click the trash icon:
`I1`, `I2`, `I3`, `profile.png`. Nothing references them anymore.

---

## If you prefer the terminal

```bash
git clone https://github.com/daxp2909/daxp2909.github.io.git
cd daxp2909.github.io
# copy every file from this folder into here
git add -A
git commit -m "Update portfolio"
git push origin main
```

---

## Order of operations if you're adding a new project image

Do it in **two pushes**, in this order, and the site never breaks:

1. **Push the image first.** Put `newproject.jpg` in the repo and commit it.
2. **Then push the HTML change** that references it.

If you do it the other way round, there's a window where the live page points at
a file that doesn't exist yet and the card shows a broken image.

Before uploading, normalise the image so it matches the rest of the set:

```bash
pip install pillow numpy
python3 tools/make_sketch.py my-new-image.png -o .
```

That writes a 3:4 card on your site's paper colour with matching tone and grain.
See `README-DEPLOY.md` for what it does in detail.

---

## Checklist after you push

- [ ] Live site shows the new hero copy and the **Wins** nav item
- [ ] All five project cards show a sketch (no broken-image icons)
- [ ] The 📄 button downloads your CV
- [ ] Browser tab shows the **DP** icon, not a broken icon
- [ ] Paste the URL into a WhatsApp/LinkedIn message to yourself — the preview
      card should appear (it may need a minute or a cache refresh)
- [ ] Old files `I1` `I2` `I3` `profile.png` deleted
- [ ] Submit the contact form once and approve the FormSubmit confirmation email,
      otherwise messages never arrive
