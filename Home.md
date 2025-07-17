[Fact]
public async Task ValidateMkPricingsCommandMarketplaceId_ValidMarketplace_ShouldBeValid()
{
    // Arrange
    var mkPricing = new CreateMarketplacePricesCommand(
        marketplaceId: "LDA", // está en AllMarketplaces
        availableFinanceModes: new List<string>(),
        pricingsModel: new List<PricingCampaignModel>(),
        salePriceModel: new List<SalePriceModel>(),
        loanPriceModel: new List<LoanPriceModel>());

    var campaign = CampaignCommandsFactory.GetCampaignCreateCommand(
        campaignId: "123",
        aSIN: null,
        countrySource: _defaultCountrySource,
        marketplaceId: "LDA",
        secondaryMarketplaces: new List<string>() { "CMS" },
        draft: _defaultDraft,
        locales: _defaultLocales,
        owner: _defaultOwner,
        pricingsCommand: PricingCreateCommandFactory.GetDefaultPricingCommand(),
        imageCommand: ImageCreateCommandFactory.GetDefaultImageCreateCommand(
            ImageCreateCommandFactory.GetDefaultImagesCommand(),
            ImageCreateCommandFactory.GetDefaultOtherImagesCommand(),
            _defaultCountrySource),
        metadataCommand: MetadataCommandFactory.GetMetadataCommand(
            vehicle: VehicleCommandFactory.GetDefaultVehicleCommand()),
        dateCommand: DateCreateCommandFactory.GetDefaultDateCreateCommand(),
        stockCommand: StockCreateCommandFactory.GetStockCreateCommandFactory(),
        currentCampaignDataCommand: null);

    campaign.MkPricingsCommand = new List<CreateMarketplacePricesCommand> { mkPricing };

    // Act
    var result = await _campaignCommandValidator.TestValidateAsync(campaign);

    // Assert
    result.IsValid.Should().BeTrue();
    result.ShouldNotHaveValidationErrorFor("MkPricingsCommand[0].MarketplaceId");
}


[Fact]
public async Task ValidateMkPricingsCommandMarketplaceId_InvalidMarketplace_ShouldReturnError()
{
    // Arrange
    var mkPricing = new CreateMarketplacePricesCommand(
        marketplaceId: "INVALID", // NO está en AllMarketplaces
        availableFinanceModes: new List<string>(),
        pricingsModel: new List<PricingCampaignModel>(),
        salePriceModel: new List<SalePriceModel>(),
        loanPriceModel: new List<LoanPriceModel>());

    var campaign = CampaignCommandsFactory.GetCampaignCreateCommand(
        campaignId: "123",
        aSIN: null,
        countrySource: _defaultCountrySource,
        marketplaceId: "LDA",
        secondaryMarketplaces: new List<string>() { "CMS" },
        draft: _defaultDraft,
        locales: _defaultLocales,
        owner: _defaultOwner,
        pricingsCommand: PricingCreateCommandFactory.GetDefaultPricingCommand(),
        imageCommand: ImageCreateCommandFactory.GetDefaultImageCreateCommand(
            ImageCreateCommandFactory.GetDefaultImagesCommand(),
            ImageCreateCommandFactory.GetDefaultOtherImagesCommand(),
            _defaultCountrySource),
        metadataCommand: MetadataCommandFactory.GetMetadataCommand(
            vehicle: VehicleCommandFactory.GetDefaultVehicleCommand()),
        dateCommand: DateCreateCommandFactory.GetDefaultDateCreateCommand(),
        stockCommand: StockCreateCommandFactory.GetStockCreateCommandFactory(),
        currentCampaignDataCommand: null);

    campaign.MkPricingsCommand = new List<CreateMarketplacePricesCommand> { mkPricing };

    // Act
    var result = await _campaignCommandValidator.TestValidateAsync(campaign);

    // Assert
    result.IsValid.Should().BeFalse();
    result.Errors.Should().ContainSingle(e =>
        e.PropertyName == "MkPricingsCommand[0].MarketplaceId" &&
        e.ErrorCode == "MkPricingsCommand" &&
        e.ErrorMessage.Contains("MarketplaceId 'INVALID' in MkPricingsCommand is not listed in main or secondary marketplaces."));
}
