[Fact]
public async Task ConfirmReservationAsync_ShouldSendMessage_WhenSuccess()
{
    // Arrange
    int reservationId = 1;
    var campaign = new SimplyCampaignSQL
    {
        Id = 2,
        OmegaId = "OMEGA1",
        CampaignCountryId = "ES",
        OwnerSubscription = "SUBS",
        CountryCountryCode = "ES"
    };

    var reservation = new Reservation
    {
        Id = reservationId,
        Campaign = new Domain.Entities.Campaign { Id = campaign.Id }
    };

    _reservationRepository.Setup(r => r.ConfirmReservation(reservationId, campaign.Id)).Returns(reservation);

    _reservationNotificationManager.Setup(m => m.SendMessageToServiceBus(
        Actions.MessageTypes.ReservationConfirmed,
        reservationId,
        campaign.OmegaId,
        campaign.CampaignCountryId,
        campaign.OwnerSubscription,
        campaign.CountryCountryCode))
        .Returns(Task.FromResult((true, string.Empty)));

    var service = CreateService();

    // Act & Assert
    await service.ConfirmReservationAsync(reservationId, campaign);

    _reservationRepository.Verify(r => r.ConfirmReservation(reservationId, campaign.Id), Times.Once);
    _reservationNotificationManager.Verify(m => m.SendMessageToServiceBus(
        Actions.MessageTypes.ReservationConfirmed,
        reservationId,
        campaign.OmegaId,
        campaign.CampaignCountryId,
        campaign.OwnerSubscription,
        campaign.CountryCountryCode), Times.Once);
}
