[Fact]
public void FillMarketplacePricings_ShouldUpdateExistingMarketplaceIfAlreadyPresent()
{
    // Arrange
    var service = CreateDefaultServiceBase().Object;
    var campaign = new Campaign
    {
        CampaignMarketplaces = new List<CampaignMarketplace>
        {
            new CampaignMarketplace
            {
                MarketplaceId = "LDA",
                Pricings = new List<RepositoryCosmosDB.Models.Pricing> { new RepositoryCosmosDB.Models.Pricing { PricingId = "Old" } },
                SalePrices = new List<RepositoryCosmosDB.Models.SalePrice>(),
                LoanPrices = new List<RepositoryCosmosDB.Models.LoanPrice>(),
                AvailableFinanceModes = new List<string> { "oldMode" }
            }
        }
    };

    var mkPricing = new CreateMarketplacePricesCommand(
        "LDA",
        new List<string> { "leasing" },
        new List<PricingCampaignModel> { new PricingCampaignModel { PricingId = "New" } },
        new List<SalePriceModel>(),
        new List<LoanPriceModel>());

    var expectedPricings = new List<RepositoryCosmosDB.Models.Pricing>
    {
        new RepositoryCosmosDB.Models.Pricing { PricingId = "New" }
    };

    _mapper.Setup(m => m.Map<List<RepositoryCosmosDB.Models.Pricing>>(mkPricing.PricingsModel))
           .Returns(expectedPricings);
    _mapper.Setup(m => m.Map<List<RepositoryCosmosDB.Models.SalePrice>>(mkPricing.SalePriceModel))
           .Returns(new List<RepositoryCosmosDB.Models.SalePrice>());
    _mapper.Setup(m => m.Map<List<RepositoryCosmosDB.Models.LoanPrice>>(mkPricing.LoanPriceModel))
           .Returns(new List<RepositoryCosmosDB.Models.LoanPrice>());

    // Act
    service.FillMarketplacePricings(new List<CreateMarketplacePricesCommand> { mkPricing }, campaign);

    // Assert
    campaign.CampaignMarketplaces.Should().HaveCount(1); // no se agrega, se actualiza
    var updated = campaign.CampaignMarketplaces.First();
    updated.MarketplaceId.Should().Be("LDA");
    updated.Pricings.Should().ContainSingle(p => p.PricingId == "New");
    updated.AvailableFinanceModes.Should().ContainSingle(m => m == "leasing");
}
