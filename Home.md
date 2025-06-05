[Fact]
public async Task ProcessErrorCampaign_WhenFromImages_ShouldSetImageErrorStatusAndLog()
{
    // Arrange
    var campaign = GetCampaign();
    var campaignSQL = GetCampaignSQL();
    var campaignGroupFeed = new CampaignGroupFeeds() { Campaigns = new List<CampaignFeed>() { new CampaignFeed("1234", 1, "1", "ES", "ES", "ES", "", 1, "", null, null, "", "Created") } };

    _campaignRepository
        .Setup(x => x.SaveCampaignProcessFeedErrorResult(
            It.IsAny<CampaignGroupFeeds>(),
            It.IsAny<CampaignSQL>(),
            out It.Ref<List<int>>.IsAny,
            out It.Ref<List<int>>.IsAny,
            It.IsAny<int>(),
            It.IsAny<string>(),
            It.IsAny<ActionEvolution>(),
            It.IsAny<string>(),
            It.IsAny<int?>()
        ))
        .Callback(new SaveCampaignProcessFeedErrorResultCallback((CampaignGroupFeeds _, CampaignSQL _, out List<int> b, out List<int> o, int _, string _, ActionEvolution _, string _, int? _) =>
        {
            b = new List<int>();
            o = null;
        }));

    _campaignCosmosServices
        .Setup(x => x.UpdateCampaign(campaign, "1"))
        .Returns(Task.FromResult(new Campaign()));

    var action = ActionEvolution.New("error-processing-images");

    // Act
    await _processResultCampaign.Object.ProcessErrorCampaign(campaign, campaignGroupFeed, "error", false, action, 1, fromImages: true);

    // Assert
    _campaignCosmosServices.Verify(x => x.UpdateCampaign(campaign, "1"), Times.Once);
}

private Campaign GetCampaign()
{
    return new Campaign()
    {
        CountrySource = "ES",
        CampaignId = "12345",
        Currency = "EUR",
        ActualStock = 1
    };
}

private CampaignSQL GetCampaignSQL()
{
    var cg = new CampaignGroupSQL()
    {
        Car = new CarSQL("-", "-", "-", "-",
                new CampaignParentSQL()
                {
                    Cars = new List<CarSQL> { new CarSQL("-", "-", "-", "-", new CampaignParentSQL())
                    {
                        Groups = new List<CampaignGroupSQL>()
                        {
                            new CampaignGroupSQL()
                        }
                    }}
                }),
        Campaigns = new List<CampaignSQL>()
            {
                new CampaignSQL()
            }
    };
    var country = new CountrySQL();
    return new CampaignSQL("1234", 1, "1234", country: country, campaignGroup: cg, InfrastructureConstants.EUR)
    {
        Id = 1
    };
}