# Using the Animated Button Tilt

When you first add the button to your site, the code should look like this: `<button class="button-tilt">Your Text</button>` the button will be **grey** and use a **sans-serif** font, however the animation will work. If you want to add some colors or fonts use this base code and add from there:
```css
   .example-color-button {
      background: #FF6767;
      border: none;
      color: #FFFFFF;
      font-family: 'Pacifico', Helvetica, Arial, sans-serif;
   }
```
You might want to add more things like `background-shadow` or `text-shadow`, but try not to go with an offset of more than `5px`. Also when moving the button to get in to place the best way to do so is using: `margin-top: your-number` and `margin-left: your-number`, but if you want to use _right_ or _bottom_ margin please do so.

## Infinite Tilt (on hover)
To make the button tilt only when it the mouse is over it use class: `button-tilt-hover` instead of `button-tilt`. 