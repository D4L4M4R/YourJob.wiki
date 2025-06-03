private void CreateOrdersIfMock(List<FullCampaignSQL> campaignsToCreateOrder)
{
    if (campaignsToCreateOrder?.Any() ?? false)
    {
        var mockOrders = campaignsToCreateOrder
            .Where(c => c.IsMock)
            .ToList();

        if (mockOrders.Any())
        {
            _createCampaignService.CreateOrderFromCampaigns(mockOrders);
        }
    }
}


[Fact]
public void CreateOrdersIfMock_Should_DoNothing_When_List_IsNull()
{
    // Arrange
    var service = CreateService();

    // Act
    service.InvokeNonPublicMethod("CreateOrdersIfMock", (List<FullCampaignSQL>)null);

    // Assert
    _createCampaignService.Verify(x => x.CreateOrderFromCampaigns(It.IsAny<List<FullCampaignSQL>>()), Times.Never);
}

[Fact]
public void CreateOrdersIfMock_Should_DoNothing_When_List_IsEmpty()
{
    // Arrange
    var service = CreateService();

    // Act
    service.InvokeNonPublicMethod("CreateOrdersIfMock", new List<FullCampaignSQL>());

    // Assert
    _createCampaignService.Verify(x => x.CreateOrderFromCampaigns(It.IsAny<List<FullCampaignSQL>>()), Times.Never);
}


[Fact]
public void CreateOrdersIfMock_Should_DoNothing_When_NoMockCampaigns()
{
    // Arrange
    var campaigns = new List<FullCampaignSQL>
    {
        new FullCampaignSQL { IsMock = false },
        new FullCampaignSQL { IsMock = false }
    };

    var service = CreateService();

    // Act
    service.InvokeNonPublicMethod("CreateOrdersIfMock", campaigns);

    // Assert
    _createCampaignService.Verify(x => x.CreateOrderFromCampaigns(It.IsAny<List<FullCampaignSQL>>()), Times.Never);
}


[Fact]
public void CreateOrdersIfMock_Should_CallService_When_ThereAreMockCampaigns()
{
    // Arrange
    var campaigns = new List<FullCampaignSQL>
    {
        new FullCampaignSQL { IsMock = false },
        new FullCampaignSQL { IsMock = true }
    };

    var service = CreateService();

    // Act
    service.InvokeNonPublicMethod("CreateOrdersIfMock", campaigns);

    // Assert
    _createCampaignService.Verify(x => x.CreateOrderFromCampaigns(
        It.Is<List<FullCampaignSQL>>(l => l.Count == 1 && l.All(c => c.IsMock))), Times.Once);
}
