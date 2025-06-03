[Fact]
public async Task AddReservationAsync_ShouldAddAndSendMessages_WhenSuccess()
{
    // Arrange
    var command = new CreateReservationCommand
    {
        CampaignId = 10,
        Quantity = 5,
        UntilUtc = DateTime.UtcNow.AddDays(1),
        ClientId = "CLIENT1"
    };

    var campaign = new Domain.Entities.Campaign
    {
        OmegaId = "OMEGA123",
        CampaignCountryId = "ES"
    };

    var reservation = new Reservation
    {
        Id = 1,
        Campaign = campaign,
        UntilUtc = command.UntilUtc
    };

    var operationIds = new Dictionary<string, List<int>> { { "op", new List<int> { 1 } } };

    _reservationRepository
        .Setup(r => r.AddReservation(It.IsAny<ReservationData>()))
        .Returns((reservation, operationIds));

    _reservationNotificationManager
        .Setup(m => m.SendMessageToServiceBus(
            Actions.MessageTypes.ReservationCreated,
            reservation.Id,
            campaign.OmegaId,
            campaign.CampaignCountryId,
            It.IsAny<string>(),
            It.IsAny<string>()))
        .ReturnsAsync((true, string.Empty));

    _queue
        .Setup(q => q.SendMessageAsync(It.IsAny<string>(), It.IsAny<TimeSpan>(), default))
        .ReturnsAsync(Response.FromValue(Mock.Of<Azure.Storage.Queues.Models.SendReceipt>(), null));

    var service = CreateService();

    // Act
    var result = await service.AddReservationAsync(command, "OWNER_CODE", "COUNTRY_CODE");

    // Assert
    result.Item1.Should().Be(reservation.Id);
    result.Item2.Should().BeEquivalentTo(operationIds);

    _reservationRepository.Verify(r => r.AddReservation(It.IsAny<ReservationData>()), Times.Once);
    _reservationNotificationManager.Verify(m => m.SendMessageToServiceBus(
        Actions.MessageTypes.ReservationCreated,
        reservation.Id,
        campaign.OmegaId,
        campaign.CampaignCountryId,
        "OWNER_CODE",
        "COUNTRY_CODE"), Times.Once);
    _queue.Verify(q => q.SendMessageAsync(It.IsAny<string>(), It.IsAny<TimeSpan>(), default), Times.Once);
}
