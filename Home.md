private Dictionary<string, List<string>> ValidateMandatoryUnitPairs(VehicleCommand command, ValidateValue validationValues)
{
    var result = new Dictionary<string, List<string>>();

    if (command.ItemHeight.HasValue || command.ItemLength.HasValue || command.ItemWidth.HasValue)
    {
        if (string.IsNullOrWhiteSpace(command.ItemDimensionsUnitOfMeasure))
        {
            result.AddItem(nameof(command.ItemDimensionsUnitOfMeasure), "ItemDimensionsUnitOfMeasure is required when any of ItemHeight, ItemLength or ItemWidth are defined.");
        }
    }

    if (command.ItemWeight.HasValue)
    {
        if (string.IsNullOrWhiteSpace(command.ItemWeightUnitOfMeasure))
        {
            result.AddItem(nameof(command.ItemWeightUnitOfMeasure), "ItemWeightUnitOfMeasure is required when ItemWeight is defined.");
        }
    }

    if (command.CO2Emission.HasValue)
    {
        if (string.IsNullOrWhiteSpace(command.CO2EmissionUnitOfMeasure))
        {
            result.AddItem(nameof(command.CO2EmissionUnitOfMeasure), "CO2EmissionUnitOfMeasure is required when CO2Emission is defined.");
        }
    }

    if (command.FuelEconomyCity.HasValue)
    {
        if (string.IsNullOrWhiteSpace(command.FuelEconomyCityUnitOfMeasure))
        {
            result.AddItem(nameof(command.FuelEconomyCityUnitOfMeasure), "FuelEconomyCityUnitOfMeasure is required when FuelEconomyCity is defined.");
        }
    }

    if (command.FuelEconomyCombined.HasValue)
    {
        if (string.IsNullOrWhiteSpace(command.FuelEconomyCombinedUnitOfMeasure))
        {
            result.AddItem(nameof(command.FuelEconomyCombinedUnitOfMeasure), "FuelEconomyCombinedUnitOfMeasure is required when FuelEconomyCombined is defined.");
        }
    }

    if (command.FuelEconomyHighway.HasValue)
    {
        if (string.IsNullOrWhiteSpace(command.FuelEconomyHighwayUnitOfMeasure))
        {
            result.AddItem(nameof(command.FuelEconomyHighwayUnitOfMeasure), "FuelEconomyHighwayUnitOfMeasure is required when FuelEconomyHighway is defined.");
        }
    }

    if (!string.IsNullOrWhiteSpace(command.ServiceHistory))
    {
        if (!validationValues.IsValid(FieldType.location, command.ServiceHistory, out var error))
        {
            result.AddItem(nameof(command.ServiceHistory), error);
        }
    }

    return result;
}



var mandatoryPairsResult = ValidateMandatoryUnitPairs(request.VehicleCommand, request.ValidationValues);
if (mandatoryPairsResult?.Any() ?? false)
{
    result.AddRange(mandatoryPairsResult);
}
