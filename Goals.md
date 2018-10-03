### Contents
- [Plugin Documentation](#plugin-documentation)
    - [badge](#badge)
        - [Full Name](#full-name)
        - [Description](#description)
        - [Attributes](#attributes)
        - [Parameters](#parameters)
- [System Requirements](#system-requirements)
  
## Plugin Documentation
Goals avilable for this plugin.

| Goal            | Description                                                                                                                                                               |
| --------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [badge](#badge) | Generates a badge file (svg/jpg/png) inside project build directory. Generally its the `target` directory. Output can be changed by using various config options with it. |

### badge

#### Full Name
`io.github.handofgod94:jacoco-cov-badge-maven-plugin:1.0-SNAPSHOT:badge`

#### Description
Generates a badge file (svg/jpg/png) inside project build directory. Generally its the `target` directory. Output can be 
changed by using various config options with it.

#### Attributes
* Requires a Maven project to be executed.
* Requires `jacoco` csv report to be generated.
* (TODO) The goal is thread-safe and supports parallel builds.
* Binds by default to the lifecycle phase: `verify`.

#### Parameters
All the following parameters are optional as all of them have a default, value if not provided.

| Name                 | Type     | Description                                                                                                                                                                                                                                                                                                                                                                                                                               |
| -------------------- | -------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| badgeLabel           | `String` | Label for the badge.<br>**Default value is:** `coverage`.<br>**User Property is:** `badge.badgeLabel`                                                                                                                                                                                                                                                                                                                                     |
| jacocoReportLocation | `File`   | File location for the jacoco csv report.<br>**Default value is:** `${project.reporting.outputDirectory}/jacoco/jacoco.csv`.<br>**User Property is:** `badge.jacocoReportLocation`                                                                                                                                                                                                                                                         |
| outputFile           | `File`   | File location where you want to keep generated badge file. The output format will be automatically detected based on the extension of the file.<br>*For e.g.* if you want to generate `jpg` file the *filename* will be `coverage.jpg`. <br>**If an unknown file format is given as input then it'll fall back to `svg`**<br>**Default value is:** `${project.build.directory}/coverage.svg`.<br>**User Property is:** `badge.outputFile` |
| coverageCategory     | `enum`   | The category which will be considered to generate badge.<br>This includes: `INSTRUCTION`,`BRANCH`,`LINE`,`COMPLEXITY`,`METHOD`.<br>**Default value is:** `INSTRUCTION`.<br>**User Property is:** `badge.coverageCategory`                                                                                                                                                                                                                 |

## System Requirements
The following specifies the minimum requirements to run this Maven plugin:

| Tool       | Version/Description                                            |
| ---------- | -------------------------------------------------------------- |
| Maven      | 3.5 (3.0 and above also should work, but I have not tested it) |
| JDK        | 1.8                                                            |
| Memory     | No minimum requirement                                         |
| Disk Space | No minimum requirement                                         |

