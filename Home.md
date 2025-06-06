[Fact]
public async Task UpdateCampaignsImagesOK_WhenNoCountryDelegationId_ShouldLogWarning()
{
    // Arrange
    var campaign = CampaignCosmosFactory.GetCorrectCampaign("1234", DateTime.Now, 2019, "OPEL", "CORSA", "Sedan", "1", "1234");
    var campaignImagesData = CampaignSQLFactory.GetCorrectCampaignData("1234", 2019, "OPEL", "CORSA", "Sedan", 1, "1234");

    var campaignGroupCountryDelegation = new CampaignGroupCountryDelegation
    {
        PublicationStatus = CampaignMarketplaceStatus.Waiting.ToString()
    };
    campaignImagesData.CampaignGroupCountryDelegations = new List<CampaignGroupCountryDelegation> { campaignGroupCountryDelegation };

    var batch = new Batch { Id = 123 };
    _batchRepository.Setup(x => x.GetByListId(It.IsAny<List<int>>())).Returns(new List<Batch> { batch });
    _countryDelegationRepository.Setup(x => x.GetCountryDelegationIdByOwnerMarketplaceId(It.IsAny<int>(), It.IsAny<int>())).Returns((int?)null);

    // Act
    var result = await _processImages.Object.UpdateCampaignsImagesOK(campaign, campaignImagesData, new List<Image>(), campaign.CampaignId);

    // Assert
    result.Should().Be((true, string.Empty));
    _plasmaLogger.Verify(x =>
        x.WriteLog(
            It.Is<string>(s => s.Contains("Process Images: No country delegation id")),
            LogCodes.Warning,
            It.IsAny<string>(),
            It.Is<string>(s => s.Contains("CampaignId") && s.Contains("BatchId")),
            It.IsAny<string>()),
        Times.Once);

    _batchsTopicSender.Verify(x => x.SendBatchToServiceBus(It.IsAny<Batch>(), It.IsAny<int>()), Times.Never);
}
