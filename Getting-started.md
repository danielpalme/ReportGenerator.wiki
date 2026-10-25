## General
In general you need a tool that instruments your test code and collects coverage information.  
This information is typically stored in a XML file (e.g. in Cobertura format).  
*ReportGenerator* uses this file and generates a report in HTML format (other formats are available).

Use the online [configuration tool](https://reportgenerator.io/usage) to get started quickly.

## .NET
For .NET you can use [Microsoft CodeCoverage](https://github.com/microsoft/codecoverage), [coverlet](https://github.com/coverlet-coverage/coverlet) or [altcover](https://github.com/SteveGilham/altcover) for instrumenting your test code.

After adding the dependencies to your project, you can execute your tests and generate the coverage report.

**Add dependencies to your `*.csproj` file:**
```xml
<PropertyGroup>
  <OutputType>Exe</OutputType>
  <UseMicrosoftTestingPlatformRunner>true</UseMicrosoftTestingPlatformRunner>
</PropertyGroup>
<ItemGroup>
  <PackageReference Include="coverlet.MTP" Version="10.1.0" />
  <PackageReference Include="Microsoft.Testing.Platform" Version="2.4.0" />
  <PackageReference Include="xunit.v3" Version="4.0.2" />
  <PackageReference Include="xunit.runner.visualstudio" Version="4.0.1">
    <PrivateAssets>all</PrivateAssets>
    <IncludeAssets>runtime; build; native; contentfiles; analyzers</IncludeAssets>
  </PackageReference>
</ItemGroup>
```

**Update/add `global.json`:**
```json
{
  "test": {
    "runner": "Microsoft.Testing.Platform"
  }
}
```

**Execute tests and create coverage report**
```powershell
dotnet test --coverlet

"%UserProfile%\.nuget\packages\reportgenerator\5.5.11\tools\net8.0\ReportGenerator.exe" -reports:TestResults\coverage.cobertura.*.xml -targetdir:coveragereport
```

See also: https://github.com/coverlet-coverage/coverlet/blob/master/Documentation/Coverlet.MTP.Integration.md

## Java

For Java you can use [JaCoCo](https://github.com/jacoco/jacoco) for instrumenting your test code.
After adding JaCoCo to your project (here with Maven), you can execute your tests and generate the coverage report.

**Add dependencies to your `pom.xml` file:**
```xml
<project>
  <build>
    <plugins>
      <plugin>
        <groupId>org.jacoco</groupId>
        <artifactId>jacoco-maven-plugin</artifactId>
        <version>0.8.14</version>
        <executions>
          <execution>
            <goals>
              <goal>prepare-agent</goal>
            </goals>
          </execution>
          <execution>
            <id>report</id>
            <phase>prepare-package</phase>
            <goals>
              <goal>report</goal>
            </goals>
          </execution>
        </executions>
      </plugin>
    </plugins>
  </build>
  <reporting>
    <plugins>
      <plugin>
        <groupId>org.jacoco</groupId>
        <artifactId>jacoco-maven-plugin</artifactId>
        <reportSets>
          <reportSet>
            <reports>
              <report>report</report>
            </reports>
          </reportSet>
        </reportSets>
      </plugin>
    </plugins>
  </reporting>
</project>
```

**Execute tests and create coverage report**
```powershell
mvn test jacoco:report

dotnet tool update dotnet-reportgenerator-globaltool --tool-path tools --version 5.5.11
tools\reportgenerator -reports:target\site\jacoco\jacoco.xml -targetdir:coveragereport -sourcedirs:src\main\java
```

## NodeJS
For NodeJS you can use [Istanbul](https://github.com/istanbuljs/nyc) for instrumenting your test code.
After installing Istanbul, you can execute your tests and generate the coverage report.

```powershell
npm i nyc --save-dev
nyc --reporter=cobertura mocha

dotnet tool update dotnet-reportgenerator-globaltool --tool-path tools --version 5.5.11
tools\reportgenerator -reports:coverage/cobertura-coverage.xml -targetdir:coveragereport
```