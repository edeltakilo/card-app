# 360° Business Card Viewer

An embeddable, drag-to-rotate 3D business card. Visitors can spin the card to see the front and back.

## Files

- `business-card-360-embed.html` - the embed snippet (HTML + CSS + JS in one file)
- `hs-card-front.jpg` - front of the card
- `hs-card-back.jpg` - back of the card

## 1. Replace the image URLs

The card loads its two images from web addresses, so the images must be hosted somewhere public (your website's media library, an image host, etc.).

1. Upload `hs-card-front.jpg` and `hs-card-back.jpg` to your site and copy each image's full URL.
2. Open `business-card-360-embed.html` and find the `div` at the top:

   ```html
   <div class="hs360"
        data-front="https://YOUR-SITE.com/hs-card-front.jpg"
        data-back="https://YOUR-SITE.com/hs-card-back.jpg"
        data-alt-front="Front of business card"
        data-alt-back="Back of business card"></div>
   ```

3. Replace the two URLs in `data-front` and `data-back` with your own. Keep the quotation marks.
4. Optionally change `data-alt-front` and `data-alt-back`. That text is read aloud by screen readers.
5. Paste the whole contents of the HTML file into a custom HTML / embed block on your page.

To use a different card, just swap the two URLs. The card's shape follows the front image, so any card proportions work.

## 2. Adjust the size

Find this line in the `<style>` section:

```css
.hs360 .w{position:relative;width:min(84%,540px)}
```

- `540px` is the **maximum width** of the card. Make it bigger or smaller.
- `84%` is how much of the available width the card uses on narrow screens such as phones.

Examples:

```css
/* larger card */
.hs360 .w{position:relative;width:min(90%,720px)}

/* smaller card */
.hs360 .w{position:relative;width:min(70%,360px)}
```

The height adjusts automatically. To change the empty space above and below the card, edit `padding:36px 0 48px` in the `.hs360{...}` rule at the top of the style block (the first value is top, the second is left/right, the third is bottom).

## 3. Center the card

The card is already centered inside its embed block, because `.hs360` is full width and uses `display:flex;justify-content:center`.

If it still looks off-center on your page, the block that contains it is usually the cause:

- Set the embed block's width to **full width** and its alignment to **center** in your page builder.
- Or wrap the snippet in a centered container:

  ```html
  <div style="max-width:800px;margin:0 auto;">
    <!-- paste the card snippet here -->
  </div>
  ```

- Some builders add left padding or a left-aligned wrapper. Set that block's padding to 0 and its alignment to center.

## Controls

- Drag to rotate the card.
- Double-click, or press Space or Enter, to flip it.
- Arrow keys rotate it.
- The card spins slowly until someone touches it. To turn that off, add `data-autospin="false"` to the `div`.
