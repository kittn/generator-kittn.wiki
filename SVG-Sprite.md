> **Warning:** To support IE, you need to initialize `svg4everybody` in your `app.js` with `svg4everybody()`.

If you want to use the svg-sprite-functions, simply place your *.svg-Files in the `./src/images/vectorSprite-assets/`-Folder and run `npm run uiimages` from your terminal.

This creates the Sprite-File under `./dist/assets/img/symbol-sprite.svg`.

Now, in your template you can use this sprite via:

```html
<svg viewBox="0 0 20 20">
  <use xlink:href="./assets/img/symbol-sprite.svg#filename"></use>
</svg>
```