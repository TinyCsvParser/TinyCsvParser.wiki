## Parsing Enums ##

Sometimes it is neccessary to parse the CSV data into an enum, which can be done with the ``EnumConverter``.

Imagine we have a CSV file containing a vehicle:

```
VehicleType;Name
Car;Suzuki Swift
Bike;A Bike
```

First define the ``enum`` in code:

```csharp
private enum VehicleTypeEnum
{
	Car,
	Bike
}
```

Then define the class the results should be mapped to:

```csharp
private class Vehicle
{
	public VehicleTypeEnum VehicleType { get; set; }

	public string Name { get; set; }
}
```

And now the mapping between both has to be defined. For parsing the ``VehicleType`` a custom converter 
has to be used, which simply is a ``EnumConverter<VehicleTypeEnum``, the constructor argument signals to 
ignore the case (upper-case/lower-case) for parsing the enum.

```
private class CsvVehicleMapping : CsvMapping<Vehicle>
{
	public CsvVehicleMapping()
	{
		MapProperty(0, x => x.VehicleType, new EnumConverter<VehicleTypeEnum>(true));
		MapProperty(1, x => x.Name);
	}
}
```

And then the CSV data can be parsed as usual:

```csharp
[Test]
public void CustomEnumConverterTest()
{
	CsvParserOptions csvParserOptions = new CsvParserOptions(true, new[] { ';' });
	CsvReaderOptions csvReaderOptions = new CsvReaderOptions(new[] { Environment.NewLine });
	CsvVehicleMapping csvMapper = new CsvVehicleMapping();
	CsvParser<Vehicle> csvParser = new CsvParser<Vehicle>(csvParserOptions, csvMapper);

	var stringBuilder = new StringBuilder()
		.AppendLine("VehicleType;Name")
		.AppendLine("Car;Suzuki Swift")
		.AppendLine("Bike;A Bike");

	var result = csvParser
		.ReadFromString(csvReaderOptions, stringBuilder.ToString())
		.ToList();

	Assert.AreEqual(VehicleTypeEnum.Car, result[0].Result.VehicleType);
	Assert.AreEqual("Suzuki Swift", result[0].Result.Name);

	Assert.AreEqual(VehicleTypeEnum.Bike, result[1].Result.VehicleType);
	Assert.AreEqual("A Bike", result[1].Result.Name);
}
```
