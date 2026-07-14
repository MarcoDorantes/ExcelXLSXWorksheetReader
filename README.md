# ExcelXLSXWorksheetReader

## Read Excel Workbook (XLSX) format (from a file or from a stream) and

1. Get the list of found tab names, or
2. Get the data cells of an existing tab (of Worksheet type), and
    1. Interpret them as a two-dimensional grid of rows & columns, by default, the first row is taken as the headers, or
    2. Interpret them as a two-dimensional grid of rows & columns where each row (except the first one) is parsed as instances of a .NET reference type.

Check an example of that in the current [executable functional specification here](https://github.com/MarcoDorantes/ExcelXLSXWorksheetWriter/blob/main/source/spec/XlsxWriteReadSpec.cs).