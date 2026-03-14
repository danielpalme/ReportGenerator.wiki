Download [sample reports](https://danielpalme.github.io/ReportGenerator/resources/SampleReports.zip) in all available formats or [browse sample reports](https://reportgenerator.io/resources/reports/index.html).

# HTML
* **HTML**: The default output format. Creates a summary overview (index.html) and detailed reports for each class.
* **Html_Light**: Same as Html but with a **light** theme.
* **Html_Dark**: Same as Html but with a **dark** theme.
* **Html_BlueRed**: Same as Html but with the colors blue/red instead of green/red.
* **HTMLSummary**: Creates a single HTML file (summary.htm) without links.
* **Html_BlueRed_Summary**: Same as HtmlSummary but with the colors blue/red instead of green/red.
* **HTMLInline**: Same as **HTML** but CSS and JavaScript is included in every HTML page. This results in larger file sizes, but can be useful for integration into build servers like VSTS, since they may block referenced CSS and JavaScript files.
* **HtmlInline_AzurePipelines**: Same as HtmlInline but with an adaptive **light/dark** theme matching the look and feel of Azure Pipelines.
* **HtmlInline_AzurePipelines_Light**: Same as **HTMLInline** but with modified CSS that matches the **light** look and feel of Azure Pipelines.
* **HtmlInline_AzurePipelines_Dark**: Same as **HTMLInline** but with modified CSS that matches the **dark** look and feel of Azure Pipelines.
* **HTMLChart**: Creates a single HTML file containing a chart with historic coverage information.
* **MHTML**: Same as **HTML** but packaged into a single [MHTML](https://en.wikipedia.org/wiki/MHTML) file.

When publishing the reports to Azure DevOps some features are not supported (light/dark theme, dynamic filtering).
The reason is, that strict CSP rules are applied and JavaScript and some CSS rules are blocked.

# Clover
* **Clover**: Creates a XML file in [Clover format](https://bitbucket.org/atlassian/clover). This format integrates with tools like [Atlassian Bamboo](https://www.atlassian.com/software/bamboo).  
XSD: https://bitbucket.org/atlassian/clover/src/default/etc/schema/clover.xsd

# Cobertura
* **Cobertura**: Creates a XML file in [Cobertura format](https://github.com/cobertura/cobertura). This format integrates with tools like [Azure DevOps](https://docs.microsoft.com/en-us/azure/devops/pipelines/tasks/test/publish-code-coverage-results?view=azure-devops) or [Jenkins](https://plugins.jenkins.io/cobertura).

# OpenCover
* **OpenCover**: Creates a XML file in [OpenCover](https://github.com/OpenCover/opencover).

# Azure DevOps
* **cjson**: Creates a JSON file to enable [diff coverage](https://learn.microsoft.com/en-us/azure/devops/pipelines/tasks/reference/publish-code-coverage-results-v2?view=azure-pipelines#remarks) in Azure DevOps.

# SonarQube
* **SonarQube**: Creates a XML file in [SonarQube 'Generic Test Data' format](https://docs.sonarqube.org/latest/analysis/generic-test/).

# lcov
* **lcov**: Creates a text file in [lcov format](https://github.com/linux-test-project/lcov).

# TeamCity
* **TeamCitySummary**: Command line output interpreted by TeamCity.

# XML
* **XML**: Creates a XML file containing a summary for all classes and detailed reports for each class.
* **XMLSummary**: Creates a single XML file containing a summary for all classes.

# Latex
* **Latex**: Creates a single TEX file containing a summary for all classes and detailed reports for each class.
* **LatexSummary**: Creates a single TEX file containing a summary for all classes.

# Markdown
* **Markdown**: Creates a single Markdown file containing a summary for all classes and detailed reports for each class..
* **MarkdownSummary**: Creates a single Markdown file containing coverage information per class.
* **MarkdownAssembliesSummary**: Creates a single Markdown file containing coverage information per assembly.
* **MarkdownSummaryGithub** Creates a single Markdown file containing coverage information per class. The report is optimized for GitHub.
* **MarkdownDeltaSummary**: Creates a single Markdown file file containing delta coverage information.

# Text
* **TextSummary**: Creates a single TXT file containing coverage information per class.
* **TextDeltaSummary**: Creates a single TXT file containing delta coverage information.

# Other
* **JsonSummary**: Creates a single JSON file containing a summary for all classes.
* **CodeClimate**: Creates a single JSON file containing a (Gitlab) code climate report.
* **CsvSummary**: Creates a single CSV file containing coverage information per class.
* **SvgChart**: Creates a single SVG file containing a chart with historic coverage information.
* **Badges**: Creates SVG files that show line and/or branch coverage information.