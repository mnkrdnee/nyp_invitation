# THE GOLDEN NIGHT 2027
Static HTML/CSS/JS prototype. No backend, RSVP or registration.

Edit config.js for venue, date (YYYY-MM-DD), start/end (HH:MM, Ulaanbaatar UTC+08:00), schedule, organizer, images and audio. Empty asset paths are intentional. Add licensed WebP images and MP3 audio in an assets directory and set relative paths in config.js. Music control appears when audio is configured. The default scenery is CSS illustration, not photographic artwork.

Preview: run `python -m http.server 8000` in this folder and open http://localhost:8000.

Cloudflare Pages: create a Pages project using Direct Upload and upload the extracted project folder. No build command is required. For a custom domain use the project's Custom domains settings and follow DNS instructions.

QA: JavaScript syntax checked; visual and interactive browser testing still required. Test all scenes, six dialogs, keyboard, 360px mobile, countdown after setting date, audio after adding asset, and reduced motion before publishing.

## V2
Bundled SVG scenery is original stylized artwork, not photographic imagery. Replace scene images in config.js with your own WebP photographs. Audio remains optional and unconfigured.
