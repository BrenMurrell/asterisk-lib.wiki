# props
All card props are optional

- `alignment` - expects `center` or `right` - will default to left aligned (according to current css)
- `headerText` - if this is passed, the card renders a header block with an h2 heading
- `children` - children to render inside the body of the card

# usage

The following sample:
``` javascript
<Card headerText="A normal (left) card">
  <p>This is the card body</p>
</Card>
```

would render a basic card with a header
``` html
<div class="card">
  <div class="card__wrapper">
    <div class="card__header">
      <h2 class="card__title">A normal (left) card</h2>
    </div>
    <div class="card__inner">
      <p>This is the card body</p>
    </div>
  </div>
</div>
```

To render a center aligned card with no header you might do the following:
``` js
<Card alignment="center">
  <p>This is the card body</p>
</Card>
```

Which would render as the following (note the lack of header):
``` html
<div class="card card--align-center">
  <div class="card__wrapper">
    <div class="card__inner">
      <p>This is the card body</p>
    </div>
  </div>
</div>
```
# Included styling
This component ships with a small amount of CSS to handle alignment and column based layout from the parent container (may review this later and move it to the container component)

The component (somewhat controversially I'm sure) includes a wrapper around the main content. This allows the end user to easily style in some spacing between elements without having to use hacky elements widths or workarounds.