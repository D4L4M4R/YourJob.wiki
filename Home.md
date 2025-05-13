[Fact]
public void ToBooking_WithBasicValidOrder_ReturnsBookingModel()
{
    var order = _fixture.Build<OrderDocument>()
        .With(o => o.CustomAttributes, new List<CustomAttribute>
        {
            new() { Key = "StartDate", Value = DateTime.UtcNow.ToString("yyyy-MM-dd") },
            new() { Key = "FulfilmentType", Value = "Delivery" },
            new() { Key = "Currency", Value = "EUR" },
            new() { Key = "AccountName", Value = "TestAccount" }
        })
        .Create();

    var result = _mapper.ToBooking(order);

    Assert.NotNull(result);
    Assert.Equal("TestAccount", result.AccountName);
    Assert.Equal("EUR", result.Currency);
    Assert.Equal(FulfilmentType.Delivery, result.FulfilmentAddress.FulfilmentType);
}
