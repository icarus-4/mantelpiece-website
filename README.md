# mantelpiece.theivies.in

The website for **Mantelpiece: Old Photo Scanner**, an iPhone and iPad app that scans whole photo album pages at once, lifts glare, restores faded colour, reads the date and names written on the back of a print, and saves photos to Photos in the right year.

- Home: https://mantelpiece.theivies.in/
- Support: https://mantelpiece.theivies.in/support/ (the app's Support link)
- Privacy Policy: https://mantelpiece.theivies.in/privacy/ (the app's and paywall's privacy link)

Plain HTML and CSS, served by GitHub Pages. The `CNAME` file sets the custom domain; `.nojekyll` serves files as they are. The prints in `prints/` are the app's own made-up sample art, not anyone's photos.

## When the app is live

1. Replace the "Coming soon to the App Store" pill in `index.html` with a link: `<a class="get" href="https://apps.apple.com/app/idAPP_ID">Download on the App Store</a>`.
2. Add Safari's Smart App Banner to the home, support and privacy pages: `<meta name="apple-itunes-app" content="app-id=APP_ID">`.
