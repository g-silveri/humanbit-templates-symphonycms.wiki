### Overview

In order to maintain clearness, the relationship structure between the files is as follows.

## Sass (SCSS)

### External structure

1.  A general upper-level entry point file ([`style.scss`](#)) calls (with the scoped loader [@use](https://sass-lang.com/documentation/at-rules/use/) rule) all mid-level controllers and acts as the sole compiling source.
2.  Four mid-level controllers (*pages* [[`_partials.scss`](#)], *modules* [[`_extends.scss`](#)], [`_mixins.scss`](#) and [`_variables.scss`](#) [the two latter combined on [`_dynamics.scss`](#)]) that [@forward](https://sass-lang.com/documentation/at-rules/forward/) all the single files to [`style.scss`](#) for compilation.
3.  All the lower-level single files of each component type (*pages* [[partials](#)], *@extend* [[modules](#)], [mixins](#) and [`_variables.scss`](#)) in which the style is actually written.

**NOTE¹:** The scoped [@use](https://sass-lang.com/documentation/at-rules/use/) rule is encouraged by the [Sass team](https://sass-lang.com/) rather than the global [@import](https://sass-lang.com/documentation/at-rules/import/) rule will soon be [deprecated](https://github.com/sass/sass/blob/main/accepted/module-system.md#timeline) due to its numerous conflicting issues.<br>
**NOTE²:** Since they're part of the main page structure, [navigation bar](#) and [footer](#) modules are placed within the pages *folder* ([partials](#)) and called on the pages *controller* ([`_partials.scss`](#)) even though they're ([module](#)) components, for intuitive display.

### Internal structure

Different file types must call different controllers.<br>
That is because since the [@use](https://sass-lang.com/documentation/at-rules/use/) rule is scoped, it's fundamentally impossible to globally relate all files to each other from a single high-level entry point as it would send them into a loop.<br>
This was intended to avoid unexpected interactions, such as not being able to call mixins in a context.

1.  [partials](#) files call the [`_modules.scss`](#) and [`_dynamics.scss`](#) controllers.
2.  [modules](#) files call the [`_dynamics.scss`](#) controller.
3.  [mixins](#) files call the [`_variables.scss`](#) controller.