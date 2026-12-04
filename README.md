# New Birth of Freedom

A study game for the U.S. History 9 second partial: the road to the Civil War,
the war itself, and Reconstruction. Live at
<https://andresmessina-sdg.github.io/new-birth-of-freedom/>.

## Updating the page

If `index.html` is replaced with a new version, run:

```bash
python3 tools/localize.py
```

It swaps the Google Fonts link for `fonts/fonts.css` and downloads any font the
new page needs into `fonts/`. Readers' browsers then load the page entirely from
this site. Commit `index.html` with anything new in `fonts/`.
