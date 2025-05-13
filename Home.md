public OrderDocument ToOrderFromReturnInfo(OrderDocument order, ReturnInfoModel returnInfoModel)
{
	if (order == null)
	{
		return order;
	}
	if (returnInfoModel == null)
	{
		order.ReturnInformation = null;
	}
	else
	{
		order.ReturnInformation = new ReturnInfo()
		{
			ReturnDate = returnInfoModel.ReturnDate,
			ReturnAddress = new ReturnAddress()
			{
				Address1 = returnInfoModel.ReturnAddress?.Address1,
				Address2 = returnInfoModel.ReturnAddress?.Address2,
				Address3 = returnInfoModel.ReturnAddress?.Address3,
				Address4 = returnInfoModel.ReturnAddress?.Address4,
				Phone = returnInfoModel.ReturnAddress?.Phone,
				StateOrRegion = returnInfoModel.ReturnAddress?.StateOrRegion,
				BusinessName = returnInfoModel.ReturnAddress?.BusinessName,
				City = returnInfoModel.ReturnAddress?.City,
				FulfilmentType = returnInfoModel.ReturnAddress?.FulfilmentType,
				LocationCode = returnInfoModel.ReturnAddress?.LocationCode,
				PostCode = returnInfoModel.ReturnAddress?.PostCode
			}
		};
	}
	return order;
}
