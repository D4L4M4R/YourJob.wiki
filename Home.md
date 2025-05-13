[Fact]
public void ToBooking_WithAnnualMileageUnitMiles_SetsMiles()
{
    var order = _fixture.Build<OrderDocument>()
        .With(o => o.Pricing, new Pricing { AnnualMileageUnit = "Miles" })
        .With(o => o.CustomAttributes, new List<CustomAttribute>())
        .Create();

    var result = _mapper.ToBooking(order);

    Assert.Equal(AnnualMileageUnit.Miles, result.AnnualMileageUnit);
}
