[Fact]
public async Task DeletePartner_CallsDeleteAndClearsCache()
{
    // Arrange
    var mockLogger = new Mock<IPlasmaLogger>();
    var mockRepo = new Mock<IPartnerCosmosRepository>();
    var mockCache = new Mock<IMemoryCache>();
    var serviceSettings = Options.Create(new ServiceSettings());

    var code = "P001";
    var cacheKey = "_PartnerByCodeCache_" + code;

    mockRepo.Setup(x => x.DeleteAsync("123", code)).Returns(Task.CompletedTask);
    mockCache.Setup(x => x.Remove(cacheKey));

    var sut = new PartnerService(mockRepo.Object, serviceSettings, mockLogger.Object, mockCache.Object);

    // Act
    var result = await sut.DeletePartner("123", code);

    // Assert
    result.Should().BeTrue();
    mockRepo.Verify(x => x.DeleteAsync("123", code), Times.Once);
    mockCache.Verify(x => x.Remove(cacheKey), Times.Once);
}


[Fact]
public async Task DeletePartner_WhenExceptionThrown_WritesLogAndThrows()
{
    // Arrange
    var mockLogger = new Mock<IPlasmaLogger>();
    var mockRepo = new Mock<IPartnerCosmosRepository>();
    var mockCache = new Mock<IMemoryCache>();
    var serviceSettings = Options.Create(new ServiceSettings());

    var code = "P001";
    var exception = new Exception("Delete failed");

    mockRepo.Setup(x => x.DeleteAsync("123", code)).ThrowsAsync(exception);

    var sut = new PartnerService(mockRepo.Object, serviceSettings, mockLogger.Object, mockCache.Object);

    // Act & Assert
    var act = async () => await sut.DeletePartner("123", code);
    await act.Should().ThrowAsync<Exception>().WithMessage("Delete failed");

    mockLogger.Verify(x => x.WriteLog(
        "PartnerService",
        LogCodes.Error,
        It.Is<string>(msg => msg.Contains("Error deleting partner")),
        It.Is<string>(msg => msg.Contains("Delete failed"))
    ), Times.Once);
}
