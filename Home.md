[Fact]
public async Task CreateOrder_WhenPartnerIsNull_ThrowsInvalidOperationException()
{
    // Arrange
    var command = OrderFactory.GetValidOrderCommand("ALDFLEX");
    var campaign = OrderFactory.GetCampaignOrder();

    mockCampaignRepository.Setup(x => x.GetCampaignById(command.CampaignId, command.MarketplaceId, command.CountrySource)).Returns(campaign);
    mockValidatorOrder.Setup(x => x.Validate(command)).Returns(new ValidationResult());
    mockPartnerService.Setup(x => x.GetPartnerByCode(command.MarketplaceId)).Returns((PartnerDocument)null);

    var sut = GetSut();

    // Act
    Func<Task> act = async () => await sut.CreateOrder(command);

    // Assert
    await act.Should().ThrowAsync<InvalidOperationException>()
        .WithMessage($"Partner {command.MarketplaceId} doesn't exist");
}
