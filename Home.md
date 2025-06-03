[Theory]
[InlineData(null)]
public async Task AddReservationAsync_ShouldAddAndSendMessages_WhenSuccess(Type addReservationException)
{
    // Arrange
    var command = GetCreateReservationCommand();

    var ownerCountryCode = "ES";
    var countryCountryCode = "ES";

    var campaign = GetCampaignSQL();

    var reservation = new Ald.Omega.Dispatcher.Domain.Reservation(campaign, 1, DateTime.UtcNow.AddDays(6), "clientId");
    var operationIds = new Dictionary<string, List<int>> { { "op", new List<int> { 1 } } };

    if (addReservationException is null)
    {
        _reservationRepository
            .Setup(r => r.AddReservation(It.IsAny<ReservationData>()))
            .Returns((reservation, operationIds));
    }
    else
    {

    }

    _reservationNotificationManager
        .Setup(m => m.SendMessageToServiceBus(
            Actions.MessageTypes.ReservationCreated,
            reservation.Id,
            campaign.OmegaId,
            campaign.CampaignCountryId,
            It.IsAny<string>(),
            It.IsAny<string>()))
        .ReturnsAsync(new Ald.Omega.Dispatcher.ServiceBus.ServiceBusBase.Response() { result = true });

    _queue.Setup(q => q.SendMessageAsync(It.IsAny<string>(), It.IsAny<TimeSpan>(), It.IsAny<TimeSpan>(), default))
        .ReturnsAsync(Azure.Response.FromValue(Mock.Of<Azure.Storage.Queues.Models.SendReceipt>(), null));

    var service = CreateService();

    // Act
    var result = await service.AddReservationAsync(command, ownerCountryCode, countryCountryCode);

    // Assert
    result.Item1.Should().Be(reservation.Id);
    result.Item2.Should().BeEquivalentTo(operationIds);

    _reservationRepository.Verify(r => r.AddReservation(It.IsAny<ReservationData>()), Times.Once);

    if (addReservationException is not null)
    {

    }

    _reservationNotificationManager.Verify(m => m.SendMessageToServiceBus(
    Actions.MessageTypes.ReservationCreated,
    reservation.Id,
    campaign.OmegaId,
    campaign.CampaignCountryId,
    ownerCountryCode,
    countryCountryCode), Times.Once);

    _queue.Verify(q => q.SendMessageAsync(It.IsAny<string>(), It.IsAny<TimeSpan>(), It.IsAny<TimeSpan?>(), default), Times.Once);
}