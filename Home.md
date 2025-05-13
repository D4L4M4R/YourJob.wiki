[Fact]
public void ToReturnInfo_OrderIsNull_ShouldReturnNull()
{
	// Arrange
	OrderDocument order = null;

	// Act
	var result = _mapper.ToReturnInfo(order);

	// Assert
	Assert.Null(result);
}

[Fact]
public void ToReturnInfo_ReturnInformationIsNull_ShouldReturnNull()
{
	// Arrange
	var order = new OrderDocument
	{
		ReturnInformation = null
	};

	// Act
	var result = _mapper.ToReturnInfo(order);

	// Assert
	Assert.Null(result);
}

[Fact]
public void ToReturnInfo_ValidReturnInformation_ShouldMapCorrectly()
{
	// Arrange
	var expectedDate = DateTime.UtcNow.Date;
	var order = new OrderDocument
	{
		ReturnInformation = new ReturnInfo
		{
			ReturnDate = expectedDate,
			ReturnAddress = new ReturnAddress
			{
				Address1 = "A1",
				Address2 = "A2",
				Address3 = "A3",
				Address4 = "A4",
				Phone = "123456789",
				StateOrRegion = "Madrid",
				BusinessName = "Empresa S.L.",
				City = "Madrid",
				PostCode = "28001",
				FulfilmentType = FulfilmentType.Delivery,
				LocationCode = "LC001"
			}
		}
	};

	// Act
	var result = _mapper.ToReturnInfo(order);

	// Assert
	Assert.NotNull(result);
	Assert.Equal(expectedDate, result.ReturnDate);
	Assert.Equal("A1", result.ReturnAddress.Address1);
	Assert.Equal("A2", result.ReturnAddress.Address2);
	Assert.Equal("A3", result.ReturnAddress.Address3);
	Assert.Equal("A4", result.ReturnAddress.Address4);
	Assert.Equal("123456789", result.ReturnAddress.Phone);
	Assert.Equal("Madrid", result.ReturnAddress.StateOrRegion);
	Assert.Equal("Empresa S.L.", result.ReturnAddress.BusinessName);
	Assert.Equal("Madrid", result.ReturnAddress.City);
	Assert.Equal("28001", result.ReturnAddress.PostCode);
	Assert.Equal(FulfilmentType.Delivery, result.ReturnAddress.FulfilmentType);
	Assert.Equal("LC001", result.ReturnAddress.LocationCode);
}
