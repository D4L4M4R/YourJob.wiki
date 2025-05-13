[Fact]
public void MapBookingModelToCommand_BookingModelIsNull_ShouldReturnNull()
{
	// Arrange
	BookingModel bookingModel = null;

	// Act
	var result = _mapper.MapBookingModelToCommand(bookingModel);

	// Assert
	Assert.Null(result);
}

[Fact]
public void MapBookingModelToCommand_WithValidModel_ShouldMapAllPropertiesCorrectly()
{
	// Arrange
	var model = _fixture.Build<BookingModel>()
		.With(b => b.FulfilmentAddress, new FulfilmentAddressModel
		{
			Address1 = "A1",
			Address2 = "A2",
			Address3 = "A3",
			Address4 = "A4",
			BusinessName = "Biz",
			City = "City",
			PostCode = "12345",
			StateOrRegion = "Region",
			Phone = "555-123",
			FulfilmentType = FulfilmentType.Collection,
			LocationCode = "LOC123"
		})
		.With(b => b.CustomAttributes, new List<CustomAttributeModel>
		{
			new CustomAttributeModel { Key = "FulfilmentType", Value = "Collection" },
			new CustomAttributeModel { Key = "AnotherKey", Value = "AnotherValue" }
		})
		.With(b => b.Price, 1500.00)
		.Create();

	// Act
	var result = _mapper.MapBookingModelToCommand(model);

	// Assert
	Assert.NotNull(result);
	Assert.Equal(model.AccountName, result.AccountName);
	Assert.Equal(model.FulfilmentAddress.Address1, result.FulfilmentAddress.Address1);
	Assert.Equal(model.Price, result.Price);
	Assert.Equal(model.Currency, result.Currency);
	Assert.Equal(model.Driver, result.Driver);
	Assert.Equal(FulfilmentType.Collection, result.FulfilmentAddress.FulfilmentType);
	Assert.Equal(model.CampaignId, result.CampaignId);
	Assert.Equal(model.MarketplaceId, result.MarketplaceId);
	Assert.Equal(model.MarketplaceOrderId, result.MarketplaceOrderId);
	Assert.Equal("AnotherKey", result.BookingInfo.CustomAttributes.First().Key);
	Assert.Equal("AnotherValue", result.BookingInfo.CustomAttributes.First().Value);
}

[Fact]
public void MapBookingModelToCommand_WithNullFulfilmentAddress_ShouldSetCommandAddressToNull()
{
	// Arrange
	var model = _fixture.Build<BookingModel>()
		.With(b => b.FulfilmentAddress, null as FulfilmentAddressModel)
		.Create();

	// Act
	var result = _mapper.MapBookingModelToCommand(model);

	// Assert
	Assert.NotNull(result);
	Assert.Null(result.FulfilmentAddress);
}

[Fact]
public void MapBookingModelToCommand_WithoutFulfilmentTypeInCustomAttributes_ShouldUseDefaultDelivery()
{
	// Arrange
	var model = _fixture.Build<BookingModel>()
		.With(b => b.FulfilmentAddress, new FulfilmentAddressModel())
		.With(b => b.CustomAttributes, new List<CustomAttributeModel>
		{
			new CustomAttributeModel { Key = "OtherKey", Value = "OtherValue" }
		})
		.Create();

	// Act
	var result = _mapper.MapBookingModelToCommand(model);

	// Assert
	Assert.NotNull(result);
	Assert.Equal(FulfilmentType.Delivery, result.FulfilmentAddress.FulfilmentType);
}
