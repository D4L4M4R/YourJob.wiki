[Fact]
public void ClearPartnerCodeCache_RemovesFromCache()
{
    // Arrange
    var mockLogger = new Mock<IPlasmaLogger>();
    var mockRepo = new Mock<IPartnerCosmosRepository>();
    var mockCache = new Mock<IMemoryCache>();
    var serviceSettings = Options.Create(new ServiceSettings());

    var code = "P001";
    var cacheKey = "_PartnerByCodeCache_P001";

    var sut = new PartnerService(mockRepo.Object, serviceSettings, mockLogger.Object, mockCache.Object);

    // Act
    sut.ClearPartnerCodeCache(code);

    // Assert
    mockCache.Verify(x => x.Remove(cacheKey), Times.Once);
}

[Fact]
public void ClearPartnerCodeCache_WhenCacheRemoveFails_WritesLogAndThrows()
{
    // Arrange
    var mockLogger = new Mock<IPlasmaLogger>();
    var mockRepo = new Mock<IPartnerCosmosRepository>();
    var mockCache = new Mock<IMemoryCache>();
    var serviceSettings = Options.Create(new ServiceSettings());

    var code = "P001";
    var cacheKey = "_PartnerByCodeCache_P001";

    mockCache.Setup(x => x.Remove(cacheKey)).Throws(new Exception("Cache remove failed"));

    var sut = new PartnerService(mockRepo.Object, serviceSettings, mockLogger.Object, mockCache.Object);

    // Act
    var act = () => sut.ClearPartnerCodeCache(code);

    // Assert
    act.Should().Throw<Exception>().WithMessage("Cache remove failed");

    mockLogger.Verify(x => x.WriteLog(
        "",
        LogCodes.Error,
        It.Is<string>(msg => msg.Contains("Error at Clear Partner Code")),
        It.Is<string>(msg => msg.Contains("Cache remove failed"))
    ), Times.Once);
}

[Theory]
[InlineData(null)]
[InlineData("")]
public void ClearPartnerCodeCache_WithNullOrEmptyCode_ThrowsArgumentException(string code)
{
    // Arrange
    var mockLogger = new Mock<IPlasmaLogger>();
    var mockRepo = new Mock<IPartnerCosmosRepository>();
    var mockCache = new Mock<IMemoryCache>();
    var serviceSettings = Options.Create(new ServiceSettings());

    var sut = new PartnerService(mockRepo.Object, serviceSettings, mockLogger.Object, mockCache.Object);

    // Act
    var act = () => sut.ClearPartnerCodeCache(code);

    // Assert
    act.Should().Throw<ArgumentException>()
       .WithParameterName("code");
}
