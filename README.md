# Nexa Fitness website

The landing page for **Nexa Fitness**, a gym at Back of Joy plaza, Ekete inland, Udu, Delta State.
Motto: *First rep to great health.*

It's a single static page with no build step and no frameworks, so it loads fast and can be hosted anywhere.

## What's in it
| Path | What it is |
| --- | --- |
| `index.html` | The whole page: layout, styles, animations and fonts (embedded) |
| `hero.webp` | Hero photo |
| `gym.mp4` | Short gym video played inside the NEXA logo on the loader |
| `eq/*.webp` | 12 equipment photos for the gallery |
| `og.jpg` | The 1200×630 picture shown when the link is shared (WhatsApp, Instagram, X, Facebook) |
| `vercel.json` | Vercel settings: clean URLs, long caching for images and video, basic security headers |

## Features
- Loader: the NEXA logo fades in and grows with gym video inside the letters
- Sticky navigation that squeezes into corner chips as you scroll
- Hero letter-by-letter reveal, looping new-member discount marquee
- Scroll fade-in reveals, magnetic buttons, 3D card tilt with glare
- Training Programme Catalogue pop-up (from the Train card): 10 programmes with level filters, personal training, sample workout, progress monitoring, training levels and the weekly class schedule
- Services, consultation, trainers, equipment gallery, membership form, FAQ, footer
- Works on desktop and mobile; respects the system's reduced-motion setting

## Brand
- Colours: lime `#C8F31D`, night `#071A00`, cream `#FBFFF0`, grey `#D9D9D9`
- Fonts: Akira Expanded (headings) and Garet (body)

## Run it locally
Open `index.html` in a browser, or serve the folder:
```bash
npx serve .
```

## Deploy (Vercel)
1. Go to vercel.com/new and import this GitHub repository.
2. Framework preset: **Other**. Leave the build command and output directory empty.
3. Click **Deploy**. Every push to `main` redeploys automatically.

To use your own domain: Vercel project → Settings → Domains → add it, then set the DNS records Vercel shows at your domain registrar.

## Section links
Each section has its own address. Opening one loads the site, plays the loader, then scrolls to that section. The address bar also follows along as visitors click the menu or scroll, so a copied link points to where they are.

| Address | Opens |
| --- | --- |
| `/` | Hero |
| `/about` | About us |
| `/services` or `/shop` | Services |
| `/membership` or `/join` | Membership plans and sign-up form |
| `/consultation` | Consultation |
| `/trainers` | Trainers |
| `/gallery` or `/equipment` | Equipment gallery |
| `/faq` or `/contact` | Footer: FAQ, address and socials |
| `/training` or `/programmes` | Services, with the Training Programme Catalogue pop-up open |

The addresses are set in two places: the `rewrites` list in `vercel.json` (which serves the page at each address) and the `RT` list in the script in `index.html` (which picks the section). Add a new one to both.

## Link preview
Shared links show `og.jpg`, the title and a description, set by the `og:` and `twitter:` tags at the top of `index.html`. They point to `https://nexa-fitness-website.vercel.app`; if the site lives at another address (for example your own domain), replace that address in those tags.

## Editing
- Text, colours and layout live in `index.html`.
- To swap a photo, replace the file with one of the same name and size, commit and push.

## Credits
Design and build: Graphic Ace.
