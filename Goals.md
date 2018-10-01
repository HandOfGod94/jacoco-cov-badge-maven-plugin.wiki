### Contents
- [Plugin Documentation](#plugin-documentation)
- [System Requirements](#system-requirements)
- [Usage](#usage)
  
## Plugin Documentation
Goals avilable for this plugin.

| Goal  | Description |
| ----- | ------------ |
| badge | Generates a badge file (svg/jpg/png) inside project build directory. Generally its the `target` direcoty. Checkout various parameters that can be used with it. |

## System Requirements
The following specifies the minimum requirements to run this Maven plugin:

| Tool       | Version/Description                               |
| ---------- | ------------------------------------------------- |
| Maven      | 3.0 (To be confirmed, 3.5 and above are working). |
| JDK        | 1.7                                               |
| Memory     | No minimum requirement                            |
| Disk Space | No minimum requirement                            |

## Usage
You should specify the version in your project's plugin configuration:
```xml
<project>
  ...
  <build>
    <!-- To define the plugin version in your parent POM -->
    <pluginManagement>
      <plugins>
        <plugin>
          <groupId>org.gahan</groupId>
          <artifactId>jacoco-badge-maven-plugin</artifactId>
          <version>1.0-SNAPSHOT</version>
        </plugin>
        ...
      </plugins>
    </pluginManagement>
    <!-- To use the plugin goals in your POM or parent POM -->
    <plugins>
      <plugin>
        <groupId>org.gahan</groupId>
          <artifactId>jacoco-badge-maven-plugin</artifactId>
          <version>1.0-SNAPSHOT</version>
      </plugin>
      ...
    </plugins>
  </build>
  ...
</project>
```
