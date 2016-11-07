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
System.setProperty("hudson.model.DirectoryBrowserSupport.CSP", "sandbox allow-scripts; default-src 'self';")
```

# CruiseControl .NET 
See this tutorial: http://www.palmmedia.de/Blog/2012/9/27/cruisecontrol-net-integration-of-coverage-reports