[Theory]
[InlineData(null)]
[InlineData(typeof(InitialStockException))]
[InlineData(typeof(OutOfStockException))]
[InlineData(typeof(ReservationNotFoundException))]
[InlineData(typeof(InvalidOperationException))]
[InlineData(typeof(Exception))]
public async Task CancelReservationAsync_ShouldSendMessage_WhenSuccess(Type cancelReservationException)
{
    // Arrange
    Exception exceptionInstance;
    int reservationId = 1;
    var simplyCampaignSQL = GetSimplyCampaignSQL();
    var campaign = GetCampaignSQL();
    var reservation = new Ald.Omega.Dispatcher.Domain.Reservation(campaign, 1, DateTime.UtcNow.AddDays(6), "clientId");
    var operationIds = new Dictionary<string, List<int>> { { "op", new List<int> { 1 } } };

    if (cancelReservationException is null)
    {
        _reservationRepository.Setup(r => r.CancelReservation(reservationId, simplyCampaignSQL.Id))
            .Returns((reservation, operationIds));
    }
    else
    {
        switch (cancelReservationException.Name)
        {
            case nameof(InitialStockException):
                exceptionInstance = new InitialStockException("initial stock");
                break;

            case nameof(OutOfStockException):
                exceptionInstance = new OutOfStockException("out of stock");
                break;

            case nameof(ReservationNotFoundException):
                exceptionInstance = new ReservationNotFoundException(0, 0);
                break;

            case nameof(InvalidOperationException):
                exceptionInstance = new InvalidOperationException("Invalid operation");
                break;

            default:
                exceptionInstance = new Exception("Generic exception");
                break;
        }

        _reservationRepository.Setup(r => r.CancelReservation(reservationId, simplyCampaignSQL.Id))
            .Throws(exceptionInstance);
    }

    _reservationNotificationManager
        .Setup(m => m.SendMessageToServiceBus(
            Actions.MessageTypes.ReservationCanceled,
            reservationId,
            simplyCampaignSQL.OmegaId,
            simplyCampaignSQL.CampaignCountryId,
            simplyCampaignSQL.OwnerSubscription,
            simplyCampaignSQL.CountryCountryCode))
        .Returns(Task.CompletedTask);

    var service = CreateService();

    // Act & Assert
    if (cancelReservationException is null)
    {
        var result = await service.CancelReservationAsync(reservationId, simplyCampaignSQL);

        result.Should().BeEquivalentTo(operationIds);

        _reservationRepository.Verify(r => r.CancelReservation(reservationId, simplyCampaignSQL.Id), Times.Once);
        _reservationNotificationManager.Verify(m => m.SendMessageToServiceBus(
            Actions.MessageTypes.ReservationCanceled,
            reservationId,
            simplyCampaignSQL.OmegaId,
            simplyCampaignSQL.CampaignCountryId,
            simplyCampaignSQL.OwnerSubscription,
            simplyCampaignSQL.CountryCountryCode), Times.Once);
    }
    else
    {
        var exception = await Record.ExceptionAsync(() => service.CancelReservationAsync(reservationId, simplyCampaignSQL));

        exception.Should().NotBeNull();
        exception.Should().BeOfType(cancelReservationException);

        switch (cancelReservationException.Name)
        {
            case nameof(ReservationNotFoundException):
            case nameof(InvalidOperationException):
                _plasmaLogger.Verify(p => p.WriteLog(
                     It.IsAny<string>(),
                     It.IsAny<LogCodes>(),
                     It.IsAny<string>(),
                     It.IsAny<string>(),
                     It.IsAny<string>()), Times.Never);
                break;

            case nameof(InitialStockException):
            case nameof(OutOfStockException):
                _plasmaLogger.Verify(p => p.WriteLog(
                    reservationId.ToString(),
                    LogCodes.Warning,
                    It.IsAny<string>(),
                    It.Is<string>(s => s.Contains("Order Managing stock")),
                    It.IsAny<string>()), Times.Once);
                break;

            default:
                _plasmaLogger.Verify(p => p.WriteLog(
                    reservationId.ToString(),
                    LogCodes.Error,
                    It.IsAny<string>(),
                    It.Is<string>(s => s.Contains("Generic error cancelling reservation")),
                    It.IsAny<string>()), Times.Once);
                break;
        }
    }
}
