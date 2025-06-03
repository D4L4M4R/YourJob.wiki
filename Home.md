[Theory]
[InlineData(null)]
[InlineData(typeof(Exception))]
public async Task GetReservationsByCampaignIdAsync_ShouldReturnReservationsOrThrow(Type exceptionType)
{
    // Arrange
    int campaignId = 1;
    var expectedReservations = new List<Reservation> { new Reservation(null, 1, DateTime.UtcNow.AddDays(1), "clientId") };

    if (exceptionType is null)
    {
        _reservationRepository
            .Setup(r => r.GetReservationsByCampaignIdAsync(campaignId))
            .ReturnsAsync(expectedReservations);
    }
    else
    {
        _reservationRepository
            .Setup(r => r.GetReservationsByCampaignIdAsync(campaignId))
            .ThrowsAsync(new Exception("Generic error getting reservations"));
    }

    var service = CreateService();

    // Act & Assert
    if (exceptionType is null)
    {
        var result = await service.GetReservationsByCampaignIdAsync(campaignId);

        result.Should().BeEquivalentTo(expectedReservations);

        _reservationRepository.Verify(r => r.GetReservationsByCampaignIdAsync(campaignId), Times.Once);
    }
    else
    {
        var exception = await Record.ExceptionAsync(() => service.GetReservationsByCampaignIdAsync(campaignId));

        exception.Should().NotBeNull();
        exception.Should().BeOfType<Exception>();
        exception.Message.Should().Contain("Generic error getting reservations");

        _plasmaLogger.Verify(p => p.WriteLog(
            It.IsAny<string>(),
            LogCodes.Error,
            It.IsAny<string>(),
            It.Is<string>(s => s.Contains("Generic error getting reservations")),
            It.IsAny<string>()), Times.Once);
    }
}
