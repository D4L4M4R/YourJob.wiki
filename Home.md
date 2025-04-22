[Theory]
[MemberData(nameof(GetMandatoryUnitPairsToValidate))]
public async Task ValidateMandatoryUnitPairs_Should_Return_ExpectedErrors(
    VehicleCommand vehicleCommand,
    ValidateValue validationValues,
    int itemsExpected,
    string reason)
{
    // Arrange
    var sut = new VehicleCommandValidatorHandler();

    // Act
    var result = await sut.ValidateMandatoryUnitPairs(vehicleCommand, validationValues);

    // Assert
    result.Count.Should().Be(itemsExpected, reason);
}








public static IEnumerable<object[]> GetMandatoryUnitPairsToValidate()
{
    var vehicle = VehicleCommandFactory.GetVehicleCommand();

    var validateValue = new ValidateValue(new MappingDictionary("ES", "CMS", new List<MappingDictionary.MappingValue>
    {
        new MappingDictionary.MappingValue
        {
            Field = FieldType.location,
            OriginValue = "57713",
            Value = "MADRID_LEGANES"
        }
    }));

    // ItemDimensions (OK)
    var itemDimensionsOK = VehicleCommandFactory.GetVehicleCommand();
    itemDimensionsOK.ItemHeight = 1;
    itemDimensionsOK.ItemDimensionsUnitOfMeasure = "mm";
    yield return new object[]
    {
        itemDimensionsOK, validateValue, 0, "Should pass when ItemHeight has valid unit"
    };

    // ItemDimensions (KO)
    var itemDimensionsKO = VehicleCommandFactory.GetVehicleCommand();
    itemDimensionsKO.ItemHeight = 1;
    itemDimensionsKO.ItemDimensionsUnitOfMeasure = null;
    yield return new object[]
    {
        itemDimensionsKO, validateValue, 1, "Should fail when ItemHeight has no unit"
    };

    // ItemWeight (OK)
    var itemWeightOK = VehicleCommandFactory.GetVehicleCommand();
    itemWeightOK.ItemWeight = 10;
    itemWeightOK.ItemWeightUnitOfMeasure = "kg";
    yield return new object[]
    {
        itemWeightOK, validateValue, 0, "Should pass when ItemWeight has valid unit"
    };

    // ItemWeight (KO)
    var itemWeightKO = VehicleCommandFactory.GetVehicleCommand();
    itemWeightKO.ItemWeight = 10;
    itemWeightKO.ItemWeightUnitOfMeasure = null;
    yield return new object[]
    {
        itemWeightKO, validateValue, 1, "Should fail when ItemWeight has no unit"
    };

    // CO2Emission (OK)
    var co2OK = VehicleCommandFactory.GetVehicleCommand();
    co2OK.CO2Emission = 95;
    co2OK.CO2EmissionUnitOfMeasure = "gkm";
    yield return new object[]
    {
        co2OK, validateValue, 0, "Should pass when CO2Emission has valid unit"
    };

    // CO2Emission (KO)
    var co2KO = VehicleCommandFactory.GetVehicleCommand();
    co2KO.CO2Emission = 95;
    co2KO.CO2EmissionUnitOfMeasure = null;
    yield return new object[]
    {
        co2KO, validateValue, 1, "Should fail when CO2Emission has no unit"
    };

    // FuelEconomyCity (KO)
    var fuelCityKO = VehicleCommandFactory.GetVehicleCommand();
    fuelCityKO.FuelEconomyCity = 5;
    fuelCityKO.FuelEconomyCityUnitOfMeasure = null;
    yield return new object[]
    {
        fuelCityKO, validateValue, 1, "Should fail when FuelEconomyCity has no unit"
    };

    // FuelEconomyCombined (KO)
    var fuelCombinedKO = VehicleCommandFactory.GetVehicleCommand();
    fuelCombinedKO.FuelEconomyCombined = 4.5M;
    fuelCombinedKO.FuelEconomyCombinedUnitOfMeasure = null;
    yield return new object[]
    {
        fuelCombinedKO, validateValue, 1, "Should fail when FuelEconomyCombined has no unit"
    };

    // FuelEconomyHighway (KO)
    var fuelHighwayKO = VehicleCommandFactory.GetVehicleCommand();
    fuelHighwayKO.FuelEconomyHighway = 4.0M;
    fuelHighwayKO.FuelEconomyHighwayUnitOfMeasure = null;
    yield return new object[]
    {
        fuelHighwayKO, validateValue, 1, "Should fail when FuelEconomyHighway has no unit"
    };

    // ServiceHistory (OK)
    var serviceHistoryOK = VehicleCommandFactory.GetVehicleCommand();
    serviceHistoryOK.ServiceHistory = "57713";
    yield return new object[]
    {
        serviceHistoryOK, validateValue, 0, "Should pass when ServiceHistory is valid location"
    };

    // ServiceHistory (KO)
    var serviceHistoryKO = VehicleCommandFactory.GetVehicleCommand();
    serviceHistoryKO.ServiceHistory = "InvalidLocation";
    yield return new object[]
    {
        serviceHistoryKO, validateValue, 1, "Should fail when
