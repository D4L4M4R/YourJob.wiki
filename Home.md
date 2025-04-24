[Fact]
public async Task ValidateMarketplaceRestrictionsAsync_Should_BeValid_When_AllRequiredCustomAttributes_AreFilled()
{
    var marketplaces = new List<string> { "LDA" };
    var dbRestrictions = new Dictionary<string, IEnumerable<RestrictionView>>
    {
        {
            "LDA",
            new List<RestrictionView>
            {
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

    var customAttrs = new List<CustomAttributeCommand> { new("FuelType", "Diesel") };
    var command = new RestrictionCommand(marketplaces, new(), _defaultOwner, _defaultLocation, customAttrs);

    var result = await _restrictionCommandValidator.TestValidateAsync(command);

    result.IsValid.Should().BeTrue();
    result.Errors.Should().BeEmpty();
}
