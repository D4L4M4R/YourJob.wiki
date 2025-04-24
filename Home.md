[Fact]
public async Task ValidateMarketplaceRestrictionsAsync_Should_ReturnError_When_RequiredCustomAttribute_IsEmpty()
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

    var customAttrs = new List<CustomAttributeCommand> { new("FuelType", "") };
    var command = new RestrictionCommand(marketplaces, new(), _defaultOwner, _defaultLocation, customAttrs);

    var result = await _restrictionCommandValidator.TestValidateAsync(command);

    result.IsValid.Should().BeFalse();
    result.Errors.Should().ContainSingle(e => e.ErrorMessage.Contains("FuelType is required"));
}
