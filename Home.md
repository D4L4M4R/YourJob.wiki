if (request.VehicleCommand.ItemHeight.HasValue || request.VehicleCommand.ItemLength.HasValue || request.VehicleCommand.ItemWidth.HasValue)
{
    if (string.IsNullOrWhiteSpace(request.VehicleCommand.ItemDimensionsUnitOfMeasure))
    {
        result.AddItem(nameof(request.VehicleCommand.ItemDimensionsUnitOfMeasure), "ItemDimensionsUnitOfMeasure is required when any of ItemHeight, ItemLength or ItemWidth are defined.");
    }
}

if (request.VehicleCommand.ItemWeight.HasValue)
{
    if (string.IsNullOrWhiteSpace(request.VehicleCommand.ItemWeightUnitOfMeasure))
    {
        result.AddItem(nameof(request.VehicleCommand.ItemWeightUnitOfMeasure), "ItemWeightUnitOfMeasure is required when ItemWeight is defined.");
    }
}

if (request.VehicleCommand.CO2Emission.HasValue)
{
    if (string.IsNullOrWhiteSpace(request.VehicleCommand.CO2EmissionUnitOfMeasure))
    {
        result.AddItem(nameof(request.VehicleCommand.CO2EmissionUnitOfMeasure), "CO2EmissionUnitOfMeasure is required when CO2Emission is defined.");
    }
}

if (request.VehicleCommand.FuelEconomyCity.HasValue)
{
    if (string.IsNullOrWhiteSpace(request.VehicleCommand.FuelEconomyCityUnitOfMeasure))
    {
        result.AddItem(nameof(request.VehicleCommand.FuelEconomyCityUnitOfMeasure), "FuelEconomyCityUnitOfMeasure is required when FuelEconomyCity is defined.");
    }
}

if (request.VehicleCommand.FuelEconomyCombined.HasValue)
{
    if (string.IsNullOrWhiteSpace(request.VehicleCommand.FuelEconomyCombinedUnitOfMeasure))
    {
        result.AddItem(nameof(request.VehicleCommand.FuelEconomyCombinedUnitOfMeasure), "FuelEconomyCombinedUnitOfMeasure is required when FuelEconomyCombined is defined.");
    }
}

if (request.VehicleCommand.FuelEconomyHighway.HasValue)
{
    if (string.IsNullOrWhiteSpace(request.VehicleCommand.FuelEconomyHighwayUnitOfMeasure))
    {
        result.AddItem(nameof(request.VehicleCommand.FuelEconomyHighwayUnitOfMeasure), "FuelEconomyHighwayUnitOfMeasure is required when FuelEconomyHighway is defined.");
    }
}

// Validar Location
if (!string.IsNullOrWhiteSpace(request.VehicleCommand.ServiceHistory))
{
    if (!request.ValidationValues.IsValid(FieldType.location, request.VehicleCommand.ServiceHistory, out var error))
    {
        result.AddItem(nameof(request.VehicleCommand.ServiceHistory), error);
    }
}






private Dictionary<string, List<string>> ValidateMandatoryUnitPairs(VehicleCommand command)
