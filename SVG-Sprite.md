> **Warning:** To support IE, you need to require `svgxuse` in your `app.js` with `require('svgxuse');`.

If you want to use the svg-sprite-functions, simply place your *.svg-Files in the `./src/images/vectorSprite-assets/`-Folder and run `npm run uiimages` from your terminal.

This creates the Sprite-File under `./dist/assets/img/symbol-sprite.svg`.

Now, in your template you can use this sprite via:

```html
<svg viewBox="0 0 20 20">
  <use xlink:href="./assets/img/symbol-sprite.svg#filename"></use>
</svg>
```


***


For background-images, simply use the `vsprite`-Function:

```sass
.foo
  +vsprite(search)

.bar
  +vsprite(search, $o: (
    scale: 2,
    dimensions: 20 20,
    repeat: 'true',
    subtract: 10 20
  ))
```

Output:

```css
.foo {
  background-position: -27.63px -30px;
  height: 29.18px;
  width: 30px;
}
.foo {
  background: url(../img/vector-sprite.svg) no-repeat;
}
```