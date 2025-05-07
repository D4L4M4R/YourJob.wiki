[Fact]
public void GetMasterData_WhenThrowsTenantNotConfiguratedException_LogsAndRethrows()
{
    // Arrange
    var ex = new TenantNotConfiguratedException("tenant error");

    mockMasterDataService.Setup(x => x.ValidationBetweenTenants("origin", "destination"))
                         .Throws(ex);

    var sut = GetSut();

    // Act
    Action act = () => sut.GetMasterData("origin", "destination");

    // Assert
    act.Should().Throw<TenantNotConfiguratedException>();

    mockLogger.Verify(x => x.WriteLog(
        "",
        LogCodes.Error,
        It.Is<string>(msg => msg.Contains("TenantNotConfiguratedException")),
        It.Is<string>(msg => msg.Contains("origin")),
        It.IsAny<string>()), Times.Once);
}
