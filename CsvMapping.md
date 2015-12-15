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

A ``TypeConverter`` is used to convert from a ``string`` value into a .NET type. When you are defining 
a ``CsvMapping`` and map the property with ``MapProperty(...)``, the ``TypeConverter`` for the .NET type 
is resolved and subsequently used for parsing the data. Please see the section on ``TypeConverter`` on 
how to parse custom formats and use your own ``TypeConverter`` for a mapping.
