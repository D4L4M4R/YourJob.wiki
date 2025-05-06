[Fact]
public async Task CreatePartnerIfNotExist_AssignsIdAndTenantAndCallsAddAsync()
{
    // Arrange
    var mockLogger = new Mock<IPlasmaLogger>();
    var mockRepo = new Mock<IPartnerCosmosRepository>();
    var mockCache = new MemoryCache(new MemoryCacheOptions());
    var serviceSettings = Options.Create(new ServiceSettings());

    var partner = new PartnerDocument
    {
        Code = "P001",
        Tenant = null,
        CountrySource = "ES"
    };

    mockRepo.Setup(x => x.AddAsync(It.IsAny<PartnerDocument>()))
            .ReturnsAsync((PartnerDocument p) => p);

    var sut = new PartnerService(mockRepo.Object, serviceSettings, mockLogger.Object, mockCache);

    // Act
    var result = await sut.CreatePartnerIfNotExist(partner);

    // Assert
    result.Should().NotBeNull();
    result.Id.Should().Be("P001");
    result.Tenant.Should().Be("ES");

    mockRepo.Verify(x => x.AddAsync(It.Is<PartnerDocument>(p =>
        p.Id == "P001" && p.Tenant == "ES"
    )), Times.Once);
}


[Fact]
public async Task CreatePartnerIfNotExist_WhenExceptionThrown_WritesLogAndThrows()
{
    // Arrange
    var mockLogger = new Mock<IPlasmaLogger>();
    var mockRepo = new Mock<IPartnerCosmosRepository>();
    var mockCache = new MemoryCache(new MemoryCacheOptions());
    var serviceSettings = Options.Create(new ServiceSettings());

    var partner = new PartnerDocument { Code = "P001" };

    var exception = new Exception("Insert failed");
    mockRepo.Setup(x => x.AddAsync(It.IsAny<PartnerDocument>()))
            .ThrowsAsync(exception);

    var sut = new PartnerService(mockRepo.Object, serviceSettings, mockLogger.Object, mockCache);

    // Act & Assert
    var act = async () => await sut.CreatePartnerIfNotExist(partner);
    await act.Should().ThrowAsync<Exception>().WithMessage("Insert failed");

    mockLogger.Verify(x => x.WriteLog(
        "PartnerService",
        LogCodes.Error,
        It.Is<string>(msg => msg.Contains("Error adding partner")),
        It.Is<string>(msg => msg.Contains("Insert failed"))
    ), Times.Once);
}
