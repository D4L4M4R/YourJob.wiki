[Theory]
[MemberData(nameof(GetMandatoryValuesToValidate))]
public void ValidateMandatoryValues_Should_Return_ExpectedErrors(
    VehicleCommand vehicleCommand,
    ValidateValue validationValues,
    int itemsExpected,
    string expectedErrorMessage,
    string reason)
{
    // Arrange
    var sut = new VehicleCommandValidatorHandler();

    // Act
    var result = sut.ValidateMandatoryValues(vehicleCommand, validationValues);

    // Assert
    result.Count.Should().Be(itemsExpected, reason);

    if (itemsExpected > 0)
    {
        result.Should().ContainSingle(e =>
            e.Value.Any(msg => msg == expectedErrorMessage),
            $"Expected error message '{expectedErrorMessage}' to be present");
    }
}

















public static IEnumerable<object[]> GetMandatoryValuesToValidate()
{
    var mapping = new List<MappingDictionary.MappingValue>
    {
        new MappingDictionary.MappingValue
        {
            Field = FieldType.body_style,
            OriginValue = "bodyStyle",
            Value = "bd_CMS"
        },
        new MappingDictionary.MappingValue
        {
            Field = FieldType.brand,
            OriginValue = "FORD",
            Value = "FORD"
        }
    };
    var validateValue = new ValidateValue(new MappingDictionary("ES", "CMS", mapping));

    // ✅ OK - BodyStyle válido
    var validBodyStyleVehicle = VehicleCommandFactory.GetDefaultVehicleCommand();
    validBodyStyleVehicle.BodyStyle = "bodyStyle";
    yield return new object[]
    {
        validBodyStyleVehicle,
        validateValue,
        0,
        null,
        "Should return no errors when BodyStyle is valid"
    };

    // ❌ KO - BodyStyle inválido
    var invalidBodyStyleVehicle = VehicleCommandFactory.GetDefaultVehicleCommand();
    invalidBodyStyleVehicle.BodyStyle = "fake";
    yield return new object[]
    {
        invalidBodyStyleVehicle,
        validateValue,
        1,
        "The value 'fake' is not valid for field 'body_style'.",
        "Should return error when BodyStyle is invalid"
    };

    // ✅ OK - Brand válido
    var validBrandVehicle = VehicleCommandFactory.GetDefaultVehicleCommand();
    validBrandVehicle.Brand = "FORD";
    yield return new object[]
    {
        validBrandVehicle,
        validateValue,
        0,
        null,
        "Should return no errors when Brand is valid"
    };

    // ❌ KO - Brand inválido
    var invalidBrandVehicle = VehicleCommandFactory.GetDefaultVehicleCommand();
    invalidBrandVehicle.Brand = "fakeBrand";
    yield return new object[]
    {
        invalidBrandVehicle,
        validateValue,
        1,
        "The value 'fakeBrand' is not valid for field 'brand'.",
        "Should return error when Brand is invalid"
    };
}
