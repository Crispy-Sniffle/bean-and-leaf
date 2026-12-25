# Bean & Leaf demo website

A one-page demo website for the Bean & Leaf coffee shop. It has an introduction, a drinks menu and a "Visit us" section (address, opening hours and contact details). The main aim is to help people find and visit the shop.

The menu and opening hours are filled in. A real email address, the full address and the complete phone number are still needed (see "Before launch").

## Files

| File | What it is for |
| --- | --- |
| `index.html` | The whole website: text, layout, colours and drawings |
| `README.md` | These instructions |

## How to preview it

An internet connection is needed, because the styling tool (Tailwind) and the heading font load from the internet.

**Quickest:** double-click `index.html`.

**Local server:** open a terminal and run:

    cd "F:\Mr. Claude\client-websites\bean-and-leaf"
    python -m http.server 8000

Then visit <http://localhost:8000>. Press Ctrl+C to stop.

**Phone view:** in Chrome or Edge, press F12, then Ctrl+Shift+M.

## How to change things

Open `index.html` in a text editor such as Notepad, make the change, save, then refresh the browser.

- **Text:** search for the words you want to change and type over them. Leave the parts inside `< >` alone.
- **Colours:** edit the codes under "Brand colours and fonts" near the top. `cream` is the page background, `oat` the cards, `espresso` the dark text and menu band, `leaf` the green, and `caramel` the menu accents. Keep strong contrast between text and background. The small browser tab icon has its own colours in the `rel="icon"` line.
- **Images:** there are no photos yet. The cup and logo are drawings made for this site, written directly in the file. To use a photo instead of the cup, create an `images` folder, put the photo in it, and replace the whole `<svg role="img" ...> ... </svg>` block with:

      <img src="images/shop.jpg" alt="Describe the photo here" width="800" height="800" class="mx-auto h-auto w-full max-w-sm rounded-2xl">

  Use the photo's real width and height, keep the file small (under about 300 KB), and only use photos you have permission to use.

## Before launch

1. Add the full street address and postcode. The page currently shows only "Cambridge, UK". Search `index.html` for `Cambridge, UK` and add the lines inside `<address>`, separated with `<br>`.
2. Add the complete phone number. The page shows `01223 xxxxxx`, which cannot be dialled. To make the real number tappable, replace the "Phone" line under "Contact" with this, using the real digits (no spaces in the `tel:` number, and `+44` in place of the first 0):

       <p class="mt-3">Phone: <a class="inline-flex min-h-11 items-center underline" href="tel:+441223XXXXXX">01223 XXXXXX</a></p>

3. Replace `beanandleaf@example.com` with the shop's real email address. It is a demo address that cannot receive mail. In `index.html`, change it in both places on the "Email" line (the `mailto:` link and the visible text).
4. Check the wording with the shop. It assumes they serve both coffee and tea and have somewhere to sit.
5. Consider adding directions, parking details and a map link once the address is known, and real photos or a logo if the shop has them.
6. Compile the CSS with the Tailwind CLI. The Tailwind script used here is meant for development, not live sites. A web developer can do this step.
7. Decide on the font. It currently loads from Google Fonts (Fraunces, free for commercial use), which shares visitors' IP addresses with Google. Hosting the font file with the site avoids that.
8. If this becomes a real site, remove the "Demo site – not a real business" note: delete that line near the bottom of `index.html`, in the footer.

## Image and font credits

- Cup illustration, logo and tab icon: drawn for this site. No photos or third-party images.
- Heading font: Fraunces, SIL Open Font Licence, via Google Fonts.
