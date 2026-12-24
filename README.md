# Sangam Electricals website

Live at gosangam.net. A static site on GitHub Pages: no build step, no backend.

| File | What it is |
|---|---|
| `index.html` | The whole site: text, styles and script |
| `images/<folder>/1.jpg, 2.jpg ...` | Site photos. See `PHOTO_UPLOAD_GUIDE.txt` |
| `images/archive/` | Photos taken off the site, kept in case they are needed |
| `images/share.jpg` | Picture shown when the link is shared on WhatsApp |
| `fonts/` | Anek Latin, by Ek Type (open licence in `OFL.txt`) |

## Changing text

Open `index.html` and search for the words you see on the site.
The phone number `9000364477` and the email appear in several places, so replace all of them.

## Photos

`1.jpg` in each folder is the photo behind its switch at the top.
New photos numbered after the last one appear without editing the page.
If you delete or replace an existing photo, also check its `alt` text in `index.html`.

## Quote form

It opens WhatsApp or the visitor's mail app with the details filled in. Nothing is stored.
