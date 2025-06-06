[Fact]
public async Task UpdateCampaignsImagesOK_WhenNoBatchesReturned_ShouldCompleteSuccessfully()
{
    // Arrange
    var campaign = CampaignCosmosFactory.GetCorrectCampaign("1234", DateTime.Now, 2019, "OPEL", "CORSA", "Sedan", "1", "1234");
    var campaignImagesData = CampaignSQLFactory.GetCorrectCampaignData("1234", 2019, "OPEL", "CORSA", "Sedan", 1, "1234");

    var campaignGroupCountryDelegation = new CampaignGroupCountryDelegation
    {
        PublicationStatus = CampaignMarketplaceStatus.Waiting.ToString()
    };
    campaignImagesData.CampaignGroupCountryDelegations = new List<CampaignGroupCountryDelegation> { campaignGroupCountryDelegation };

    // Se devuelven 2 IDs pero ningún batch correspondiente
    _batchRepository.Setup(x => x.GetByListId(It.IsAny<List<int>>())).Returns(new List<Batch>());
    
    // Devolvemos un valor válido para evitar warning logs
    _countryDelegationRepository.Setup(x => x.GetCountryDelegationIdByOwnerMarketplaceId(It.IsAny<int>(), It.IsAny<int>()))
        .Returns(1);

    // Act
    var result = await _processImages.Object.UpdateCampaignsImagesOK(campaign, campaignImagesData, new List<Image>(), campaign.CampaignId);

    // Assert
    result.Should().Be((true, string.Empty));
    
    _batchsTopicSender.Verify(x => x.SendBatchToServiceBus(It.IsAny<Batch>(), It.IsAny<int>()), Times.Never);
    _plasmaLogger.Verify(x =>
        x.WriteLog(It.IsAny<string>(), LogCodes.Warning, It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>()),
        Times.Never);
}
