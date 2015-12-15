## TypeConverter ##

A ``TypeConverter`` is used to convert from a ``string`` value into a .NET type. When you are defining 
a ``CsvMapping`` and map the property with ``MapProperty(...)``, the ``TypeConverter`` for the .NET type 
is resolved and subsequently used for parsing the data.

The library already contains TypeConverters for all basic .NET types. All built-in converters can be customized, so custom formats of the input data can be parsed.