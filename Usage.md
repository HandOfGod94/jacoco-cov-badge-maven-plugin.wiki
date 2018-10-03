The basic usage will use all the default values as describled in the [[Goals|Goals]].
A typical `pom.xml` for the plugin will look like this.

```xml
<project>
  ...
  <build>
    <plugins>
      <plugin>
        <groupId>io.github.handofgod94</groupId>
        <artifactId>jacoco-badge-maven-plugin</artifactId>
        <version>1.0-SNAPSHOT</version>
        <executions>
          <execution>
            <id>generate-badge</id>
            <phase>post-site</phase>
            <configuration>
                <!-- all the badge related config -->
            </configuration>
            <goals>
              <goal>badge</goal>
            </goals>
          </execution>
        </executions>
      </plugin>
    </plugins>
  </build>
   ...
</project>
```
