[Fact]
public async Task CreateReservationFromCampaignIdAsync_ShouldCallAddReservationAsync()
{
    // Arrange
    var command = new CreateReservationCommand
    {
        CampaignId = 1,
        Quantity = 1,
        UntilUtc = DateTime.UtcNow.AddDays(1),
        ClientId = "client"
    };

    var service = CreateService();

    _reservationRepository.Setup(x => x.AddReservation(It.IsAny<ReservationData>()))
        .Returns((new Reservation
        {
            Id = 123,
            Campaign = new Domain.Entities.Campaign { OmegaId = "OMEGA1", CampaignCountryId = "ES" },
            UntilUtc = DateTime.UtcNow.AddDays(1)
        }, new Dictionary<string, List<int>>()));

    _reservationNotificationManager.Setup(x => x.SendMessageToServiceBus(It.IsAny<string>(), It.IsAny<int>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>()))
        .ReturnsAsync((true, ""));

    _queue.Setup(q => q.SendMessageAsync(It.IsAny<string>(), It.IsAny<TimeSpan>(), default)).ReturnsAsync(Response.FromValue(Mock.Of<SendReceipt>(), null));

    // Act
    var (id, operationIds) = await service.CreateReservationFromCampaignIdAsync(command, "OWNER", "ES");

    // Assert
    Assert.Equal(123, id);
}
