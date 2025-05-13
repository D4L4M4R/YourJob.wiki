[Fact]
public void ToBooking_WithInvalidStartDate_SetsToToday()
{
    var order = _fixture.Build<OrderDocument>()
        .With(o => o.CustomAttributes, new List<CustomAttribute>
        {
            new() { Key = "StartDate", Value = "no-date" }
        })
        .Create();

    var result = _mapper.ToBooking(order);

    Assert.NotNull(result);
    Assert.Equal(DateTimeOffset.Now.Date, result.StartDate.Date); // margen de error de horas por ejecución
}
