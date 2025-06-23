[Fact]
public async Task GetMarketplacesList_WithRepositoryThrowing_ShouldLogAndThrow()
{
    // Arrange
    var campaign = _fixture.Build<SimplyCampaignSQL>()
        .With(x => x.Id, 1)
        .With(x => x.CampaignGroupId, 123)
        .Create();

    _campaignGroupCountryDelegationRepository
        .Setup(r => r.GetListByCampaignGroupIdAsync(It.IsAny<int>()))
        .Throws(new Exception("DB error"));

    // Act
    Func<Task> act = async () => await _campaignMarketplacesService.GetMarketplacesList(campaign);

    // Assert
    await act.Should().ThrowAsync<Exception>().WithMessage("*DB error*");
    _plasmaLogger.Verify(p => p.WriteLog("1", LogCodes.Error, "", It.Is<string>(msg => msg.Contains("Error getting list of marketplaces")), It.IsAny<string>()), Times.Once());
}
