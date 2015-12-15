# CsvParserOptions #

The ``CsvParserOptions`` define the column separator, the option to skip the header and options for the 
degree of parallelism to be used for parsing the data (see the section on ``CsvParserOptions``). The 
``CsvMapping`` is used to map between the CSV line and the domain object.

[String.Split Method]: https://msdn.microsoft.com/en-us/library/system.string.split(v=vs.110).aspx

The ``CsvParserOptions`` constructor signature is:

```csharp
public CsvParserOptions(bool skipHeader, char[] fieldsSeparator, int degreeOfParallelism, bool keepOrder)
```

The parameters are:

* ``skipHeader``: Signals to skip the header row (true) or not (false).
* ``fieldsSeparator``: The column delimiter, which is used to split a line (see the documentation on the [String.Split Method]).
* ``degreeOfParallelism`` - The number of threads used to do the mapping and further processing. The default is ``Environment.ProcessorCount``.
* ``keepOrder``: The input is processed in parallel, so the results can be unordered. ``keepOrder`` signals wether to keep the original order (true) or return the unordered results (false). The default is ``true``.

## CsvReaderOptions ##

When reading CSV data from a string with ``CsvParser.ReadFromString``, you have to define the NewLine character 
used for splitting the input into lines. This is done with the ``CsvReaderOptions``.

The ``CsvReaderOptions`` constructor is:

```csharp
public CsvReaderOptions(string[] newLine)
```