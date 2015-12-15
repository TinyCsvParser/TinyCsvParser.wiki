## Customizing a Converter (Using a Format) ##

Sometimes the CSV data comes with values in a special format, that the default instances of the converters 
cannot parse. But all existing converters support customizing the format used for parsing.

Imagine a client sends data with a weird format for dates and writes dates like this ``2004###01###25``. 
These values cannot be parsed with the default date format, but in TinyCsvParser a DateTimeConverter with 
the custom date time format can be defined.

To use the custom converter, you have to use the ``WithCustomConverter`` method on the property mapping.

```csharp
private class CsvPersonMappingWithCustomConverter : CsvMapping<Person>
{
    public CsvPersonMappingWithCustomConverter()
    {
        MapProperty(0, x => x.FirstName);
        MapProperty(1, x => x.LastName);
        MapProperty(2, x => x.BirthDate)
            .WithCustomConverter(new DateTimeConverter("yyyy###MM###dd"));
    }
}
```

### BooleanConverter ###

Imagine you want to map between the CSV value and a boolean. The library makes the assumption, that the string value for ``true`` is ``"true"`` and for ``false`` is ``"false"``. 

Now imagine your CSV data uses the text ``ThisIsTrue`` for the boolean value ``true``, and ``ThisIsFalse`` for 
the boolean value ``false``. Then you have to instantiate and use the ``BoolConverter`` like this:

```csharp
new BoolConverter("ThisIsTrue", "ThisIsFalse", StringComparison.InvariantCulture);
```

And use it for the property mapping.
