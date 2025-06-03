[Theory]
[InlineData(null)]
[InlineData(typeof(InitialStockException))]
[InlineData(typeof(OutOfStockException))]
[InlineData(typeof(InvalidOperationException))]
[InlineData(typeof(Exception))] // Generic fallback
public async Task AddReservationAsync_ShouldHandleVariousExceptions(Type addReservationException)
{
    // Arrange
    var command = GetCreateReservationCommand();
    var ownerCountryCode = "ES";
    var countryCountryCode = "ES";
    var campaign = GetCampaignSQL();

    var reservation = new Ald.Omega.Dispatcher.Domain.Reservation(campaign, 1, DateTime.UtcNow.AddDays(6), "clientId");
    var operationIds = new Dictionary<string, List<int>> { { "op", new List<int> { 1 } } };

    if (addReservationException == null)
    {
        _reservationRepository
            .Setup(r => r.AddReservation(It.IsAny<ReservationData>()))
            .Returns((reservation, operationIds));
    }
    else
    {
        var exceptionInstance = (Exception)Activator.CreateInstance(addReservationException);
        _reservationRepository
            .Setup(r => r.AddReservation(It.IsAny<ReservationData>()))
            .Throws(exceptionInstance);
    }

    _reservationNotificationManager
        .Setup(m => m.SendMessageToServiceBus(
            Actions.MessageTypes.ReservationCreated,
            It.IsAny<int>(),
            It.IsAny<string>(),
            It.IsAny<string>(),
            It.IsAny<string>(),
            It.IsAny<string>()))
        .ReturnsAsync(new Ald.Omega.Dispatcher.ServiceBus.ServiceBusBase.Response() { result = true });

    _queue.Setup(q => q.SendMessageAsync(It.IsAny<string>(), It.IsAny<TimeSpan>(), It.IsAny<TimeSpan>(), default))
        .ReturnsAsync(Azure.Response.FromValue(Mock.Of<Azure.Storage.Queues.Models.SendReceipt>(), null));

    var service = CreateService();

    // Act & Assert
    if (addReservationException == null)
    {
        var result = await service.AddReservationAsync(command, ownerCountryCode, countryCountryCode);
        result.Item1.Should().Be(reservation.Id);
        result.Item2.Should().BeEquivalentTo(operationIds);
    }
    else
    {
        var ex = await Assert.ThrowsAsync<Exception>(() => service.AddReservationAsync(command, ownerCountryCode, countryCountryCode));

        switch (addReservationException.Name)
        {
            case nameof(InitialStockException):
            case nameof(OutOfStockException):
                _plasmaLogger.Verify(p => p.WriteLog(
                    It.IsAny<string>(),
                    LogCodes.Warning,
                    It.IsAny<string>(),
                    It.Is<string>(s => s.Contains("Order Managing stock")),
                    It.IsAny<string>()), Times.Once);
                break;

            case nameof(InvalidOperationException):
                _plasmaLogger.Verify(p => p.WriteLog(
                    It.IsAny<string>(),
                    It.IsAny<LogCodes>(),
                    It.IsAny<string>(),
                    It.IsAny<string>(),
                    It.IsAny<string>()), Times.Never); // No logging for InvalidOperation
                break;

            case nameof(Exception):
                _plasmaLogger.Verify(p => p.WriteLog(
                    It.IsAny<string>(),
                    LogCodes.Error,
                    It.IsAny<string>(),
                    It.Is<string>(s => s.Contains("Generic error creating reservationSQL")),
                    It.IsAny<string>()), Times.Once);
                break;
        }
    }

    _reservationRepository.Verify(r => r.AddReservation(It.IsAny<ReservationData>()), Times.Once);
}
