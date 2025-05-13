[Fact]
public void ToBooking_CustomAttributes_IncludeRemainingAttributes()
{
    var order = _fixture.Build<OrderDocument>()
        .With(o => o.CustomAttributes, new List<CustomAttribute>
        {
            new() { Key = "CustomField1", Value = "Value1" },
            new() { Key = "Currency", Value = "EUR" }, // tipificado y debe excluirse
        })
        .Create();

    var result = _mapper.ToBooking(order);

    Assert.Contains(result.CustomAttributes, c => c.Key == "CustomField1" && c.Value == "Value1");
    Assert.DoesNotContain(result.CustomAttributes, c => c.Key == "Currency");
}
