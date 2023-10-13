# [`_form_mixin.scss`](./blob/main/workspace/static/scss/mixins/_form_mixin.scss)

Utility helper built to enable the styling of one of the most complex ecosystems in web development at a glance.

## Overview

[This mixin](./blob/main/workspace/static/scss/mixins/_form_mixin.scss) is composed of style parameters set to `null`.
<br>This technique was chosen to make their redeclaration as *scoped* property-value pair arguments possible, for the sake of readability.

## Behavior

The idea was to set two main logical states (subdivided into smaller steps) to form elements:

1.  Initial state (when the element is untouched).
2.  Transformed state (when the element is interacted with).

<details>
  <summary>Here's the overall animation process:</summary>
  <br>

  1.  Sets initial element state (color, background color, border).
  2.  Hover and active (click) states trigger minor transition effects (such as cursor or opacity).
  3.  Focus state changes the main properties (color, background color).
  4.  Upon typing or selecting an option, border color and box shadow become active.
  5.  Once value is properly filled and focus state is removed, most styles returns to their initial state.

  <br>
</details>

## External spacing

Global spacing between individual form elements is to be controlled by the [`.input_spacing`](./blob/main/workspace/static/scss/partials/_general.scss) class, which must be applied to an independent outer wrapper as the parent of each input-like inner block for proper functionality.