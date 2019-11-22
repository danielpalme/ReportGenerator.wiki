Download [sample reports](https://danielpalme.github.io/ReportGenerator/resources/SampleReports.zip) in all available formats

# HTML
* **HTML**: The default output format. Creates a summary overview (index.htm) and detailed reports for each class.
* **HTMLSummary**: Creates a single HTML file (summary.htm) without links.
* **HTMLInline**: Same as **HTML** but CSS and JavaScript is included in every HTML page. This results in larger file sizes, but can be useful for integration into build servers like VSTS, since they may block referenced CSS and JavaScript files.
* **HtmlInline_AzurePipelines**: Same as **HTMLInline** but with modified CSS that matches the **light** look and feel of Azure Pipelines.
* **HtmlInline_AzurePipelines_Dark**: Same as **HTMLInline** but with modified CSS that matches the **dark** look and feel of Azure Pipelines.
* **HTMLChart**: Creates a single HTML file containing a chart with historic coverage information.
* **MHTML**: Same as **HTML** but packaged into a single [MHTML](https://en.wikipedia.org/wiki/MHTML) file.

# Cobertura
* **Cobertura**: Creates a XML file in [Cobertura format](https://github.com/cobertura/cobertura). This format integrates with tools like [VSTS](https://docs.microsoft.com/en-us/vsts/pipelines/tasks/test/publish-code-coverage-results?view=vsts) or [Jenkins](https://plugins.jenkins.io/cobertura).

# SonarQube
* **SonarQube**: Creates a XML file in [SonarQube 'Generic Test Data' format](https://docs.sonarqube.org/latest/analysis/generic-test/).

# locv
* **lcov**: Creates a text file in [lcov format](https://github.com/linux-test-project/lcov).

# TeamCity
* **TeamCitySummary**: Command line output interpreted by TeamCity.

# XML
* **XML**: Creates a XML file containing a summary for all classes and detailed reports for each class.
* **XMLSummary**: Creates a single XML file containing a summary for all classes.

# Latex
* **Latex**: Creates a single TEX file containing a summary for all classes and detailed reports for each class.
* **LatexSummary**: Creates a single TEX file containing a summary for all classes.

# Other
* **TextSummary**: Creates a single TXT file containing coverage information per class.
* **CsvSummary**: Creates a single CSV file containing coverage information per class.
* **PngChart**: Creates a single PNG file containing a chart with historic coverage information.
* **Badges**: Creates three SVG and two PNG files that show line and/or branch coverage information.