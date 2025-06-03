 [Theory]
 [InlineData(null)]
 [InlineData(typeof(ReservationNotFoundException))]
 [InlineData(typeof(InvalidOperationException))]
 [InlineData(typeof(Exception))]
 public async Task ConfirmReservationAsync_ShouldSendMessage_WhenSuccess(Type confirmReservationException)
 {
     // Arrange
     Exception exceptionInstance;
     int reservationId = 1;
     var simplyCampaignSQL = GetSimplyCampaignSQL();
     var campaign = GetCampaignSQL();
     var reservation = new Ald.Omega.Dispatcher.Domain.Reservation(campaign, 1, DateTime.UtcNow.AddDays(6), "clientId");

     if (confirmReservationException is null)
     {
         _reservationRepository.Setup(r => r.ConfirmReservation(reservationId, simplyCampaignSQL.Id))
             .Returns(reservation);
     }
     else
     {
         switch (confirmReservationException.Name)
         {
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

         _reservationRepository.Setup(r => r.ConfirmReservation(reservationId, simplyCampaignSQL.Id))
             .Throws(exceptionInstance);
     }

     _reservationNotificationManager
         .Setup(m => m.SendMessageToServiceBus(
             Actions.MessageTypes.ReservationCreated,
             reservation.Id,
             campaign.OmegaId,
             campaign.CampaignCountryId,
             It.IsAny<string>(),
             It.IsAny<string>()))
         .ReturnsAsync(new Ald.Omega.Dispatcher.ServiceBus.ServiceBusBase.Response());

     var service = CreateService();

     // Act & Assert
     if (confirmReservationException is null)
     {
         await service.ConfirmReservationAsync(reservationId, simplyCampaignSQL);

         _reservationRepository.Verify(r => r.ConfirmReservation(reservationId, simplyCampaignSQL.Id), Times.Once);
         _reservationNotificationManager.Verify(m => m.SendMessageToServiceBus(
             Actions.MessageTypes.ReservationConfirmed,
             reservationId,
             simplyCampaignSQL.OmegaId,
             simplyCampaignSQL.CampaignCountryId,
             simplyCampaignSQL.OwnerSubscription,
             simplyCampaignSQL.CountryCountryCode), Times.Once);
     }
     else
     {
         var exception = await Record.ExceptionAsync(() => service.ConfirmReservationAsync(reservationId, simplyCampaignSQL));

         exception.Should().NotBeNull();
         exception.Should().BeOfType(confirmReservationException);

         switch (confirmReservationException.Name)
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

             default:
                 _plasmaLogger.Verify(p => p.WriteLog(
                     It.IsAny<string>(),
                     LogCodes.Error,
                     It.IsAny<string>(),
                     It.IsAny<string>(),
                     It.IsAny<string>()), Times.Once);
                 break;
         }
     }
 }