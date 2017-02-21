ReportGenerator supports coverage trend charts. By default a XML file, containing the coverage information, is stored in a local directory. Each execution of ReportGenerator results in one additional XML file. 

If you want to store these files in a custom storage (e.g. Amazon S3 or Azure Blob Storage) you can write a plugin.
This may be helpful, when you use services like [Bamboo](https://www.atlassian.com/software/bamboo).

## Implementation
To create a custom history storage you have to place a DLL, which contains one implementation of the [IHistoryStorage](https://github.com/danielpalme/ReportGenerator/tree/master/ReportGenerator/Reporting/History/IHistoryStorage.cs) interface, in the installation directory of ReportGenerator.

_**Details coming soon**_