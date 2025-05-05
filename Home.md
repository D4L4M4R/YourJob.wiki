[Fact]
public async Task GetPartnerList_ReturnsList()
{
    // Arrange
    var mockLogger = new Mock<IPlasmaLogger>();
    var mockRepo = new Mock<IPartnerCosmosRepository>();
    var mockCache = new MemoryCache(new MemoryCacheOptions());
    var mockSettings = Options.Create(new ServiceSettings());

    var expectedList = new List<PartnerDocument> { new PartnerDocument { Code = "TEST" } };
    mockRepo.Setup(r => r.GetList()).ReturnsAsync(expectedList);

    var service = new PartnerService(mockRepo.Object, mockSettings, mockLogger.Object, mockCache);

    // Act
    var result = await service.GetPartnerList();

    // Assert
    result.Should().BeEquivalentTo(expectedList);
}


[Fact]
public async Task GetPartnerList_WhenExceptionThrown_WritesLogAndThrows()
{
    // Arrange
    var mockLogger = new Mock<IPlasmaLogger>();
    var mockRepo = new Mock<IPartnerCosmosRepository>();
    var mockCache = new MemoryCache(new MemoryCacheOptions());
    var mockSettings = Options.Create(new ServiceSettings());

    var exception = new Exception("DB error");
    mockRepo.Setup(r => r.GetList()).ThrowsAsync(exception);

    var service = new PartnerService(mockRepo.Object, mockSettings, mockLogger.Object, mockCache);

    // Act & Assert
    var act = async () => await service.GetPartnerList();
    await act.Should().ThrowAsync<Exception>().WithMessage("DB error");

    mockLogger.Verify(x => x.WriteLog(
        "PartnerService",
        LogCodes.Error,
        It.Is<string>(msg => msg.Contains("Error getting partners")),
        It.Is<string>(msg => msg.Contains("DB error"))), Times.Once);
}
