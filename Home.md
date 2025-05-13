[Fact]
public void ToOrderFromReturnInfo_OrderIsNull_ShouldReturnNull()
{
	// Arrange
	OrderDocument order = null;
	ReturnInfoModel returnInfo = new();

	// Act
	var result = _mapper.ToOrderFromReturnInfo(order, returnInfo);

	// Assert
	Assert.Null(result);
}

[Fact]
public void ToOrderFromReturnInfo_ReturnInfoModelIsNull_ShouldSetReturnInformationToNull()
{
	// Arrange
	var order = new OrderDocument
	{
		ReturnInformation = new ReturnInfo()
	};
	ReturnInfoModel returnInfo = null;

	// Act
	var result = _mapper.ToOrderFromReturnInfo(order, returnInfo);

	// Assert
	Assert.NotNull(result);
	Assert.Null(result.ReturnInformation);
}

[Fact]
public void ToOrderFromReturnInfo_ValidReturnInfo_ShouldMapAllFieldsCorrectly()
{
	// Arrange
	var returnInfoModel = new ReturnInfoModel
	{
		ReturnDate = DateTime.UtcNow.Date,
		ReturnAddress = new FulfilmentAddressModel
		{
			Address1 = "A1",
			Address2 = "A2",
			Address3 = "A3",
			Address4 = "A4",
			Phone = "123456789",
			StateOrRegion = "Madrid",
			BusinessName = "Empresa S.L.",
			City = "Madrid",
			FulfilmentType = FulfilmentType.Delivery,
			LocationCode = "LC001",
			PostCode = "28001"
		}
	};

	var order = new OrderDocument();

	// Act
	var result = _mapper.ToOrderFromReturnInfo(order, returnInfoModel);

	// Assert
	Assert.NotNull(result);
	Assert.NotNull(result.ReturnInformation);
	Assert.Equal("A1", result.ReturnInformation.ReturnAddress.Address1);
	Assert.Equal("A2", result.ReturnInformation.ReturnAddress.Address2);
	Assert.Equal("A3", result.ReturnInformation.ReturnAddress.Address3);
	Assert.Equal("A4", result.ReturnInformation.ReturnAddress.Address4);
	Assert.Equal("123456789", result.ReturnInformation.ReturnAddress.Phone);
	Assert.Equal("Madrid", result.ReturnInformation.ReturnAddress.StateOrRegion);
	Assert.Equal("Empresa S.L.", result.ReturnInformation.ReturnAddress.BusinessName);
	Assert.Equal("Madrid", result.ReturnInformation.ReturnAddress.City);
	Assert.Equal("28001", result.ReturnInformation.ReturnAddress.PostCode);
	Assert.Equal(FulfilmentType.Delivery, result.ReturnInformation.ReturnAddress.FulfilmentType);
	Assert.Equal("LC001", result.ReturnInformation.ReturnAddress.LocationCode);
}
