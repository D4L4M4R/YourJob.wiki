[Fact]
public async Task UpdateCampaignsImagesOK_WithValidCountryDelegationId_ShouldSendBatchToServiceBus()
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
    _countryDelegationRepository.Setup(x => x.GetCountryDelegationIdByOwnerMarketplaceId(It.IsAny<int>(), It.IsAny<int>())).Returns(999);
    _batchsTopicSender.Setup(x => x.SendBatchToServiceBus(batch, 999)).Returns(Task.CompletedTask);

    // Act
    var result = await _processImages.Object.UpdateCampaignsImagesOK(campaign, campaignImagesData, new List<Image>(), campaign.CampaignId);

    // Assert
    result.Should().Be((true, string.Empty));
    _batchsTopicSender.Verify(x => x.SendBatchToServiceBus(It.IsAny<Batch>(), 999), Times.Once);
}
