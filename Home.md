        [Fact]
        public async Task ValidateMarketplaceRestrictionsAsync_Should_ReturnErrors_When_RequiredFields_AreNull()
        {
            // Arrange
            var marketplaces = new List<string> { "LDA" };
            var restrictionsToCheck = new Dictionary<FieldTypeRestrictionValuesEnum, string>
            {
                { FieldTypeRestrictionValuesEnum.NumberOfDoors, null },
                { FieldTypeRestrictionValuesEnum.MaximumCompatibleNumberSeats, null },
            };

            var dbRestrictions = new Dictionary<string, IEnumerable<RestrictionView>>
            {
                {
                    "LDA", 
                    new List<RestrictionView>
                    {
                        new RestrictionView { Code = 1, Name = "NumberOfDoors", Required = true },
                        new RestrictionView { Code = 2, Name = "MaximumCompatibleNumberSeats", Required = false },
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
            result.Errors.Any(e => e.ErrorCode == "I18NItems[0].Car.MaximumCompatibleNumberSeats").Should().BeFalse();
        }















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


[Fact]
public async Task ValidateMarketplaceRestrictionsAsync_Should_ReturnError_When_RequiredField_IsEmpty()
{
    // Arrange
    var marketplaces = new List<string> { "LDA" };
    var restrictionsToCheck = new Dictionary<FieldTypeRestrictionValuesEnum, string>
    {
        { FieldTypeRestrictionValuesEnum.NumberOfDoors, string.Empty }, // <-- aquí el error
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
    result.IsValid.Should().BeFalse();
    result.Errors.Should().ContainSingle();
    result.Errors[0].ErrorCode.Should().Be("I18NItems[0].Car.NumberOfDoors");
    result.Errors[0].ErrorMessage.Should().Contain("NumberOfDoors is required");
}
