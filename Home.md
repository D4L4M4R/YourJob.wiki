[Fact]
public async Task ValidateMarketplaceRestrictionsAsync_Should_ReturnMultipleErrors_When_FieldAndCustomAttribute_Missing()
{
    var marketplaces = new List<string> { "LDA" };
    var restrictionsToCheck = new Dictionary<FieldTypeRestrictionValuesEnum, string>
    {
        { FieldTypeRestrictionValuesEnum.NumberOfDoors, "" }
    };

    var dbRestrictions = new Dictionary<string, IEnumerable<RestrictionView>>
    {
        {
            "LDA",
            new List<RestrictionView>
            {
                new RestrictionView {
                    Code = FieldTypeRestrictionValuesEnum.NumberOfDoors.GetHashCode(),
                    Name = FieldTypeRestrictionValuesEnum.NumberOfDoors.ToString(),
                    Required = true
                },
                new RestrictionView {
                    Code = FieldTypeRestrictionValuesEnum.CustomAttributesRestriction.GetHashCode(),
                    Name = FieldTypeRestrictionValuesEnum.CustomAttributesRestriction.ToString(),
                    Required = true,
                    CustomAttributes = new List<string> { "FuelType" }
                }
            }
        }
    };

    _mkDelegationRepository.Setup(x => x.GetMarketplaceRestrictions(marketplaces, _defaultOwner)).Returns(dbRestrictions);

    var customAttrs = new List<CustomAttributeCommand> { new("FuelType", "") };
    var command = new RestrictionCommand(marketplaces, restrictionsToCheck, _defaultOwner, _defaultLocation, customAttrs);

    var result = await _restrictionCommandValidator.TestValidateAsync(command);

    result.IsValid.Should().BeFalse();
    result.Errors.Should().HaveCount(2);
    result.Errors.Any(e => e.ErrorMessage.Contains("FuelType is required")).Should().BeTrue();
    result.Errors.Any(e => e.ErrorCode == $"{carPrefix}{FieldTypeRestrictionValuesEnum.NumberOfDoors}").Should().BeTrue();
}
