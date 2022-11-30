# The 3 pillars to write good HTML and CSS
* Responsive design: the app works beautifully across many devices and screen sizes.
* Maintainable and scalable code: the code is clean and easy-to-understand, so it is easily maintainable and scalable.
* Web performance: the code is as light as possible, so users do not have to download excessive data; this can be achieved by:
    * Less HTTP requests
    * Less code
    * Compress code
    * Use a CSS preprocessor (such as Sass)
    * Less images
    * Compress images

# How CSS works
## How HTML + CSS are processed in the browser
* The browser loads and parses the HTML code
* As it parses the HTML code, the browser finds references to CSS stylesheets, and starts loading and parsing them as well
* The browser builds the Document Object Model - DOM
* The CSS code parsing includes:
    * Resolving conflicting CSS declarations, via a concept called *cascade*
    * Processing the final CSS values, making calculations only possible in the browser
    * Storing the final CSS values also into a tree-like structure (the CSS Object Model - CSSOM) 
* The DOM and the CSSOM combined form the *render tree*, which is everything we need to render the page
* In order to render the page, the browser uses the *visual formatting model*

## How CSS is parsed
* The CSS code is composed by a *selector* (what we want to style) and a *declaration block* (the style itself); in the declaration block, each line corresponds to a *declaration*, and each declaration is composed by a *property* and a *declared value* 
* CSS sources: 
    * Author/developer (coming from the HTML file)
    * User (included via the browser) 
    * Default browser declarations

### Resolving conflicting CSS declarations (cascade)
* Cascade is the process of combining different stylesheets and resolving conflicts between different CSS rules and declarations, when more than one rule applies to a certain element
* Criteria:
    1. Importance (weight)
        1. User *!important* declarations
        2. Author *!important* declarations
        3. Author declarations
        4. User declarations
        5. Default browser declarations
    2. Selector specificity (counting the number of selector occurrences)
        1. Inline styles
        2. IDs
        3. Classes, pseudo-classes, attribute
        4. Elements, pseudo-elements
    3. Order: the last declaration in the code will override all other declarations and will be applied
* In the example below, the specificities by selector are (0, 1, 2, 2) and (0, 1, 2, 1); therefore, the precedence is resolved only in the last group, winning *yellow* for the *background-color* (the winning value or cascaded value)
```
nav#nav a.button:hover {
    background-color: yellow;
}

#nav a.button:hover {
    background-color: pink;
}
```
* The universal selector * has no specificity value (0, 0, 0, 0)
* It is best practice to avoid the *!important* keyword, instead work on the correct specification of the declarations; following this best practice will lead to a more maintainable code
* It is also a best practice not to rely on the order of the selectors for the cascade; one exception is when using a 3rd party library; when doing so, we have to make sure to put the author code last, so it overrides the external declarations

### Processing the final CSS values
* Order of processing:
    1. Declared value
    2. Cascaded value
    3. Specified value: the default/initial value, or even the inherited value, used when there is no cascaded value
    4. Computed value: when applicable, the absolute value (in pixels) after conversion from a relative value (i.e., rem, em) or keyword (i.e., orange, auto, larger)
    5. Used value: the value after calculations based on the rendered layout; this is because many values, like percentages, depend on the parent layout to be calculated in pixels
    6. Actual value: the rounded value used by the browser, considering browser and device restrictions
* Browsers specify a *root font-size* for each page, usually 16px
* How units or percentages are converted to the used value:
    * % of fonts: relative to parent's font-size
    * % of lengths: relative to parent's **width**
    * *em* for fonts: relative to the parent's font-size; one em is 1 time the parent's font-size, in this case
    * *em* for lengths: relative to the current element's font-size; ; one em is 1 time the current element's font-size, in this case
    * *rem*: relative to the root font-size; one rem is 1 time the root font-size
    * *vh*: relative to the viewport; 1 vh is 1% of the viewport height
    * *vw*: relative to the viewport; 1 vw is 1% of the viewport width
* Why use em/rem: to build more responsive layouts; just by changing font-sizes we automatically change the length or font-size of other properties
* We declare the *root font-size* in the html element
* Inheritance: not all properties are inherited; padding and margin are not; usually font-related properties are; when a property is inherited, it has the same value as the parent's property's computed value (not the declared value); of course, inherited values are only used when there are no declared values; it is also possible to force an inheritance, by using the *inherit* keyword

### The visual formatting model
* The algorithm that calculates and determines the layout of boxes, for each element in the render tree, determining the final page layout
* The factors taken into account by the algorithm:
    * The dimensions of the box (the box model)
    * The box type: inline, block or inline-block
    * The positioning scheme (floats and positioning)
    * The stacking context
    * Other elements in the render tree
    * Viewport size, image dimension, etc.

### The box model
* Elements:
    * Content: text, image, etc.
    * Padding: transparent area around the content, inside the box
    * Border: goes around the padding (and the content)
    * Margin: area outside the box, between boxes
    * Fill area: area that gets filled with the background color or background image (content + padding areas)
* Width and height:    
    * Total width (default) = right border + right padding + specified width + left padding + left border
    * Total height (default) = top border + top padding + specified height + bottom padding + border padding
    * When there is no specified width or height, the visual formatting model will use the content to define these dimensions
* Border-box:
    * If we set the box-sizing to *border-box*, the specified width and height will include the content + the padding + the border areas, and not only the content area; therefore, increasing the padding will decrease the content
    * Total width (border-box) = specified width
    * Total height (border-box) = specified height
* Block-level boxes:
    * 100% of parent's width
    * Create line breaks before and after the element
    * Regular box model (as shown previously)
    * How to declare a block-level box: *display: block*, *display: flex*, *display: list-item*, *display: table*
    * Elements with display set as *block* by default: *div*, *p*
