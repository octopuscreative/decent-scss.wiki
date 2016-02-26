# SCSS-Util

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


## Aspect Ratios

`ratio`

Modifier  |  Meaning   |  Usage          | Output
----------|------------|-----------------|-------------------
`1_1`     | 1:1        | `.ratio-1_1`    | A square box.
`1_2`     | 1:2        | `.ratio-1_2`    | A vertical rectangle.
`4_3`     | 4:3        | `.ratio-4_3`    | A squarer rectangle.
`16_9`    | 16:9       | `.ratio-16_9`   | A horizontal rectangle (videos).