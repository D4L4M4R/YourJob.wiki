[Fact]
public void UpdateSoldWithError_WhenRepositoryThrows_ShouldLogAndThrow()
{
    // Arrange
    var campaign = new SimplyCampaignSQL
    {
        Id = 123,
        OmegaId = "OMEGA1",
        ValidationStatus = "Created",
        Draft = false,
        StockQuantity = 5,
        OwnerCountryCode = "ES",
        OwnerSubscription = "SUB1",
        CampaignGroupId = 1,
        CampaignParentId = 1,
        CampaignCountryId = "ES",
        CountryCountryCode = "ES",
        Sold = false,
        PlateNumber = "1234GNK",
        SimplyCampaignGroupCountryDelegations = new List<SimplyCampaignSQL.SimplyCampaignGroupCountryDelegation>()
    };

    var marketplaceId = "MK1";

    _campaignGroupCountryDelegationRepository
        .Setup(x => x.UpdateSoldWithErrorWithRequest(campaign, marketplaceId))
        .Throws(new Exception("Error interno"));

    // Act
    Action act = () => _campaignMarketplacesService.UpdateSoldWithError(campaign, marketplaceId);

    // Assert
    act.Should().Throw<Exception>().WithMessage("*Error interno*");
    _plasmaLogger.Verify(x => x.WriteLog("123", LogCodes.Error, "", 
        It.Is<string>(msg => msg.Contains("Error updating SoldWithError")), 
        It.IsAny<string>()), Times.Once());
}
