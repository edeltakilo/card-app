# 360° Business Card Viewer

An embeddable, drag-to-rotate 3D business card. Visitors can spin the card to see the front and back.

## Files

- `business-card-360-embed.html` - the embed snippet (HTML + CSS + JS in one file)
- `hs-card-front.jpg` - front of the card
- `hs-card-back.jpg` - back of the card

## Usage

1. Upload `hs-card-front.jpg` and `hs-card-back.jpg` to your website.
2. In `business-card-360-embed.html`, set `data-front` and `data-back` on the `.hs360` div to the URLs of those images:

   ```html
   <div class="hs360"
        data-front="https://YOUR-SITE.com/hs-card-front.jpg"
        data-back="https://YOUR-SITE.com/hs-card-back.jpg"
        data-alt-front="Front of business card"
        data-alt-back="Back of business card"></div>
   ```

3. Paste the whole contents of the HTML file into a custom HTML / embed block on your page.

To use a different card, just swap the two image URLs.
