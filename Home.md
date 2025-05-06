[Fact]
public async Task DeleteBooking_ChangesStatusAndProcessesSuccessfully()
{
    // Arrange
    var booking = new OrderDocument { Id = "1", OrderStatus = "Initial" };

    mockOrdersRepository.Setup(r => r.UpdateAsync(booking)).Returns(Task.CompletedTask);
    mockMapper.Setup(m => m.Map<PartnerOrderModel>(booking)).Returns(new PartnerOrderModel());

    mockOmegaServiceCommunicator
        .Setup(x => x.SendOrderPatchToOmegaAPI(It.IsAny<PartnerOrderModel>(), false, true))
        .Returns(Task.CompletedTask);

    var sut = GetSut();

    // Act
    var result = await sut.DeleteBooking(booking);

    // Assert
    result.Should().BeTrue();
    booking.OrderStatus.Should().Be(OrderStatus.RejectedbyCustomer.ToString());
}

[Fact]
public async Task DeleteBooking_WhenUpdateBookingFails_LogsAndThrows()
{
    // Arrange
    var booking = new OrderDocument { Id = "1" };
    var exception = new Exception("update failed");

    mockOrdersRepository.Setup(r => r.UpdateAsync(booking)).ThrowsAsync(exception);

    var sut = GetSut();

    // Act
    Func<Task> act = async () => await sut.DeleteBooking(booking);

    // Assert
    await act.Should().ThrowAsync<Exception>().WithMessage("update failed");

    mockLogger.Verify(x => x.WriteLog(
        "DeleteBooking",
        LogCodes.Error,
        It.Is<string>(msg => msg.Contains("Error deleting order")),
        It.Is<string>(msg => msg.Contains("update failed"))
    ), Times.Once);
}

[Fact]
public async Task DeleteBooking_WhenSendOrderPatchTimesOut_LogsAndThrows()
{
    // Arrange
    var booking = new OrderDocument { Id = "1" };

    mockOrdersRepository.Setup(r => r.UpdateAsync(booking)).Returns(Task.CompletedTask);
    mockMapper.Setup(m => m.Map<PartnerOrderModel>(booking)).Returns(new PartnerOrderModel());

    mockOmegaServiceCommunicator
        .Setup(x => x.SendOrderPatchToOmegaAPI(It.IsAny<PartnerOrderModel>(), false, true))
        .ThrowsAsync(new TaskCanceledException("timeout"));

    var sut = GetSut();

    // Act
    Func<Task> act = async () => await sut.DeleteBooking(booking);

    // Assert
    await act.Should().ThrowAsync<TaskCanceledException>();

    mockLogger.Verify(x => x.WriteLog(
        "SendOrderPatchToOmegaAPI",
        LogCodes.Error,
        It.Is<string>(msg => msg.Contains("Timeout")),
        It.Is<string>(msg => msg.Contains("timeout"))
    ), Times.Once);
}

[Fact]
public async Task DeleteBooking_WhenSendOrderPatchFailsWithArgumentException_LogsAndReturnsFalse()
{
    // Arrange
    var booking = new OrderDocument { Id = "1" };

    mockOrdersRepository.Setup(r => r.UpdateAsync(booking)).Returns(Task.CompletedTask);
    mockMapper.Setup(m => m.Map<PartnerOrderModel>(booking)).Returns(new PartnerOrderModel());

    mockOmegaServiceCommunicator
        .Setup(x => x.SendOrderPatchToOmegaAPI(It.IsAny<PartnerOrderModel>(), false, true))
        .ThrowsAsync(new ArgumentException("bad arg"));

    var sut = GetSut();

    // Act
    var result = await sut.DeleteBooking(booking);

    // Assert
    result.Should().BeFalse();

    mockLogger.Verify(x => x.WriteLog(
        "SendOrderPatchToOmegaAPI",
        LogCodes.Error,
        It.Is<string>(msg => msg.Contains("Argument exception")),
        It.Is<string>(msg => msg.Contains("bad arg"))
    ), Times.Once);
}

[Fact]
public async Task DeleteBooking_WhenSendOrderPatchFailsWithGeneralException_LogsAndReturnsFalse()
{
    // Arrange
    var booking = new OrderDocument { Id = "1" };

    mockOrdersRepository.Setup(r => r.UpdateAsync(booking)).Returns(Task.CompletedTask);
    mockMapper.Setup(m => m.Map<PartnerOrderModel>(booking)).Returns(new PartnerOrderModel());

    mockOmegaServiceCommunicator
        .Setup(x => x.SendOrderPatchToOmegaAPI(It.IsAny<PartnerOrderModel>(), false, true))
        .ThrowsAsync(new Exception("omega down"));

    var sut = GetSut();

    // Act
    var result = await sut.DeleteBooking(booking);

    // Assert
    result.Should().BeFalse();

    mockLogger.Verify(x => x.WriteLog(
        "SendOrderPatchToOmegaAPI",
        LogCodes.Error,
        It.Is<string>(msg => msg.Contains("Error sending order")),
        It.Is<string>(msg => msg.Contains("omega down"))
    ), Times.Once);
}
