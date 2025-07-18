[Fact]
public void FillMarketplacePricings_ShouldMapAndAddToCampaignMarketplaces()
{
    // Arrange
    var service = CreateDefaultServiceBase().Object;
    var campaign = new Campaign();

    var mkPricing = new CreateMarketplacePricesCommand(
        "LDA",
        new List<string> { "leasing" },
        new List<PricingCampaignModel> { new PricingCampaignModel { PricingId = "P1" } },
        new List<SalePriceModel> { new SalePriceModel { PricingId = "P1", Price = 1000, Type = "cash" } },
        new List<LoanPriceModel> { new LoanPriceModel { PricingId = "P1", MonthFee = 100 } });

    var commands = new List<CreateMarketplacePricesCommand> { mkPricing };

    var expectedMarketplace = new CampaignMarketplace()
    {
        MarketplaceId = "LDA",
        Pricings = new List<RepositoryCosmosDB.Models.Pricing>(),
        SalePrices = new List<RepositoryCosmosDB.Models.SalePrice>(),
        LoanPrices = new List<RepositoryCosmosDB.Models.LoanPrice>(),
        AvailableFinanceModes = new List<string> { "leasing" }
    };

    _mapper.Setup(m => m.Map<List<RepositoryCosmosDB.Models.Pricing>>(mkPricing.PricingsModel))
           .Returns(expectedMarketplace.Pricings);
    _mapper.Setup(m => m.Map<List<RepositoryCosmosDB.Models.SalePrice>>(mkPricing.SalePriceModel))
           .Returns(expectedMarketplace.SalePrices);
    _mapper.Setup(m => m.Map<List<RepositoryCosmosDB.Models.LoanPrice>>(mkPricing.LoanPriceModel))
           .Returns(expectedMarketplace.LoanPrices);

    // Act
    service.FillMarketplacePricings(commands, campaign);

    // Assert
    campaign.CampaignMarketplaces.Should().HaveCount(1);
    campaign.CampaignMarketplaces[0].MarketplaceId.Should().Be("LDA");
    campaign.CampaignMarketplaces[0].AvailableFinanceModes.Should().Contain("leasing");
}
