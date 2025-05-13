[Fact]
public void ToBooking_WithNullOrder_ReturnsNull()
{
    var result = _mapper.ToBooking(null);
    Assert.Null(result);
}

[Fact]
public void ToBooking_WithValidOrder_ReturnsBookingModel()
{
    // Arrange
    var order = _fixture.Build<OrderDocument>()
        .With(x => x.CustomAttributes, new List<CustomAttribute>
        {
            new CustomAttribute { Key = "StartDate", Value = DateTime.Now.ToString("yyyy-MM-dd") },
            new CustomAttribute { Key = "FulfilmentType", Value = "Delivery" },
            new CustomAttribute { Key = "Currency", Value = "EUR" },
            new CustomAttribute { Key = "AccountName", Value = "TestAccount" }
        })
        .Create();

    // Act
    var result = _mapper.ToBooking(order);

    // Assert
    Assert.NotNull(result);
    Assert.Equal("TestAccount", result.AccountName);
    Assert.Equal("EUR", result.Currency);
    Assert.Equal(FulfilmentType.Delivery, result.FulfilmentAddress.FulfilmentType);
}
