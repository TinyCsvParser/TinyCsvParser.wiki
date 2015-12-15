# CsvMapping #

``CsvMapping`` is an abstract class, that is used to describe the mapping between your CSV data and 
your target strongly-typed class. For your CSV mapping you have to implement a ``CsvMapping``, that 
describes the mapping between the column index in your CSV file and the actual property of your class.

This is done by using the ``MapProperty`` method.

```csharp
private class CsvPersonMapping : CsvMapping<Person>
{
    public CsvPersonMapping()
        : base()
    {
        MapProperty(0, x => x.FirstName);
        MapProperty(1, x => x.LastName);
        MapProperty(2, x => x.BirthDate);
    }
}
```