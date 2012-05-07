Scalariform can be invoked via a Maven plugin, originally contributed by [Adam Crain](https://github.com/jadamcrain).

## Configuration

    <plugin>
      <groupId>org.scalariform</groupId>
      <artifactId>scalariform-maven-plugin</artifactId>
      <version>0.1.2</version>
      <executions>
        <execution>
          <phase>process-sources</phase>
          <goals>
            <goal>format</goal>
          </goals>
          <configuration>
            <rewriteArrowSymbols>true</rewriteArrowSymbols>
          </configuration>
        </execution>
      </executions>
    </plugin>

Scalariform will be run automatically on, for example, compile.

## Source

https://github.com/mdr/scalariform-maven-plugin