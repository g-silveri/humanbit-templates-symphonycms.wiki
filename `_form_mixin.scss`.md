# Bootstrap-based form mixin

Utility helper built to enable the styling of one of the most complex ecosystems in web development at a glance.

## Overview

[This mixin](https://github.com/g-silveri/humanbit-templates-symphonycms/blob/main/workspace/static/scss/mixins/_form-mixin.scss) is composed of style parameters set to `null`.
<br>This technique was chosen to make their redeclaration as scoped property-value pair arguments possible, for the sake of readability.

## Behavior

The idea was to set two main logical states (subdivided into smaller steps) to form elements:

1.  Initial state (when the element is untouched).
2.  Transformed state (when the element is interacted with).

### Here's the overall animation process:

1.  Sets initial element state (color, background color, border).
2.  Hover/active (click) states trigger minor transition effects (such as cursor or opacity).
3.  Focus state changes the main properties (color, background color).
4.  Upon typing or selecting an option, border color and box shadow become active.
5.  Once value is properly filled and focus state is removed, most of the style returns to its initial state.

## External spacing

Global spacing between individual form elements is controlled by the [`.input_spacing`](https://github.com/g-silveri/humanbit-templates-symphonycms/blob/main/workspace/static/scss/partials/_general.scss) class, which should be applied to an independent outer wrapper as the parent of each element for proper functionality.