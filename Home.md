[Fact]
public async Task ValidateMarketplaceRestrictionsAsync_Should_ReturnErrors_When_RequiredFields_AreNull()
{
    // Arrange
    var marketplaces = new List<string> { "LDA" };
    var restrictionsToCheck = new Dictionary<FieldTypeRestrictionValuesEnum, string>
    {
        { FieldTypeRestrictionValuesEnum.NumberOfDoors, null },
        { FieldTypeRestrictionValuesEnum.Brand, null }, // este también es obligatorio en BD
        { FieldTypeRestrictionValuesEnum.ColorName, "Red" } // no requerido, pero presente
    };

    var dbRestrictions = new Dictionary<string, IEnumerable<RestrictionView>>
    {
        {
            "LDA", new List<RestrictionView>
            {
                new RestrictionView { Code = 1, Name = "NumberOfDoors", Required = true },
                new RestrictionView { Code = 2, Name = "ColorName", Required = false },
                new RestrictionView { Code = 3, Name = "Brand", Required = true }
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
    result.IsValid.Should().BeFalse();
    result.Errors.Should().HaveCount(2);
    result.Errors.Any(e => e.ErrorCode == "I18NItems[0].Car.NumberOfDoors").Should().BeTrue();
    result.Errors.Any(e => e.ErrorCode == "I18NItems[0].Car.Brand").Should().BeTrue();
}
