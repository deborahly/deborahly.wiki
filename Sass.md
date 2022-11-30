# Basics
* Sass is a CSS *preprocessor* that adds practicality and cleanness when writing styles
* Features:
    * Variables
    * Nesting
    * Operators
    * Partials and imports: to write CSS in different files and import them all into one single file (vanilla CSS now contains this feature)
    * Mixins: to write reusable pieces of CSS code
    * Functions: similar to mixins, with the difference that they return a value that can be used later
    * Extends: to make different selectors inherit declarations that are common to all of them
    * Control directives: to write complex code using conditionals and loops
* There are two possible syntaxes: Sass syntax and SCSS syntax (closer to original CSS)

# Syntax
## Select attribute
* We can select all elements that possesses a certain attribute
* When used for selecting classes, we can either use [class^=""] to select classes that start with a certain expression, or [class*=""] to select classes that contain a certain expression, or [class$=""] to select classes that end with a certain expression

# Tricks
* When working with float grids, we can set up a **clearfix** class like below:
, as below, which will append a pseudo-element after the element, clearing the floats:
```sass
@mixin clearfix {
    &::after {
        content: "";
        display: table;
        clear: both;
    }
}
```