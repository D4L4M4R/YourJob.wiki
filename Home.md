[Fact]
public async Task UpdateCampaignsImagesOK_WithExceptionSendingBatches_ShouldLogAndThrow()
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
    _batchsTopicSender.Setup(x => x.SendBatchToServiceBus(It.IsAny<Batch>(), 999)).ThrowsAsync(new Exception("SB error"));

    // Act
    Func<Task> act = () => _processImages.Object.UpdateCampaignsImagesOK(campaign, campaignImagesData, new List<Image>(), campaign.CampaignId);

    // Assert
    await act.Should().ThrowAsync<Exception>().WithMessage("*SB error*");
    _plasmaLogger.Verify(x =>
        x.WriteLog(
            campaign.CampaignId,
            LogCodes.Error,
            It.Is<string>(s => s.Contains("Error sending batchs to service bus")),
            It.IsAny<string>(),
            It.IsAny<string>()),
        Times.Once);
}
