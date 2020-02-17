# GitHub Actions
Add the [GitHub Action](https://github.com/marketplace/actions/reportgenerator) from the Marketplace to your build pipeline. 

# Azure DevOps (VSTS)
## Azure DevOps extension
Add the [Azure DevOps extension](https://marketplace.visualstudio.com/items?itemName=Palmmedia.reportgenerator) from the Marketplace to your build pipeline.  
By using the _Publish Code Coverage Results_ task you can embed the HTML report into the build results.  
Please use a build agent that supports `.NET Core` (e.g. 'Hosted VS2017').

Sample YAML code:
```yaml
- task: Palmmedia.reportgenerator.reportgenerator-build-release-task.reportgenerator@4
  displayName: ReportGenerator
  inputs:
    reports: 'src\target\reports\coverage\coverage.opencover.xml'
    targetdir: 'src\target\reports\coverage'
    reporttypes: 'HtmlInline_AzurePipelines;Cobertura;Badges'
    assemblyfilters: '-xunit*'
```

### Attention
The [Publish Code Coverage Results](https://github.com/microsoft/azure-pipelines-tasks/tree/master/Tasks/PublishCodeCoverageResultsV1) task from Microsoft regenerates the report with different settings and based on the supplied _Coberatura_ file (see [announcement](https://docs.microsoft.com/en-us/azure/devops/release-notes/2019/sprint-150-update#cobertura-code-coverage-report-updates)). Moreover it does not necessarily use the latest version of _ReportGenerator_.  
To disable the regeneration of the report, you can use the following environment variable in your build:
```yaml
disable.coverage.autogenerate: 'true'
```

## Manual setup
1. Setup a VSTS build agent which runs on your machine: https://YOURACCOUNT.visualstudio.com/CoverageTest/_admin/_AgentQueue
2. Commit/Push your project to VSTS.  
I created this sample project: [VSTS_CoverageSample.zip](http://danielpalme.github.io/ReportGenerator/resources/VSTS/VSTS_CoverageSample.zip)  
It contains a .NET class library and a test project based on xUnit. It also contains two _bat_ files which:

    - Execute the tests with [OpenCover](https://github.com/OpenCover/opencover)
    - Generate a Cobertura file using [OpenCoverToCoberturaConverter](https://github.com/danielpalme/OpenCoverToCoberturaConverter)
    - Generate HTML report using [ReportGenerator](https://github.com/danielpalme/ReportGenerator)

3. Setup of build definition in VSTS. In this case I used the ".NET Desktop" template and made some modifications:
    - Removed the **VsTest** step
    - Added a **Batch Script** step after **Build solution** which executes the bat file with the following command: `RunTests_$(BuildConfiguration).bat`  
![VSTS - Bat](http://danielpalme.github.io/ReportGenerator/resources/VSTS/01_Bat.png)  
    - Added a **Publish Test Results** step after **Publish symbols path**. This uploads the xUnit results to VSTS  
![VSTS - Test results](http://danielpalme.github.io/ReportGenerator/resources/VSTS/02_Test_Results.png)  
    - Added a **Publish Code Coverage Results** step after **Publish Test Results** using the following configuration:  
![VSTS - Publish code coverage](http://danielpalme.github.io/ReportGenerator/resources/VSTS/03_Publish_Code_Coverage.png)
    - Overall build order:  
![VSTS - Build order](http://danielpalme.github.io/ReportGenerator/resources/VSTS/Build_Order.png)
4. Execute build and see results  
![VSTS - Build result](http://danielpalme.github.io/ReportGenerator/resources/VSTS/04_Build_Result.png)

See also this [article](https://medium.com/bluekiri/code-coverage-in-vsts-with-xunit-coverlet-and-reportgenerator-be2a64cd9c2f) by [@dotnetfer](https://twitter.com/dotnetfer).

# TeamCity
Navigate  to *General Settings* of your *Build Configuration Settings* and add the following artifact path:

``` TARGETDIRECTORY_OF_REPORTGENERATOR/*.* => Coverage.zip ```

Now you can download the full report as a ZIP archive and also browse the report in TeamCity.

# Jenkins
Navigate  to the *Configure* page of your project and add the following artifact path:

``` TARGETDIRECTORY_OF_REPORTGENERATOR/*.* ```

Now you download the full report as a ZIP archive and also browse the report in Jenkins.

You can also use the [HTML Publisher Plugin](https://wiki.jenkins-ci.org/display/JENKINS/HTML+Publisher+Plugin).

By default Jenkins is very restrictive about JavaScript. If you use the default [CSP rules](https://wiki.jenkins-ci.org/display/JENKINS/Configuring+Content+Security+Policy) you will only see a static report.  
If you wish to use the JavaScript based dynamic features, then you have to change the _CSP_ settings in Jenkins.  
Navigate to the [Jenkins Script Console](https://wiki.jenkins-ci.org/display/JENKINS/Jenkins+Script+Console) and execute the following command:
```
System.setProperty("hudson.model.DirectoryBrowserSupport.CSP", "sandbox allow-scripts allow-same-origin; default-src 'self';")
```

# CruiseControl .NET 
See this tutorial: http://www.palmmedia.de/Blog/2012/9/27/cruisecontrol-net-integration-of-coverage-reports