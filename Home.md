[Theory]
[InlineData(null)]
[InlineData(typeof(ReservationNotFoundException))]
[InlineData(typeof(InvalidOperationException))]
[InlineData(typeof(ArgumentException))]
[InlineData(typeof(Exception))]
public async Task ExtendsReservationAsync_ShouldExtendOrThrow(Type exceptionType)
{
    // Arrange
    int reservationId = 1;
    var untilUtc = DateTime.UtcNow.AddDays(2);
    var campaign = GetSimplyCampaignSQL();

    if (exceptionType is null)
    {
        _reservationRepository
            .Setup(r => r.ExtendsReservation(campaign.Id, reservationId, untilUtc));
    }
    else
    {
        Exception ex = exceptionType.Name switch
        {
            nameof(ReservationNotFoundException) => new ReservationNotFoundException(0, 0),
            nameof(InvalidOperationException) => new InvalidOperationException("Invalid operation"),
            nameof(ArgumentException) => new ArgumentException("Invalid date"),
            _ => new Exception("Generic error")
        };

        _reservationRepository
            .Setup(r => r.ExtendsReservation(campaign.Id, reservationId, untilUtc))
            .Throws(ex);
    }

    _reservationNotificationManager
        .Setup(m => m.SendMessageToServiceBus(
            Actions.MessageTypes.ReservationExtended,
            reservationId,
            campaign.OmegaId,
            campaign.CampaignCountryId,
            campaign.OwnerSubscription,
            campaign.OwnerCountryCode))
        .ReturnsAsync(new Ald.Omega.Dispatcher.ServiceBus.ServiceBusBase.Response());

    var service = CreateService();

    // Act & Assert
    if (exceptionType is null)
    {
        await service.ExtendsReservationAsync(reservationId, untilUtc, campaign);

        _reservationRepository.Verify(r => r.ExtendsReservation(campaign.Id, reservationId, untilUtc), Times.Once);
        _reservationNotificationManager.Verify(m => m.SendMessageToServiceBus(
            Actions.MessageTypes.ReservationExtended,
            reservationId,
            campaign.OmegaId,
            campaign.CampaignCountryId,
            campaign.OwnerSubscription,
            campaign.OwnerCountryCode), Times.Once);
    }
    else
    {
        var ex = await Record.ExceptionAsync(() => service.ExtendsReservationAsync(reservationId, untilUtc, campaign));

        ex.Should().NotBeNull();
        ex.Should().BeOfType(exceptionType);

        switch (exceptionType.Name)
        {
            case nameof(ReservationNotFoundException):
            case nameof(InvalidOperationException):
            case nameof(ArgumentException):
                _plasmaLogger.Verify(p => p.WriteLog(
                    It.IsAny<string>(),
                    It.IsAny<LogCodes>(),
                    It.IsAny<string>(),
                    It.IsAny<string>(),
                    It.IsAny<string>()), Times.Never);
                break;

            default:
                _plasmaLogger.Verify(p => p.WriteLog(
                    It.IsAny<string>(),
                    LogCodes.Error,
                    It.IsAny<string>(),
                    It.Is<string>(s => s.Contains("ExtendsReservation")),
                    It.IsAny<string>()), Times.Once);
                break;
        }
    }
}
