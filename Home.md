[Fact]
public void GetMasterData_WhenThrowsGenericException_LogsAndRethrows()
{
    // Arrange
    var ex = new Exception("generic error");

    mockMasterDataService.Setup(x => x.ValidationBetweenTenants("origin", "destination"))
                         .Throws(ex);

    var sut = GetSut();

    // Act
    Action act = () => sut.GetMasterData("origin", "destination");

    // Assert
    act.Should().Throw<Exception>();

    mockLogger.Verify(x => x.WriteLog(
        "",
        LogCodes.Error,
        It.Is<string>(msg => msg.Contains("Error getting master data")),
        It.Is<string>(msg => msg.Contains("origin")),
        It.IsAny<string>()), Times.Once);
}
