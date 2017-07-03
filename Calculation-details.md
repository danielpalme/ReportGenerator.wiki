This page explains how ReportGenerator calculates its metrics.

**Assemblies**: The number of assemblies.

**Classes**: The number of all classes in all assemblies. Nested classes are excluded.

**Files**: The number of distinct files containing classes.

**Covered lines**: The number of lines that got executed at least once. Most coverage tools don't track by line, but by [sequence point](https://en.wikipedia.org/wiki/Sequence_point). One sequence point can span several lines of code. Sequence points are mapped to the corresponding lines of code.

**Uncovered lines**: The number of lines that never got executed.

**Coverable lines**: The number of lines that can be executed. Lines containing comments or method signatures can not be executed.

**Total lines**: The total number of lines. The number of lines of all files are summed up. You have files containing several classes then the result in the summary table and the sum of all classes may differ.  
Reason: The summary table counts every file only once, in the detailed list files are counted several times. E.g.:

![Total lines](https://cloud.githubusercontent.com/assets/859606/26761496/d5659b9e-4930-11e7-9841-c9b0b7c7e178.png)

**Line coverage**: _Covered lines_ devided by _Coverable lines_. Only available if _Coverable lines_ is greater than 0.

**Branch coverage**: _Covered branches_ devided by _Total branches_. Only available if _Total branches_ is greater than 0.  
_Covered branches_ is the number of executed branches. _Total branches_ is the total number of branches.  
Only "real" branches (```<BranchPoint>``` in OpenCover XML)  are taken into account.  
OpenCover counts differently here, it counts one extra branch per method.