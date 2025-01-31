Tengo este test:


[Fact]
public void UpdateImages_ShouldWorks_WithActiveMarketplace()
{
    //Arrange
    int stock = 1;
    int campaignGroupId = 1;
    int campaignParentId = 1;
    int countryDelegationId = 1;
    int campaignId = 789987;
    var publicationStatus = CampaignMarketplaceStatus.Published;
    var campaignStatus = CampaignStatus.Created;
    var countrySource = "ES";
    var marketplaceId = "Mock";
    var encrypted = Encrypter.Encrypt(marketplaceId);
    using var context = new SQLContext(CreateOptions());
    context.Database.OpenConnection();
    context.Database.EnsureCreated();
    (new InitDatabaseObjectMother(context)).InitCampaignMockSpain(1, stock, campaignStatus.Description, publicationStatus.Description, campaignId: campaignId, countryDelegationId: countryDelegationId, campaignGroupId: campaignGroupId, campaignParentId: campaignParentId, marketplaceDelegationId: 1);
    var campaignRepo = CreateCampaignRepository();

    var campaign = GetSimplyCampaignSQLFromContext(context, campaignId);
    //Act
    var result = campaignRepo.Object.UpdateMarketplaceImagesWithContext(campaignGroupId, campaign.Id, marketplaceId, countrySource, context);

    //Assert    
    context.EntitiesEvolutions.Where(p => p.EntityId == campaignGroupId).Count().Should().Be(1, "A request for the group was created");
    context.Requests.Where(p => p.EntityId == campaignId.ToString() && !p.Status).Count().Should().Be(1, "For each country delegation a request");
}

Que llama a este método para obtener un mock de CampaignRepository:

private Mock<CampaignRepository> CreateCampaignRepository(Mock<IStockManager> stockManagerParam = null, int? newStockParam = 1, string sError = ""){
...
}


CampaignRepository tiene estos métodos:


public Dictionary<string, List<int>> UpdateMarketplaceImages(int campaignGroupId, int campaignId, string marketplaceId, string countrySource, string source = "OmegaAPI")
{
    using (var _dbContext = new SQLContext(connectionString))
    {
        return UpdateMarketplaceImagesWithContext(campaignGroupId, campaignId, marketplaceId, countrySource, _dbContext, source);
    }
}

internal protected virtual Dictionary<string, List<int>> UpdateMarketplaceImagesWithContext(int campaignGroupId, int campaignId, string marketplaceId, string countrySource, SQLContext _dbContext, string source = "OmegaAPI")
{
    var operationIds = new Dictionary<string, List<int>>();
    Mutex mutCampaignExists = SelectMutexContext(countrySource);
    mutCampaignExists.WaitOne();

    using (var transaction = _dbContext.Database.BeginTransaction())
    {
        try
        {
            var currentCampaign = _dbContext.Campaigns
                .Include(t => t.CampaignGroup.CampaignGroupCountryDelegation).ThenInclude(p => p.CountryDelegation).ThenInclude(p => p.MarketplaceDelegation)
                .Include(t => t.CampaignGroup.PricingGroups)
                .Single(x => x.Id == campaignId);
            var campaignGroup = currentCampaign.CampaignGroup;

            List<RequestSQL> requests = null;
            if (campaignGroup?.CampaignGroupCountryDelegation?.Any() ?? false)
            {
                if (!campaignGroup.CampaignGroupCountryDelegation.Any(x => x.CountryDelegation.MarketplaceDelegation.MarketplaceId == Encrypter.Encrypt(marketplaceId)))
                    throw new MarketplaceNotAvailableInCampaign($"This campaign not exist in the marketplace {marketplaceId}");

                IEnumerable<CampaignGroupCountryDelegationSQL> publishedMarketplaces = GetActiveMarketplaces(currentCampaign.CampaignGroup);
                if (publishedMarketplaces?.Any() ?? false)
                {
                    requests = new List<RequestSQL>();
                    string notes = "";
                    foreach (var campaignGroupCountryDelegation in publishedMarketplaces)
                    {
                        var request = new RequestFactory().RequestToChangeImages(campaignGroupId, campaignGroupCountryDelegation.CountryDelegation);
                        requests.Add(request);
                        var groupEvolutionsObj = FillEvolutions(true, campaignGroupCountryDelegation.CampaignGroup.Id, source, notes, ActionEvolution.Update, campaignGroupCountryDelegation.CountryDelegation);
                        _dbContext.EntitiesEvolutions.AddRange(groupEvolutionsObj);
                    }
                    _dbContext.Requests.AddRange(requests);
                    //To have the request ids
                    _dbContext.SaveChanges();
                    OperationsIdsByRequest(_dbContext, operationIds, requests);
                }
                _dbContext.SaveChanges();
                transaction.Commit();
            }
        }
        catch (Exception)
        {
            transaction.Rollback();
            throw;
        }
        finally
        {
            mutCampaignExists.ReleaseMutex();
        }
    }
    return operationIds;
}



Y al ejecutar me da este mensaje:


  Message: 
    Moq.MockException : 
    Expected invocation on the mock should never have been performed, but was 1 times: p => p.UpdateMarketplaceImages(It.IsAny<int>(), It.IsAny<int>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>())
    
    Performed invocations:
    
       Mock<ICampaignRepository:1> (p):
    
          ICampaignRepository.UpdateMarketplaceImages(1, 1, null, "-", "OmegaAPI")
		  
		  
¿por qué? Si yo no estoy llamando al método UpdateMarketplaceImages