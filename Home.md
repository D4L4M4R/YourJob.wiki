[Fact]
public async Task UpdatePartner_WithValidPartner_UpdatesAndClearsCache()
{
    // Arrange
    var mockLogger = new Mock<IPlasmaLogger>();
    var mockRepo = new Mock<IPartnerCosmosRepository>();
    var mockCache = new Mock<IMemoryCache>();
    var serviceSettings = Options.Create(new ServiceSettings());

    var partner = new PartnerDocument { Code = "P001" };
    var updatedPartner = new PartnerDocument { Code = "P001", Name = "Updated" };

    mockRepo.Setup(x => x.UpdateAsync(partner)).ReturnsAsync(updatedPartner);
    mockCache.Setup(x => x.Remove("_PartnerByCodeCache_P001"));

    var sut = new PartnerService(mockRepo.Object, serviceSettings, mockLogger.Object, mockCache.Object);

    // Act
    var result = await sut.UpdatePartner(partner);

    // Assert
    result.Should().Be(updatedPartner);
    mockRepo.Verify(x => x.UpdateAsync(partner), Times.Once);
    mockCache.Verify(x => x.Remove("_PartnerByCodeCache_P001"), Times.Once);
}



[Fact]
public async Task UpdatePartner_WhenExceptionThrown_WritesLogAndThrows()
{
    // Arrange
    var mockLogger = new Mock<IPlasmaLogger>();
    var mockRepo = new Mock<IPartnerCosmosRepository>();
    var mockCache = new Mock<IMemoryCache>();
    var serviceSettings = Options.Create(new ServiceSettings());

    var partner = new PartnerDocument { Code = "P001" };
    var exception = new Exception("Update failed");

    mockRepo.Setup(x => x.UpdateAsync(partner)).ThrowsAsync(exception);

    var sut = new PartnerService(mockRepo.Object, serviceSettings, mockLogger.Object, mockCache.Object);

    // Act & Assert
    var act = async () => await sut.UpdatePartner(partner);
    await act.Should().ThrowAsync<Exception>().WithMessage("Update failed");

    mockLogger.Verify(x => x.WriteLog(
        "PartnerService",
        LogCodes.Error,
        It.Is<string>(msg => msg.Contains("Error updating partner")),
        It.Is<string>(msg => msg.Contains("Update failed"))
    ), Times.Once);
}

[Fact]
public async Task UpdatePartner_WithNullCode_ThrowsArgumentNullException()
{
    // Arrange
    var mockLogger = new Mock<IPlasmaLogger>();
    var mockRepo = new Mock<IPartnerCosmosRepository>();
    var mockCache = new Mock<IMemoryCache>();
    var serviceSettings = Options.Create(new ServiceSettings());

    var partner = new PartnerDocument { Code = null };

    var sut = new PartnerService(mockRepo.Object, serviceSettings, mockLogger.Object, mockCache.Object);

    // Act & Assert
    var act = async () => await sut.UpdatePartner(partner);
    await act.Should().ThrowAsync<ArgumentNullException>()
        .WithParameterName("Code");
}
