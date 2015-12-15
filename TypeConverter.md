## TypeConverter ##

A ``TypeConverter`` is used to convert from a ``string`` value into a .NET type. When you are defining 
a ``CsvMapping`` and map the property with ``MapProperty(...)``, the ``TypeConverter`` for the .NET type 
is resolved and subsequently used for parsing the data.

The library already contains TypeConverters for all basic .NET types. 

The existing converters can be customized, so also custom formats of input data can be parsed.

### Available Converters ###

The following ``TypeConverter`` are built-in:

* ``Bool``, ``Bool?``
* ``Byte``, ``Byte?``
* ``DateTime``, ``DateTime?`` 
* ``Decimal``, ``Decimal?`` 
* ``Double``, ``Double?``
* ``Enum``, ``Enum?``
* ``Guid``, ``Guid?``
* ``Int16``, ``Int16?``
* ``Int32``, ``Int32?``
* ``Int64``, ``Int64?``
* ``SByte``, ``SByte?``
* ``Single``, ``Single?``
* ``String``
* ``TimeSpan``, ``TimeSpan?``
* ``UInt16``, ``UInt16?``
* ``UInt32``, ``UInt32?``
* ``UInt64``, ``UInt64?``