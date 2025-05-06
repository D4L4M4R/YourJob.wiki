[Fact]
public void GetPartnersByCodes_ReturnsPartnerList()
{
    // Arrange
    var mockLogger = new Mock<IPlasmaLogger>();
    var mockRepo = new Mock<IPartnerCosmosRepository>();
    var mockCache = new Mock<IMemoryCache>();
    var serviceSettings = Options.Create(new ServiceSettings());

    var codes = new[] { "P001", "P002" };
    var expectedPartners = new List<PartnerDocument>
    {
        new PartnerDocument { Code = "P001" },
        new PartnerDocument { Code = "P002" }
    };

    mockRepo.Setup(x => x.GetPartnersByCodes(codes)).Returns(expectedPartners);

    var sut = new PartnerService(mockRepo.Object, serviceSettings, mockLogger.Object, mockCache.Object);

    // Act
    var result = sut.GetPartnersByCodes(codes);

    // Assert
    result.Should().BeEquivalentTo(expectedPartners);
}

[Fact]
public void GetPartnersByCodes_WhenExceptionThrown_WritesLogAndThrows()
{
    // Arrange
    var mockLogger = new Mock<IPlasmaLogger>();
    var mockRepo = new Mock<IPartnerCosmosRepository>();
    var mockCache = new Mock<IMemoryCache>();
    var serviceSettings = Options.Create(new ServiceSettings());

    var codes = new[] { "P001", "P002" };
    var exception = new Exception("Repository failure");

    mockRepo.Setup(x => x.GetPartnersByCodes(codes)).Throws(exception);

    var sut = new PartnerService(mockRepo.Object, serviceSettings, mockLogger.Object, mockCache.Object);

    // Act
    var act = () => sut.GetPartnersByCodes(codes);

    // Assert
    act.Should().Throw<Exception>().WithMessage("Repository failure");

    mockLogger.Verify(x => x.WriteLog(
        "PartnerService",
        LogCodes.Error,
        It.Is<string>(msg => msg.Contains("Error getting partner by codes")),
        It.Is<string>(msg => msg.Contains("Repository failure"))
    ), Times.Once);
}
