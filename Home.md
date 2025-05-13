[Fact]
public void ToBooking_WithInvalidFees_SetsNulls()
{
    var order = _fixture.Build<OrderDocument>()
        .With(o => o.CustomAttributes, new List<CustomAttribute>
        {
            new() { Key = "DeliveryFee", Value = "not-a-number" },
            new() { Key = "RelocationFee", Value = "" }
        })
        .Create();

    var result = _mapper.ToBooking(order);

    Assert.Null(result.DeliveryFee);
    Assert.Null(result.RelocationFee);
}
