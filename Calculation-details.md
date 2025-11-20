This page explains how ReportGenerator calculates its metrics.

**Assemblies**: The number of assemblies.

**Classes**: The number of all classes in all assemblies. Nested classes are excluded.

**Files**: The number of distinct files containing classes.

**Covered lines**: The number of lines that got executed at least once. Most coverage tools don't track by line, but by [sequence point](https://en.wikipedia.org/wiki/Sequence_point). One sequence point can span several lines of code. Sequence points are mapped to the corresponding lines of code.

**Uncovered lines**: The number of lines that never got executed.

**Coverable lines**: The number of lines that can be executed. Lines containing comments or method signatures can not be executed.

**Total lines**: The total number of lines. The number of lines of all files are summed up. If you have files containing several classes then the result in the summary table and the sum of all classes may differ.  
Reason: The summary table counts every file only once, in the detailed list files are counted several times. E.g.:

![Total lines](https://github.com/user-attachments/assets/76cd94ec-885a-46a9-b11f-714c680bca32)

Example:  
Let's assume the code in structured in the following files:

|**File**|**#Lines**|**Classes**|
|:-------|---------:|----------:|
|File 1|30|Class 1<br />Class 2|
|File 2|10|Class 3|

The summary table would show **Total lines** of 40, since every file is counted only once.  
The detailed list will show a sum of 70 lines, since _File 1_ is counted twice

|**Class1**|**#Lines**|
|:---------|---------:|
|Class 1|30|
|Class 2|30|
|Class 3|10|
|**Sum**|**70**|

**Line coverage**: _Covered lines_ devided by _Coverable lines_. Only available if _Coverable lines_ is greater than 0.

**Branch coverage**: _Covered branches_ devided by _Total branches_. Only available if _Total branches_ is greater than 0.  
_Covered branches_ is the number of executed branches. _Total branches_ is the total number of branches.  
Only "real" branches (```<BranchPoint>``` in OpenCover XML)  are taken into account.  
OpenCover counts differently here, it counts one extra branch per method.

**Method coverage**: _Covered methods_ devided by _Total methods_. Only available if _Total methods_ is greater than 0.  
_Covered methods_ is the number of methods with at least one covered line. _Total methods_ is the total number of methods.  

**Full method coverage**: _Fully covered methods_ devided by _Total methods_. Only available if _Total methods_ is greater than 0.  
_Fully covered methods_ is the number of methods with full coverage. _Total methods_ is the total number of methods.  

## Metrics
The metrics section in each class report contains values available in the coverage files supplied to ReportGenerator.  
Each coverage format contains [different metrics](https://github.com/danielpalme/ReportGenerator/wiki/FAQ#which-coverage-tool-supports-which-features-in-the-html-report).

![Metrics](https://danielpalme.github.io/ReportGenerator/resources/metrics.png)

Metrics are always displayed as they are provided in the coverage file. ReportGenerator does not (re-)calculate those values itself.  
This may result in inconsistent values if you merge several coverage files. In this case the minimum/maximum value is used.  
Metrics may also be inconsistent compared to the values ReportGenerator calculated itself. For instance, the branch coverage is calculated by ReportGenerator as described above. But OpenCover reports may contain a different value, see section **Branch coverage** above.

## Charts
History charts are only available if the `-historydir` command line parameter is used.  
The charts only show events where at least one number changes. The first event is shown in the chart. Follow-up events with same numbers are omitted.  
This behavior can be changed with the setting `settings:includeAllDatesInCharts=true`. With this setting all events will show up in the chart (see [[Settings]]).

![Charts](https://danielpalme.github.io/ReportGenerator/resources/screenshot1@2x.webp)