* Inline boxes:
    * Live inside the block-level box parent
    * Occupy only content's space
    * No break lines
    * Not possible to declare height/width
    * Only horizontal padding and margin are acceptable (left/right)
* Inline-block boxes:
    * Technically inline elements
    * Occupy only content's space
    * No break line
    * Regular block model applies inside the box

### Positioning schemes
* Normal flow
    * Default scheme
    * Not floated
    * Not absolutely positioned
    * Elements are positioned according to their source order
    * *position: relative* has the same characteristics 
* Floats
    * Element is removed from the normal flow, and positioned as left or as right as possible in its container box
    * Text and inline elements will wrap around the floated element
    * The container will not adjust its height to the floated element (this is usually corrected with a *clearfix* class)
```css
.clearfix::after {
    display: table;
    content: "";
    clear: both;
}
``` 
* Absolute positioning
    * Element is removed from the normal flow
    * No impact on surrounding text or elements (overlaps can happen)
    * We determine the element's position with *top*, *bottom*, *left* and *right*, in relation to the closest relatively positioned parent
* Stacking contexts define which element overlaps which, using properties such as *z-index*

# CSS Architecture
* The think-build-architect mindset:
    * **Think** about the layout of your page or app before writing code
    * **Build** your layout in HTML and CSS with a consistent structure for naming classes    
    * Create a logical **architecture** for CSS code with files and folders
* For the *think* step, we can use the *component-driven design*, where the layout is conceived by modular building blocks, re-usable across a project, and across different projects, and independent (not dependable on the parent)
* For the *build* step, we can use *BEM - Block Element Modifier*:
```html
<div class="recipe">
    <div class="recipe__stats">
        <div class="recipe__stat-name--1">Starts</div>
        <div class="recipe__stat-name--2">Minutes</div>
    </div>
</div>
```
    * *Block*: standalone component, meaningful on its own (like a component); in the example above, *recipe*
    * *Element*: part of a block that has no standalone meaning ; in the example above, *stats* and *stat-name*
    * *Modifier*: a different version of a block or an element; in the example above, *1* and *2*
    * This method creates selectors with really low specificity, since we always use classes and they are never nested; by doing so, the code is clear and easy-to-maintain
* For the *architect* step, we can use the *7-1 pattern*, in which we create 7 different folders for partial Sass files (base, components, layout, pages, themes, abstracts, vendors), and 1 main Sass file to import all other files, and to compile to CSS

# Responsive web design
## The 4 principles of responsive web design
* Fluid layouts
    * Webpage adaptation to the current viewport width (or even height)
    * Use of *%/vh/vw* unit instead of px for elements that should adapt to the viewport (usually layout)
    * Use *max-width* instead of *width*
* Responsive units
    * Easy layout scalability 
    * Use of *rem* unit instead of px for most lengths
* Flexible images
    * By default, images don't scale automatically as we change the viewport
    * Use of % or *max-width* to set image dimensions
* Media queries
    * Change of style when reaching a certain viewport width (called *breakpoints*)
* Layout types
    * Float layouts
    * Flexbox
    * CSS grid
## Media queries
* *max-width* is used for desktop-first design
* *min-width* is used for mobile-first design
* Media queries don't add any specificity to selectors, the precedence is defined by the code order 
* Mobile websites are lighter and prioritize the content over the aesthetic
* If the webpage is going to be more used/important/relevant on the desktop, we should go with the desktop-first approach 
* For media queries, *em* and *rem* are relative to the root font-size, but to the font-size defined by the browser (16px); *em* is what works the best for media queries, according to specialists
## Flexbox
* The main idea behind flexbox is to give the container the ability to expand and to shrink elements to best use all the available space
* Flexbox replaces float layouts, using less, and more readable and logical code, specially for one-dimensional layouts
* To create a flex container, we set its display to *flex*
* The main axis is the direction in which the flex items are distributed
* The cross axis is the perpendicular axis in relation to the main axis
* Main properties of the flex container:
    * flex-direction
    * flex-wrap
    * justify-content: distribution on the main axis
    * align-items: distribution on the cross axis
    * align-content: distribution of rows (when applicable)
* Main properties of the flex item:
    * align-self
    * order
    * flex-grow
    * flex-shrink
    * flex-basis
    * flex: shortcut for the three previous properties, in that order

# Custom grid with float
* Standard row max-width is 1140 px
* To center the row on the page (or rather, to center any block element inside another block element), we can use:
`margin: 0 auto;`
* Spaces between rows and between columns are called **gutters**, so **gutter-vertical** and **gutter-horizontal**, respectively
* When an element has the property **float**, its parent's height will collapse, which means it will have 0 height; in order to correct this, we can use a clearfix class
* For a float element, we should manipulate its position with **transform**, rather than with margins and paddings

# Class types
* Utility classes: they are simple, single-goal classes that have high probability to be re-used across the app

# HTML tags
* <input type="radio">
    * If two or more radio-type inputs have the same *name*, only one can be selected at a time
    * Cannot be stylized in CSS; we can go around this by creating a customized button outside the radio-type input

# CSS Properties
* Opacity: 
    * When 0, the element is still selectable
    * Can be animated
* Visibility: 
    * When *hidden*, the element is no longer selectable (it is really gone from the page)
    * Cannot be animated

# Units
* *em* for fonts: relative to the parent's font-size; one em is 1 time the parent's font-size, in this case
* *em* for lengths: relative to the current element's font-size; one em is 1 time the current element's font-size, in this case
* *rem*: relative to the root font-size; one rem is 1 time the root font-size
* *vh*: relative to the viewport; 1 vh is 1% of the viewport height
* *vw*: relative to the viewport; 1 vw is 1% of the viewport width