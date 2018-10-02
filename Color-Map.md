The colors on the badges are automatically assigned based on the
percentage calculated from the report. It is desinged this way
to have every badge generated from this utility to follow similar standards.

The map based on the coverage percentage to color is as follows:

| Coverage %age | ColorEnum   | Color     |
| ------------- | ----------- | --------- |
| 0-40          | RED         | `#e05d44` |
| 40-50         | ORANGE      | `#fe7d37` |
| 50-60         | YELLOW      | `#dfb317` |
| 60-70         | YELLOWGREEN | `#a4a61d` |
| 70-80         | GREEN       | `#97CA00` |
| 80-100        | BRIGHTGREEN | `#44cc11` |

> The ranges described in the table are inclusive at start and exclusive at end.  
> i.e [0-40), [40-50) ....

The color codes used in this plugin and in `gh-badges` are same.
Right now it's not a configurable options, but if you think
it should configurable or the ranges should be different then what I belive
are optimal, then feel free to raise issue and we can have look on it.

Some examples generated from the plugin, with different coverage ranges:

[[https://github.com/HandOfGod94/jacoco-cov-badge-maven-plugin/blob/master/docs/resources/veryhigh.svg|veryhigh]]
[[https://github.com/HandOfGod94/jacoco-cov-badge-maven-plugin/blob/master/docs/resources/high.svg|high]]
[[https://github.com/HandOfGod94/jacoco-cov-badge-maven-plugin/blob/master/docs/resources/medium.svg|medium]]
[[https://github.com/HandOfGod94/jacoco-cov-badge-maven-plugin/blob/master/docs/resources/low.svg|low]]