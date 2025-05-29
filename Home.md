[Fact]
public async Task Handle_WhenUpdateInCosmosThrowsException_ShouldBeThrown()
{
    var command = _fixture.Create<DeleteMarketplaceMetadataCommand>();

    _campaignCosmosDBServices = new Mock<ICampaignCosmosDBServices>();
    _campaignCosmosDBServices.Setup(p => p.GetCampaignByIdAsync(It.IsAny<string>()))
        .ReturnsAsync(CurrentData("CMS"));
    _campaignCosmosDBServices.Setup(p => p.UpdatePIMCampaign(It.IsAny<Campaign>(), It.IsAny<string>()))
        .ThrowsAsync(new Exception("cosmos error"));

    var sut = InitSut(_campaignCosmosDBServicesParam: _campaignCosmosDBServices);

    await Assert.ThrowsAsync<Exception>(() => sut.Object.Handle(command));
}
