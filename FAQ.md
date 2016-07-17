### What's the difference between _Html_ and _HtmlSummary_ report?
_HtmlSummary_ creates a single HTML file summary.htm (without links).  
_Html_ creates the summary as index.htm (with links) and detailed reports for each class.

### Can you add feature XYZ to the report?
Just [ask](https://github.com/danielpalme/ReportGenerator/issues) or learn how to create [[Custom reports]].

Here you find some samples:
* https://github.com/danielpalme/ReportGenerator/issues/21
* https://reportgenerator.codeplex.com/discussions/574768
* [https://reportgenerator.codeplex.com/discussions/549821](https://reportgenerator.codeplex.com/discussions/549821#post1260590)

### The HTML summary report contains a column for *Branch Coverage* but no results. How can I get results?
This feature is currently only supported by [OpenCover](https://github.com/OpenCover/opencover) (version 4.5.3207 and above).

### I get a *FileLoadException* when executing ReportGenerator. How can I fix this?
If you use the [Nuget package](http://www.nuget.org/packages/ReportGenerator) you won't have any problems. It only happens when you use the ZIP download.
Make sure to [unblock](http://superuser.com/questions/38476/this-file-came-from-another-computer-how-can-i-unblock-all-the-files-in-a) the ZIP file before extracting it. 

Since version 2.0.4 this should happen automatically.