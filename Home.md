[Fact]
public async Task CompleteBooking_SetsStatusAndProcessesSuccessfully()
{
    // Arrange
    var booking = new OrderDocument { Id = "1" };

    mockOrdersRepository.Setup(r => r.UpdateAsync(booking)).Returns(Task.CompletedTask);
    mockMapper.Setup(m => m.Map<PartnerOrderModel>(booking)).Returns(new PartnerOrderModel());

    mockOmegaServiceCommunicator
        .Setup(x => x.SendOrderPatchToOmegaAPI(It.IsAny<PartnerOrderModel>(), false, true))
        .Returns(Task.CompletedTask);

    var sut = GetSut();

    // Act
    var result = await sut.CompleteBooking(booking);

    // Assert
    result.Should().BeTrue();
    booking.OrderStatus.Should().Be(OrderStatus.DeliveryDateConfirmed.Code);
}

[Fact]
public async Task CompleteBooking_WithNullBooking_ThrowsArgumentNullException()
{
    // Arrange
    var sut = GetSut();

    // Act
    Func<Task> act = async () => await sut.CompleteBooking(null);

    // Assert
    await act.Should().ThrowAsync<ArgumentNullException>()
        .WithParameterName("bookingCosmos");
}
