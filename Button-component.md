# props

The button component accepts a number of props

- `buttonText` (required) - the text that displays on the button itself
- `variant` (optional) - currently a free-text string prop which is converted into a class of `.btn--[VARIANT]` on the button
- `click` (optional but recommended) - a function that will run when the button is clicked.

# usage
A sample button might look like this:

``` javascript
<Button variant={'warning'} buttonText="Click me!" click={() => alert('clicked me'} />
```

This would render as the following html:

```html
<button class="btn btn--warning" onClick="alert('clicked me')">Click Me!</button>
```

# Included styling
This component includes some very light styling to ensure the button creates a suitable sized tap target on mobile devices (44px height minimum)

  