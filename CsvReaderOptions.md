# CsvReaderOptions #

When reading CSV data from a string with ``CsvParser.ReadFromString``, you have to define the NewLine character 
used for splitting the input into lines. This is *not neccessary* when reading from a file with ``CsvParser.ReadFromFile``.

The ``CsvReaderOptions`` constructor signature is:

```csharp
public CsvReaderOptions(string[] newLine)
```

The parameter is:

* ``newLine``
    * Defines the character used for splitting the input data into lines (for example ``new[] { Environment.NewLine }``)