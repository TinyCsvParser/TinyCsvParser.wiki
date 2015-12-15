# Parsing the CSV Data #

The ``CsvParser`` is used to convert CSV data into strongly-typed .NET objects and needs ``CsvParserOptions`` 
and a ``CsvMapping``. 

The ``CsvParserOptions`` define the column separator, the option to skip the header and options for the degree of parallelism to be used for parsing the data (see the section on ``CsvParserOptions``). The ``CsvMapping`` is used to map between the CSV line and the domain object.

