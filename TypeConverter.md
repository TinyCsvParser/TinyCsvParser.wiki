# What is a TypeConverter? #

A ``TypeConverter`` is used to convert from a ``string`` value into a .NET type. When you are defining 
a ``CsvMapping`` the ``TypeConverter`` for the .NET type is resolved and subsequently used for parsing the 
data.

The library already contains ``TypeConverter`` for all basic .NET types in the ``TinyCsvParser.TypeConverter`` namespace. All of the built-in converters can be customized, so custom formats of the input data can be parsed.