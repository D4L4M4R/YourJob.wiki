[Fact]
public async Task ValidateData_WithValidationErrors_ShouldAddToErrorDescription()
{
    // Arrange
    var command = new CampaignCreateCommand { MarketplaceId = "MKT1" };
    var campaignIdLog = "CID123";
    var receivedJson = "{}";
    var originTenant = "OriginTenant";
    var destinationTenant = "DestTenant";
    var marketplace = "MKT1";
    var owner = "OWNER1";

    var errorDescription = new Dictionary<string, List<string>>();

    var validationErrors = new Dictionary<string, List<string>>
    {
        { "Field1", new List<string> { "Error1", "Error2" } },
        { "Field2", new List<string> { "Error3" } }
    };

    mediator.Setup(m => m.Send(It.IsAny<CampaignCreateValidationCommand>(), default))
            .ReturnsAsync(validationErrors);

    var mapping = new MappingDictionary(); // o algún mock realista si fuera necesario

    masterDataService.Setup(x => x.ValidationBetweenTenants(originTenant, destinationTenant))
                     .Returns(mapping);

    var testService = new TestableCampaignValidationService(
        ownerRepository.Object,
        plasmaLogger.Object,
        countryDelegationRepository.Object,
        cache,
        partnerService.Object,
        masterDataService.Object,
        mediator.Object
    );

    // Act
    await testService.ValidateDataWrapper(command, campaignIdLog, receivedJson, errorDescription, originTenant, destinationTenant, marketplace, owner);

    // Assert
    Assert.Equal(2, errorDescription.Count);
    Assert.Contains("Field1", errorDescription.Keys);
    Assert.Contains("Field2", errorDescription.Keys);
    Assert.Equal(2, errorDescription["Field1"].Count);
    Assert.Single(errorDescription["Field2"]);
    Assert.All(errorDescription["Field1"], e => Assert.StartsWith("MKT1 -", e));
}
