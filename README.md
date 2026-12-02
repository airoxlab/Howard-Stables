# Howard Stables

Single-page website for Howard Stables, a licensed Thoroughbred racehorse trainer (owner/trainer John D. Howard) based in Medway, Ohio (Bethel Township, Clark County), racing in Ohio, Kentucky, Indiana and West Virginia. Not a boarding or lesson barn, despite the "equestrian facility" lead label.

- **Phone:** (937) 631-5202 (call or text)
- **Address:** 1425 Medway New Carlisle Rd, Medway, OH 45341
- **Email:** jhowardstables@gmail.com (from the Facebook page)
- **Hours (Google):** every day 6 AM–9 PM
- **Facebook:** https://www.facebook.com/p/Howard-Stables-100084554865717/

## Structure

- `index.html` — the complete site (inline CSS/JS, no build step). Deep navy / logo teal / chalk palette, Inter Tight + Instrument Serif italic + JetBrains Mono for race data. Light and dark themes, sticky blurred header, mobile call/text bar, scroll reveals, win-photo lightbox. Sendra tracking added with `sendra-track.py`.
- `img/` — the business's own photos from Facebook: racing finish and field crops (Belterra Park), trainer with a bay horse at a track barn, four 2022 Belterra Park win photos (Coady Photography), and the teal "H" logo. No stock photos.

## Sections

1. Hero: "Training Thoroughbreds to win", call/text CTAs, racing photo, quick stats
2. Ticker strip: the four 2022 winners and the four states
3. Training: bento grid (full-service training, where we race, outside owners, help for new owners, claiming)
4. Photo band with John's own words from his Facebook post
5. Winner's circle: four win cards with date, distance, time, purse
6. The trainer: owner/trainer bio
7. Getting started: three steps
8. FAQ
9. Contact: phone, text, email, address, hours, Facebook, embedded map

## Data sources

Name, address, phone, hours and the "Licensed Thoroughbred Horse Trainer... Ohio, Kentucky, Indiana, and West Virginia" description from the Google listing. "Full service training for Thoroughbred Race Horses. Based in Ohio and Kentucky", email, the 2022 posts and all photos from the business's Facebook page. Race details (dates, distances, times, purses, owners) are read off the Belterra Park win photos the business posted. The Google rating (5.0 from 1 star-only review) is not shown: too few reviews. No prices, facility details or post-2022 results are published, so none are claimed. Same-named businesses in Beaverton, OR and Binghamton, NY were excluded. The Facebook page has been quiet since May 2023, so current activity is unconfirmed.

Open `index.html` in a browser, or deploy the folder as-is to any static host.
