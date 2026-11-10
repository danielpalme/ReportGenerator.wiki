_ReportGenerator_ has some advanced options which allow to control its behavior.  
These settings can be changed in `appsettings.json` or in [.netconfig](https://github.com/danielpalme/ReportGenerator#netconfig-support) or via command line parameters.

Allowed command line formats ([see documentation](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/configuration/#command-line)):
```ps1
section:key=value
/section:key=value
--section:key=value
```

If you are using the [GitHub Action](https://github.com/marketplace/actions/reportgenerator) or the [Azure DevOps extension](https://marketplace.visualstudio.com/items?itemName=Palmmedia.reportgenerator), you can apply settings via the `customSettings` parameter:
```yml
  customSettings: 'section:key=value'
```

# Risk Hotspots
| **Command line parameter** | **Explanation** |
| :------------------------- | :-------------- |
| `riskHotspotsAnalysisThresholds:metricThresholdForCyclomaticComplexity=15` | Minimum threshold for [cyclomatic complexity](https://en.wikipedia.org/wiki/Cyclomatic_complexity) metric. Only metrics greater the threshold will be considered a risk hotspot. |
| `riskHotspotsAnalysisThresholds:metricThresholdForCrapScore=30` | Minimum threshold for [crap score](https://googletesting.blogspot.de/2011/02/this-code-is-crap.html) metric. Only metrics greater the threshold will be considered a risk hotspot. |
| `riskHotspotsAnalysisThresholds:metricThresholdForNPathComplexity=200` | Minimum threshold for [NPath complexity](https://modess.io/npath-complexity-cyclomatic-complexity-explained) metric. Only metrics greater the threshold will be considered a risk hotspot. |
| `riskHotspotsAnalysisThresholds:maximumThresholdForCyclomaticComplexity=null` | Maximum threshold for [cyclomatic complexity](https://en.wikipedia.org/wiki/Cyclomatic_complexity) metric. If any risk hotspot is greater than this threshold, _ReportGenerator_ will exit unsuccessfully. |
| `riskHotspotsAnalysisThresholds:maximumThresholdForCrapScore=null` | Maximum threshold for [crap score](https://googletesting.blogspot.de/2011/02/this-code-is-crap.html) metric. If any risk hotspot is greater than this threshold, _ReportGenerator_ will exit unsuccessfully. |
| `riskHotspotsAnalysisThresholds:maximumThresholdForNPathComplexity=null` | Maximum threshold for [NPath complexity](https://modess.io/npath-complexity-cyclomatic-complexity-explained) metric.If any risk hotspot is greater than this threshold, _ReportGenerator_ will exit unsuccessfully. |

# Minimum coverage thresholds
| **Command line parameter** | **Explanation** |
| :------------------------- | :-------------- |
| `minimumCoverageThresholds:lineCoverage=null` | Threshold for minimum line coverage. If line coverage falls below this threshold, _ReportGenerator_ will exit unsuccessfully. Value has to be a number (percentage) between 1 and 100. |
| `minimumCoverageThresholds:branchCoverage=null` | Threshold for minimum branch coverage. If branch coverage falls below this threshold, _ReportGenerator_ will exit unsuccessfully. Value has to be a number (percentage) between 1 and 100.  |
| `minimumCoverageThresholds:methodCoverage=null` | Threshold for minimum method coverage. If method coverage falls below this threshold, _ReportGenerator_ will exit unsuccessfully. Value has to be a number (percentage) between 1 and 100.  |
| `minimumCoverageThresholds:fullMethodCoverage=null` | Threshold for minimum full method coverage. If full method coverage falls below this threshold, _ReportGenerator_ will exit unsuccessfully. Value has to be a number (percentage) between 1 and 100.  |

# Other settings

| **Command line parameter** | **Explanation** |
| :------------------------- | :-------------- |
| `settings:numberOfReportsParsedInParallel=1` | The number of XML reports / coverage files that are processed in parallel.<br/>Higher values will result in faster execution times but memory usage will grow too. |
| `settings:numberOfReportsMergedInParallel=1` | The number of XML reports / coverage files that are merged in parallel after parsing them.<br/>Higher values will result in faster execution times but memory usage will grow too. |
| `settings:maximumNumberOfHistoricCoverageFiles=100` | Maximum number of historic coverage files that get parsed. |
| `settings:cachingDurationOfRemoteFilesInMinutes=10080` | The caching duration of code files that are downloaded from remote servers in minutes. |
| `settings:disableRiskHotspots=false` | Indicates whether risk hotspots should be disabled or not. |
| `settings:excludeTestProjects=false` | Indicates whether test projects should be included or not (only for Clover files). |
| `settings:createSubdirectoryForAllReportTypes=false` | Indicates whether a subdirectory should be created in the target directory for each report type. |
| `settings:customHeadersForRemoteFiles=null` | Custom headers (e.g. authentication headers) for remote requests<br/>Format: `key1=value1;key2=value2`<br/>Example: `"settings:customHeadersForRemoteFiles=Authorization=Bearer <JWT>"` |
| `settings:defaultAssemblyName=Default` | The default assembly name for gcov and lcov. |
| `settings:maximumDecimalPlacesForCoverageQuotas=1` | The maximum number of decimal places for coverage quotas / percentages. |
| `settings:applyMaximumGroupingLevel=false` | Indicates whether the maximum grouping level should be applied instead of the default 'By assembly' grouping. |
| `settings:HistoryFileNamePrefix=null` | The prefix for history files. |
| `settings:rawMode=false` | "Raw mode" disables that coverage data of nested or compiler generated classes is included in the parent class.<br/>This is useful to merge several Cobertura files into a single file, since the original class structure remains untouched.<br/>Limitation: Raw mode is currently only supported for Cobertura and dotCover files.<br/>You need a [PRO license](https://reportgenerator.io/pro) to use this feature. |
| `settings:includeAllDatesInCharts=false` | Indicates whether all dates should be included in charts.<br/>If `false` consecutive elements with the same value will result in a single value in the chart. |
| `settings:preserveTrailingEmptyLine=false` | Indicates whether whether empty trailing line in source files should be preserved. |
| `settings:applyQueryStringToAllLinks=false` | Indicates whether whether the query string should be applied to all links and CSS references (see [#349](https://github.com/danielpalme/ReportGenerator/issues/349)). |