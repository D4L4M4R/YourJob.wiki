[Fact]
public async Task UpdateCampaignsImagesOK_ShouldSendBatchBusMessages_WhenBatchUpdateIsPresent()
{
    // ARRANGE
    var campaign = CampaignCosmosFactory.GetCorrectCampaign("1234", DateTime.Now, 2019, "OPEL", "CORSA", "Sedan", "1", "1234");
    var campaignImagesData = CampaignSQLFactory.GetCorrectCampaignData("1234", 2019, "OPEL", "CORSA", "Sedan", 1, "1234");
    var imageList = new List<Image> { new Image() };

    // Forzar que haya CampaignGroupCountryDelegations con estado Waiting
    campaignImagesData.CampaignGroupCountryDelegations = new List<CampaignGroupCountryDelegation>
    {
        new CampaignGroupCountryDelegation
        {
            PublicationStatus = CampaignMarketplaceStatus.Waiting.ToString()
        }
    };

    var campaignRepository = _campaignRepository;
    var batchToReturn = new List<Batch>
    {
        new Batch { Id = 999 }
    };

    campaignRepository.Setup(x =>
        x.UpdateCampaignCreatedFromProcessingImages(campaignImagesData, It.IsAny<string>(), out It.Ref<List<int>>.IsAny))
        .Callback((CampaignImagesData _, string _, out List<int> output) =>
        {
            output = new List<int> { 999 }; // Simulamos batchUpdate con un ID válido
        });

    _batchRepository.Setup(x => x.GetByListId(It.IsAny<List<int>>()))
        .Returns(batchToReturn);

    _countryDelegationRepository.Setup(x =>
        x.GetCountryDelegationIdByOwnerMarketplaceId(campaignImagesData.OwnerId, MarketplaceEnum.ALDFlex.MarketplaceId))
        .Returns(1);

    _batchsTopicSender.Setup(x => x.SendBatchToServiceBus(It.IsAny<Batch>(), 1))
        .Returns(Task.CompletedTask)
        .Verifiable("SendBatchToServiceBus no fue llamado");

    // ACT
    var result = await _processImages.Object.UpdateCampaignsImagesOK(campaign, campaignImagesData, imageList, campaign.CampaignId);

    // ASSERT
    result.Item1.Should().BeTrue();
    _batchsTopicSender.Verify(x => x.SendBatchToServiceBus(It.IsAny<Batch>(), 1), Times.Once);
}
