He cambiado en el método ProcessErrorCampaign esto

if (batchUpdate.Any())

por esto

if (batchUpdate?.Any() ?? false)


Este test ya funciona:

 [Fact]
 public async Task ProcessErrorCampaign_WhenFromImages_ShouldSetImageErrorStatusAndLog()
 {
     // Arrange
     var campaign = GetCampaign();
     var campaignSQL = GetCampaignSQL();
     var campaignGroupFeed = new CampaignGroupFeeds()
     {
         CampaignGroupCountryDelegation = new List<CountryDelegationFeed>() { new CountryDelegationFeed() { CountryDelegationId = 1, } },
         Campaigns = new List<CampaignFeed>()
         {
             new CampaignFeed("1234", 1, "1", "ES", "ES", "ES", "", 1, "", null, null, "", "Created")
         }
     };

     _campaignRepository
         .Setup(x => x.SaveCampaignProcessFeedErrorResult(
             It.IsAny<CampaignGroupFeeds>(),
             It.IsAny<CampaignFeed>(),
             out It.Ref<List<int>>.IsAny,
             out It.Ref<List<int>>.IsAny,
             It.IsAny<int>(),
             It.IsAny<string>(),
             It.IsAny<string>(),
             It.IsAny<ActionEvolution>(),
             It.IsAny<string>(),
             It.IsAny<string>(),
             It.IsAny<int?>()
         ));

     _campaignCosmosServices
         .Setup(x => x.UpdateCampaign(campaign, "1"))
         .Returns(Task.FromResult(new Campaign()));

     var action = ActionEvolution.New("error-processing-images");

     // Act
     await _processResultCampaign.Object.ProcessErrorCampaign(campaign, campaignGroupFeed, "error", false, action, 1, fromImages: true);

     // Assert
     _campaignCosmosServices.Verify(x => x.UpdateCampaign(It.IsAny<Campaign>(), It.IsAny<string>()), Times.Once);
 }

Pasemos al siguiente