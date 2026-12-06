# Iconic Lawn & Tree — preview website

A one-page website for **Iconic Lawn & Tree** (Blue Springs, MO), built as a **preview**. It is not the
official site yet: the page shows a "Preview" ribbon and is hidden from Google.

Everything on the page comes from the business's public Google listing (name, phone,
city, rating, reviews, hours, photos). The service list is a draft for the owner to confirm.

Planned address: https://hxrm-less.github.io/iconic-lawn-tree/

## How to launch

1. **Confirm the content.** Edit the service list in `index.html` so it matches what the
   business really offers, then delete the "Draft service list" note and the "Preview" ribbon
   (`<div class="ribbon">`) and the "Preview built by" footer line if wanted.
2. **Let Google index it.** In `index.html`, find the comment
   `<!-- LAUNCH: delete the next line to let Google index this site -->` and delete the
   `<meta name="robots" ...>` line right below it.
3. **Connect the contact form.** At the top of the script at the bottom of `index.html`:
   - Web3Forms (free): create an access key at web3forms.com using the owner's email, then set
     `FORM_ENDPOINT = "https://api.web3forms.com/submit"` and `FORM_ACCESS_KEY = "<the key>"`.
   - or Formspree: set `FORM_ENDPOINT = "https://formspree.io/f/<form id>"` and leave the key empty.
   Until `FORM_ENDPOINT` is set, the form sends and stores nothing.
4. **Custom domain (optional).** In the GitHub repo: Settings → Pages → Custom domain. Then update
   the `canonical`, `og:url`, `og:image` and JSON-LD `url` values in `index.html` to the new domain.

## Photo credits

- `hero.webp`: uploaded by the business to its Google listing. Curved landscape bed with dark rock, boulders and shrubs in front of a two-story home.
- `work-1.webp`: uploaded by the business to its Google listing. Black mulch garden bed with a stone path, bench and birdbath beside a fenced yard.
- `work-2.webp`: uploaded by the business to its Google listing. Dark block retaining wall and planters around a patio behind a house.
- `work-3.webp`: uploaded by the business to its Google listing. Gravel pad with a hot tub and freshly graded soil in a back yard.
- `work-4.webp`: uploaded by the business to its Google listing. Striped green front lawn with a yard sign in front of a house.
- `work-6.webp`: uploaded by the business to its Google listing. Mower, backpack leaf blowers and a loaded trailer on a lawn covered in fall leaves.

## Selling it

See `HANDOFF.md` for launch, domain and transfer steps.

## Files

- `index.html`: the whole site (CSS and JS are inline; no external requests)
- ``: WebP photos
- `photos.json`: source file, width and quality for every image

Preview built by Ibrahim Ayyad · (816) 469-2662
