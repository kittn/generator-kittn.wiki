For Fluid-Type generation write this:

```sass
.foo
  font-size: ft(30px 60px)
```

This results in:

```css
.foobar {
 font-size: calc(30px + 30 * (100vw - 320px) / 1599);
}
```