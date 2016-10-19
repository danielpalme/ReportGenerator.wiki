### What's the difference between _Html_ and _HtmlSummary_ report?
_HtmlSummary_ creates a single HTML file summary.htm (without links).  
_Html_ creates the summary as index.htm (with links) and detailed reports for each class.

### Can you add feature XYZ to the report?
Just [ask](https://github.com/danielpalme/ReportGenerator/issues) or learn how to create [[Custom reports]].

Here you find some samples:
* https://github.com/danielpalme/ReportGenerator/issues/21
* https://reportgenerator.codeplex.com/discussions/574768
* [https://reportgenerator.codeplex.com/discussions/549821](https://reportgenerator.codeplex.com/discussions/549821#post1260590)

### Which coverage tool supports which features in the HTML report?
|             |**Line coverage**|**Branch coverage**|**Coverage by test method**|**# Method metrics**|
|:------------|:---------------:|:-----------------:|:-------------------------:|-------------------:|
|**OpenCover**|x|x|x|5|
|**PartCover**|x|||0|
|**dotCover**|x|||0|
|**Visual Studio**|x|||2|
|**NCover**|x|||0|
|**Cobertura**|x|x||3|

### I get a *FileLoadException* when executing ReportGenerator. How can I fix this?
If you use the [Nuget package](http://www.nuget.org/packages/ReportGenerator) you won't have any problems. It only happens when you use the ZIP download.
Make sure to [unblock](http://superuser.com/questions/38476/this-file-came-from-another-computer-how-can-i-unblock-all-the-files-in-a) the ZIP file before extracting it. 

Since version 2.0.4 this should happen automatically.