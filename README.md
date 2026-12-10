# White Palace Marriage Hall, Mau - Demo 1, editorial

Live: https://mriarc-08.github.io/white-palace-d1/
Older Netlify mirror, badge in the corner: https://white-palace-editorial.netlify.app

One page, one file (index.html), no build step. Open index.html in any browser at 390px wide.

## What this is
A design concept for the hall, not its website. The footer says so on the page.

## The form is demo grade
On submit the form shows a confirmation state and stops. There is no backend, no endpoint and no
third party: nothing is sent anywhere and no data leaves the browser. With JavaScript off the form
falls back to its action, which opens a WhatsApp chat with the hall's number.

## Facts on the page
Name, address, phone number, 4.1 stars from 592 Google reviews, "since 2012", 24-hour opening,
50 cars with valet, changing room, outside caterer allowed, outside decor and DJ not allowed, the
two halls with the capacity bands from their public listings (air-conditioned 200-500, open air
500+), and one review quoted verbatim.

Left out because it could not be verified: prices, availability, an email address, per-hall
capacity as a single number, seating style, catering, and any claim about a stage, mandap or floor.

## Photographs
Seven, all from the venue's own public Google listing. The hero is p8, the courtyard with the
balconies on a wedding night, converted to greyscale with a small contrast lift. Captions describe
what is visible in the frame and nothing more.

## Fonts
Instrument Serif (roman and italic) and Archivo, latin subsets, self-hosted woff2, preloaded.
78KB total. No Google Fonts request, no third-party request at all.

## Motion
Hero settles from scale 1.055 to 1 over 1.4s; the name, subtitle, lede and meta line rise 10px in a
90ms stagger; blocks fade up 12px as they enter the viewport (one IntersectionObserver); press
states are CSS only. Everything is a transform or opacity. Without JavaScript the page is fully
readable and every reveal element is already visible.

## Hosting
Netlify free tier. noindex is set three ways: the meta robots tag, an X-Robots-Tag header in
_headers, and robots.txt.
