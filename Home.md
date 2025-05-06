[Fact]
public async Task PatchBooking_UpdatesAndProcessesSuccessfully()
{
    // Arrange
    var booking = new OrderDocument { Id = "1", OrderStatus = "Pending" };

    mockOrdersRepository.Setup(r => r.UpdateAsync(booking)).Returns(Task.CompletedTask);
    mockMapper.Setup(m => m.Map<PartnerOrderModel>(booking)).Returns(new PartnerOrderModel());

    mockOmegaServiceCommunicator
        .Setup(x => x.SendOrderPatchToOmegaAPI(It.IsAny<PartnerOrderModel>(), true, false))
        .Returns(Task.CompletedTask);

    var sut = GetSut();

    // Act
    var result = await sut.PatchBooking(booking);

    // Assert
    result.Should().BeTrue();
}

[Fact]
public async Task PatchBooking_WhenUpdateBookingFails_LogsAndThrows()
{
    // Arrange
    var booking = new OrderDocument { Id = "1" };
    var exception = new Exception("update failed");

    mockOrdersRepository.Setup(r => r.UpdateAsync(booking)).ThrowsAsync(exception);

    var sut = GetSut();

    // Act
    Func<Task> act = async () => await sut.PatchBooking(booking);

    // Assert
    await act.Should().ThrowAsync<Exception>().WithMessage("update failed");

    mockLogger.Verify(x => x.WriteLog(
        "PatchBooking",
        LogCodes.Error,
        It.Is<string>(msg => msg.Contains("Error updating order")),
        It.Is<string>(msg => msg.Contains("update failed"))
    ), Times.Once);
}

[Fact]
public async Task PatchBooking_WhenSendOrderPatchTimesOut_LogsAndThrows()
{
    // Arrange
    var booking = new OrderDocument { Id = "1" };

    mockOrdersRepository.Setup(r => r.UpdateAsync(booking)).Returns(Task.CompletedTask);
    mockMapper.Setup(m => m.Map<PartnerOrderModel>(booking)).Returns(new PartnerOrderModel());

    mockOmegaServiceCommunicator
        .Setup(x => x.SendOrderPatchToOmegaAPI(It.IsAny<PartnerOrderModel>(), true, false))
        .ThrowsAsync(new TaskCanceledException("timeout"));

    var sut = GetSut();

    // Act
    Func<Task> act = async () => await sut.PatchBooking(booking);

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
public async Task PatchBooking_WhenSendOrderPatchFailsWithArgumentException_LogsAndReturnsFalse()
{
    // Arrange
    var booking = new OrderDocument { Id = "1" };

    mockOrdersRepository.Setup(r => r.UpdateAsync(booking)).Returns(Task.CompletedTask);
    mockMapper.Setup(m => m.Map<PartnerOrderModel>(booking)).Returns(new PartnerOrderModel());

    mockOmegaServiceCommunicator
        .Setup(x => x.SendOrderPatchToOmegaAPI(It.IsAny<PartnerOrderModel>(), true, false))
        .ThrowsAsync(new ArgumentException("bad arg"));

    var sut = GetSut();

    // Act
    var result = await sut.PatchBooking(booking);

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
public async Task PatchBooking_WhenSendOrderPatchFailsWithGeneralException_LogsAndReturnsFalse()
{
    // Arrange
    var booking = new OrderDocument { Id = "1" };

    mockOrdersRepository.Setup(r => r.UpdateAsync(booking)).Returns(Task.CompletedTask);
    mockMapper.Setup(m => m.Map<PartnerOrderModel>(booking)).Returns(new PartnerOrderModel());

    mockOmegaServiceCommunicator
        .Setup(x => x.SendOrderPatchToOmegaAPI(It.IsAny<PartnerOrderModel>(), true, false))
        .ThrowsAsync(new Exception("omega down"));

    var sut = GetSut();

    // Act
    var result = await sut.PatchBooking(booking);

    // Assert
    result.Should().BeFalse();

    mockLogger.Verify(x => x.WriteLog(
        "SendOrderPatchToOmegaAPI",
        LogCodes.Error,
        It.Is<string>(msg => msg.Contains("Error sending order")),
        It.Is<string>(msg => msg.Contains("omega down"))
    ), Times.Once);
}
