[Fact]
public async Task ValidateMarketplaceRestrictionsAsync_Should_BeValid_When_AllRequiredFields_AreFilled()
{
    // Arrange
    var marketplaces = new List<string> { "LDA" };
    var restrictionsToCheck = new Dictionary<FieldTypeRestrictionValuesEnum, string>
    {
        { FieldTypeRestrictionValuesEnum.NumberOfDoors, "5" },
        { FieldTypeRestrictionValuesEnum.Brand, "Audi" }
    };

    var dbRestrictions = new Dictionary<string, IEnumerable<RestrictionView>>
    {
        {
            "LDA", new List<RestrictionView>
            {
                new RestrictionView { Code = 1, Name = "NumberOfDoors", Required = true },
                new RestrictionView { Code = 2, Name = "Brand", Required = true }
            }
        }
    };

    _mkDelegationRepository
        .Setup(x => x.GetMarketplaceRestrictions(marketplaces, _defaultOwner))
        .Returns(dbRestrictions);

    var validator = new RestrictionCommandValidator(_mkDelegationRepository.Object);
    var restrictionCommand = new RestrictionCommand(marketplaces, restrictionsToCheck, _defaultOwner);

    // Act
    var result = await validator.TestValidateAsync(restrictionCommand);

    // Assert
    result.IsValid.Should().BeTrue();
    result.Errors.Should().BeEmpty();
}
