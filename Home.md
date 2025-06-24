[Fact]
public async Task AddWithEvolutionAsync_ShouldReturnExpected()
{
    using var context = new SQLContext(CreateOptions());
    context.Database.OpenConnection();
    context.Database.EnsureCreated();

    // Arrange
    var now = DateTime.UtcNow;

    // Preparamos campaña y grupo con delegación para poder relacionar
    var campaignGroup = new CampaignGroupSQL
    {
        Id = 1,
        SKU = "SKU001",
        CampaignGroupCountryDelegation = new List<CampaignGroupCountryDelegationSQL>
        {
            new CampaignGroupCountryDelegationSQL
            {
                CountryDelegation = new CountryDelegationSQL
                {
                    Id = 1,
                    Name = "Spain"
                }
            }
        }
    };

    var campaign = new CampaignSQL
    {
        Id = 1,
        OmegaId = "CAMP123",
        CampaignGroup = campaignGroup
    };

    var offer = new CampaignOfferSQL
    {
        Id = 1,
        QuoteId = "QUOTE001",
        LaunchDate = now.AddDays(-1),
        DueDate = now.AddDays(1),
        Campaign = campaign
    };

    var repo = new CampaignOfferRepository(MokConfiguration);

    // Act
    var result = await repo.AddWithEvolutionAsyncWithContext(context, offer, campaign);

    // Assert
    var dbOffer = await context.CampaignOffer.FindAsync(1);
    var evolution = await context.EntitiesEvolutions.FirstOrDefaultAsync(x => x.EntityId == 1 && x.EntityType == EntityTypeEnum.CampaignOffer);

    dbOffer.Should().NotBeNull();
    dbOffer.Status.Should().Be(CampaignOfferStatusEnum.Published.ToString());

    evolution.Should().NotBeNull();
    evolution.Description.Should().Be("Campaign offer created");
    result.Should().BeEquivalentTo(dbOffer);
}
