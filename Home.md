public static IEnumerable<object[]> GetTestData()
{
    var fixture = new Fixture(); // AutoFixture para crear datos de prueba

    yield return new object[]
    {
        GetImageModelModificationDTO(1,3),  // Lista de imágenes
        "",                                  // fileNameParam
        false,                               // updateUrl
        fixture.Create<SimplyCampaignSQL>(), // campaignSQL
        fixture.Create<string>(),            // campaignCosmosId
        Guid.NewGuid().ToString()            // marketplaceId
    };
}


[Theory]
[MemberData(nameof(GetTestData))]
public async Task ProcessImages(
    List<ImageModelCreationDTO> images,
    string fileNameParam,
    bool updateUrl,
    SimplyCampaignSQL campaignSQL,
    string campaignCosmosId,
    string marketplaceId)
{
    // Arrange

    // Act

    // Assert
}
