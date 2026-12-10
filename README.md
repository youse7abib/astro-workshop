# AstraVale - Astrophotography Workshop

Landing page for an astrophotography workshop run with the astronomy club: what the workshop covers, the schedule, and registration.

## What is here

- `index.html` - hero, workshop sections, gallery, registration
- `css/style.css` - layout and typography
- `js/starfield.js` - canvas starfield that renders long-exposure star trails with polar rotation, so the background moves like the sky does
- `js/main.js` - scroll and reveal interactions
- workshop photos and club branding in the repo root

## Stack

HTML, CSS and vanilla JavaScript with a canvas animation. No dependencies.

## Run it

Open `index.html`, or:

```bash
python -m http.server 8000
```

## Notes

The starfield is the one piece of engineering worth reading: `js/starfield.js` draws stars on a rotating polar field and trails them by keeping recent positions, which is why it looks like a long exposure rather than a scatter of dots.
