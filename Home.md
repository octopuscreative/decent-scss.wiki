# SCSS Utility Framework

**What More Do you Need?**

## Grid

`.container`<br>
`.row`<br>

`.col-6`<br>
`.col-sm-4`<br>
`.col-lg-2`<br>

`.push-2`<br>
`.push-md-2`


## Whitespace

`.p-2`<br>
`.pt-2`<br>

`.p-sm-2`<br>

## Type

`t` - size

`t-0`<br>
`t-md-4`


Modifier  |  Meaning   |  Options                                   |  Usage          | Output
----------|------------|--------------------------------------------|-----------------|-------------------
`a`       | align      | `left`<br>`center`<br>`right`              | `.ta-center`    | `text-align: center`
`w`       | weight     | `bold`<br>`semibold`<br>`medium`<br>`book` | `.tw-bold`      | `font-weight: $tw-bold`


## Colors

`.cp`<br>
`.cg-1`<br>

`.cbgg-1`<br>


## Borders

`.b`<br>

`.b-4`<br>
`.bt-4`<br>

`.b-thick`<br>
`.b-thick-4`<br>
`.bt-thick-4`<br>

## Aspect Ratios

`ratio`

Modifier  |  Meaning   |  Usage          | Output
----------|------------|-----------------|-------------------
`1_1`     | 1:1        | `.ratio-1_1`    | A square box.
`1_2`     | 1:2        | `.ratio-1_2`    | A vertical rectangle.
`4_3`     | 4:3        | `.ratio-4_3`    | A squarer rectangle.
`16_9`    | 16:9       | `.ratio-16_9`   | A horizontal rectangle (videos).

## Interactions

`.hover-fadeInUp` <br>
Applying the class on the parent element allows us to activate animations on the child elements.

`.fadeInUp-target`<br>
When a hover is specified on a parent, target classes are needed on the elements that need to be animated.

`.hover-opacity-target`<br>
Adding `-target` to the hover class causes the animation to happen on the element itself – as opposed to its children.