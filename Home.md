[Theory]
[InlineData(null)]
[InlineData("")]
[InlineData("   ")]
public void GetMasterData_WhenOriginTenantIsNullOrEmpty_ThrowsArgumentException(string originTenant)
{
    // Arrange
    var sut = GetSut();

    // Act
    Action act = () => sut.GetMasterData(originTenant, "destination");

    // Assert
    act.Should().Throw<ArgumentException>()
       .WithMessage("*originTenant*");
}
