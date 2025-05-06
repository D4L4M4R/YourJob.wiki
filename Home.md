[Fact]
public void GetPartnerByCode_WhenInCache_ReturnsCachedValue()
{
    // Arrange
    var mockLogger = new Mock<IPlasmaLogger>();
    var mockRepo = new Mock<IPartnerCosmosRepository>();
    var mockCache = new MemoryCache(new MemoryCacheOptions());
    var serviceSettings = Options.Create(new ServiceSettings());

    var partner = new PartnerDocument { Code = "P001" };
    var cacheKey = "_PartnerByCodeCache_P001";
    mockCache.Set(cacheKey, partner);

    var sut = new PartnerService(mockRepo.Object, serviceSettings, mockLogger.Object, mockCache);

    // Act
    var result = sut.GetPartnerByCode("P001");

    // Assert
    result.Should().Be(partner);
}

[Fact]
public void GetPartnerByCode_WhenNotInCache_CallsRepositoryAndCachesResult()
{
    // Arrange
    var mockLogger = new Mock<IPlasmaLogger>();
    var mockRepo = new Mock<IPartnerCosmosRepository>();
    var mockCache = new MemoryCache(new MemoryCacheOptions());
    var serviceSettings = Options.Create(new ServiceSettings());

    var partner = new PartnerDocument { Code = "P001" };
    mockRepo.Setup(x => x.GetPartnersByCodes(It.IsAny<IEnumerable<string>>()))
            .Returns(new[] { partner });

    var sut = new PartnerService(mockRepo.Object, serviceSettings, mockLogger.Object, mockCache);

    // Act
    var result = sut.GetPartnerByCode("P001");

    // Assert
    result.Should().BeEquivalentTo(partner);

    // Verificar que el valor está en caché
    mockCache.TryGetValue("_PartnerByCodeCache_P001", out var cachedValue).Should().BeTrue();
}

[Fact]
public void GetPartnerByCode_WhenExceptionThrown_WritesLogAndThrows()
{
    // Arrange
    var mockLogger = new Mock<IPlasmaLogger>();
    var mockRepo = new Mock<IPartnerCosmosRepository>();
    var mockCache = new MemoryCache(new MemoryCacheOptions());
    var serviceSettings = Options.Create(new ServiceSettings());

    var exception = new Exception("Lookup failed");
    mockRepo.Setup(x => x.GetPartnersByCodes(It.IsAny<IEnumerable<string>>()))
            .Throws(exception);

    var sut = new PartnerService(mockRepo.Object, serviceSettings, mockLogger.Object, mockCache);

    // Act
    var act = () => sut.GetPartnerByCode("P001");

    // Assert
    act.Should().Throw<Exception>().WithMessage("Lookup failed");

    mockLogger.Verify(x => x.WriteLog(
        "GetPartnerByCode",
        LogCodes.Error,
        It.Is<string>(msg => msg.Contains("Unexpected error")),
        It.Is<string>(msg => msg.Contains("Lookup failed"))
    ), Times.Once);
}
