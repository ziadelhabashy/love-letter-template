# 💌 Love letter with envelope, scrapbook and reasons

> **Digital Love Letter with Envelope & Photos – Free HTML Template**. Create an online love letter: a wax-sealed envelope, a handwritten-style letter, a photo scrapbook and reasons I love you notes. Free, customizable romantic website template for your girlfriend or boyfriend.

A burgundy and gold love letter in five scenes: a sealed envelope you open by tapping the wax seal, a letter on torn paper, a scrapbook with 3 photo frames, little notes with reasons you love them, and a final "I love you" page.

**Live demo:** https://ziadelhabashy.github.io/love-letter-template/

![Preview](preview.png)

## Use it in 3 steps

1. **Get your own copy.** Click the green **Use this template** button at the top of this page, then **Create a new repository**. (Or click **Code → Download ZIP**.)
2. **Make it yours.** In your copy, open `index.html`, click the ✏️ pencil, change the text in the block described below, and click **Commit changes**.
3. **Put it online.** Go to **Settings → Pages**, set *Branch* to `main` and folder `/ (root)`, and click **Save**. After a minute your page is at
   `https://YOUR-USERNAME.github.io/REPO-NAME/` and you can send that link.

## What to change

Open `index.html` and find the **EDIT ME** block in the script:

```js
const CONFIG = {
  to:      "Their name",   // shown on the envelope, letter and last page
  from:    "Your name",    // signature
  initial: "",             // letter on the wax seals ("" = first letter of "to")
  heading: "To my fav person!",
  msg: [ "First line...", "Second line...", "..." ],
  ending:  "today, tomorrow, and every day after"
};
const PHOTOS = ["", "", ""];   // optional: built-in photos (see below)
const REASONS = [ "Your smile", "Your laugh", ... ];
```

**Photos:** if `PHOTOS` is left empty, whoever opens the page can tap a frame to add a photo (saved only on their own device). To build your photos into the page, convert each one to a data URL (search "image to base64 data URL") and paste it between the quotes.

**No editing needed:** `?to=Sara&from=Omar&msg=Line%20one%0ALine%20two&reasons=Your%20smile|Your%20laugh`

## Good to know

- It's one file (`index.html`). No install, no build step. Open it in any browser to try it.
- Works on phones and computers, and respects "reduce motion" settings.
- Fonts load from Google Fonts, so it needs internet.
- You can also host it on Vercel or Netlify by dragging the folder in.

## License

MIT. Free to use, change and share, for anyone.

## More free love & gift templates

- [Digital Flower Bouquet with Love Card](https://github.com/ziadelhabashy/flower-bouquet-template) · [live demo](https://ziadelhabashy.github.io/flower-bouquet-template/)
- [I Love You Flower Game](https://github.com/ziadelhabashy/flower-game-template) · [live demo](https://ziadelhabashy.github.io/flower-game-template/)
- [New Year Countdown with Surprise Message & Fireworks](https://github.com/ziadelhabashy/new-year-countdown-template) · [live demo](https://ziadelhabashy.github.io/new-year-countdown-template/)
- [Growing Heart Love Page](https://github.com/ziadelhabashy/growing-heart-template) · [live demo](https://ziadelhabashy.github.io/growing-heart-template/)
- [Digital Invitation Card with Wax Seal & RSVP](https://github.com/ziadelhabashy/invitation-card-template) · [live demo](https://ziadelhabashy.github.io/invitation-card-template/)
- [I Love You to the Moon and Back](https://github.com/ziadelhabashy/love-distance-template) · [live demo](https://ziadelhabashy.github.io/love-distance-template/)

## Keywords

digital love letter, online love letter, love letter website, reasons i love you, romantic website template, html gift, photo scrapbook, gift for girlfriend, anniversary, valentines day
