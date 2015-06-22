# TeamCity
Navigate  to *General Settings* of your *Build Configuration Settings* and add the following artifact path:

``` TARGETDIRECTORY_OF_REPORTGENERATOR/*.* => Coverage.zip ```

Now you download the full report as a ZIP archive and also browse the report in TeamCity.

# Jenkins
Navigate  to the *Configure* page of your project and add the following artifact path:

``` TARGETDIRECTORY_OF_REPORTGENERATOR/*.* ```

Now you download the full report as a ZIP archive and also browse the report in Jenkins.

You can also use the [HTML Publisher Plugin](https://wiki.jenkins-ci.org/display/JENKINS/HTML+Publisher+Plugin).

# CruiseControl .NET 
See this tutorial: http://www.palmmedia.de/Blog/2012/9/27/cruisecontrol-net-integration-of-coverage-reports