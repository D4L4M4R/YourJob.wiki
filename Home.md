[Fact]
public async Task CreateOrder_Booking_WhenCampaignIsNull_ThrowsOmegaValidationException()
{
    // Arrange
    var command = OrderFactory.GetValidBookingCommand("ALDFLEX");

    mockCampaignRepository
        .Setup(x => x.GetCampaignById(command.CampaignId, command.MarketplaceId, command.CountrySource))
        .Returns((CampaignDocument)null);

    var sut = GetSut();

    // Act
    Func<Task> act = async () => await sut.CreateOrder(command);

    // Assert
    await act.Should().ThrowAsync<OmegaValidationException>()
        .WithMessage("*Campaign not found*");
}
