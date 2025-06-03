[Theory]
[InlineData(null)]
[InlineData(typeof(Exception))]
public async Task GetReservationAsync_ShouldReturnReservationOrThrow(Type getReservationException)
{
    // Arrange
    int campaignId = 1;
    int reservationId = 123;
    var expectedReservation = new Ald.Omega.Dispatcher.Domain.Views.ReservationModel();

    if (getReservationException is null)
    {
        _reservationQueries
            .Setup(q => q.GetReservationById(campaignId, reservationId))
            .ReturnsAsync(expectedReservation);
    }
    else
    {
        _reservationQueries
            .Setup(q => q.GetReservationById(campaignId, reservationId))
            .ThrowsAsync(new Exception("Generic error getting single reservation"));
    }

    var service = CreateService();

    // Act & Assert
    if (getReservationException is null)
    {
        var result = await service.GetReservationAsync(reservationId, campaignId);
        result.Should().BeSameAs(expectedReservation);

        _reservationQueries.Verify(q => q.GetReservationById(campaignId, reservationId), Times.Once);
    }
    else
    {
        var exception = await Record.ExceptionAsync(() => service.GetReservationAsync(reservationId, campaignId));

        exception.Should().NotBeNull();
        exception.Should().BeOfType(getReservationException);

        _plasmaLogger.Verify(p => p.WriteLog(
            It.IsAny<string>(),
            LogCodes.Error,
            It.IsAny<string>(),
            It.Is<string>(s => s.Contains("Generic error getting single reservation")),
            It.IsAny<string>()), Times.Once);
    }
}
