[Fact]
public async Task ModifyBooking_UpdatesAndSendsSuccessfully()
{
    // Arrange
    var booking = new OrderDocument { Id = "1" };
    var sb = new StringBuilder();

    mockOrdersRepository.Setup(r => r.UpdateList(It.IsAny<List<OrderDocument>>(), It.IsAny<StringBuilder>()))
                        .Callback<List<OrderDocument>, StringBuilder>((_, outputSb) => outputSb.Clear())
                        .Returns(Task.CompletedTask);

    mockMapper.Setup(m => m.Map<PartnerOrderModel>(booking)).Returns(new PartnerOrderModel());

    mockOmegaServiceCommunicator
        .Setup(x => x.SendOrderPatchToOmegaAPI(It.IsAny<PartnerOrderModel>(), null, null, true))
        .Returns(Task.CompletedTask);

    var sut = GetSut();

    // Act
    var result = await sut.ModifyBooking(booking);

    // Assert
    result.Should().BeTrue();
}


[Fact]
public async Task ModifyBooking_WhenUpdateListFails_LogsAndThrows()
{
    // Arrange
    var booking = new OrderDocument { Id = "1" };
    var exception = new Exception("update failed");

    mockOrdersRepository.Setup(r => r.UpdateList(It.IsAny<List<OrderDocument>>(), It.IsAny<StringBuilder>()))
                        .ThrowsAsync(exception);

    var sut = GetSut();

    // Act
    Func<Task> act = async () => await sut.ModifyBooking(booking);

    // Assert
    await act.Should().ThrowAsync<Exception>().WithMessage("update failed");

    mockLogger.Verify(x => x.WriteLog(
        "ModifyBooking",
        LogCodes.Error,
        It.Is<string>(msg => msg.Contains("Error modifying order")),
        It.Is<string>(msg => msg.Contains("update failed"))
    ), Times.Once);
}

[Fact]
public async Task ModifyBooking_WhenUpdateListReturnsError_ReturnsFalse()
{
    // Arrange
    var booking = new OrderDocument { Id = "1" };

    mockOrdersRepository.Setup(r => r.UpdateList(It.IsAny<List<OrderDocument>>(), It.IsAny<StringBuilder>()))
                        .Callback<List<OrderDocument>, StringBuilder>((_, sb) => sb.Append("error"))
                        .Returns(Task.CompletedTask);

    var sut = GetSut();

    // Act
    var result = await sut.ModifyBooking(booking);

    // Assert
    result.Should().BeFalse();
}

[Fact]
public async Task ModifyBooking_WhenSendOrderPatchTimesOut_LogsAndThrows()
{
    // Arrange
    var booking = new OrderDocument { Id = "1" };

    mockOrdersRepository.Setup(r => r.UpdateList(It.IsAny<List<OrderDocument>>(), It.IsAny<StringBuilder>()))
                        .Callback<List<OrderDocument>, StringBuilder>((_, sb) => sb.Clear())
                        .Returns(Task.CompletedTask);

    mockMapper.Setup(m => m.Map<PartnerOrderModel>(booking)).Returns(new PartnerOrderModel());

    mockOmegaServiceCommunicator
        .Setup(x => x.SendOrderPatchToOmegaAPI(It.IsAny<PartnerOrderModel>(), null, null, true))
        .ThrowsAsync(new TaskCanceledException("timeout"));

    var sut = GetSut();

    // Act
    Func<Task> act = async () => await sut.ModifyBooking(booking);

    // Assert
    await act.Should().ThrowAsync<TaskCanceledException>();

    mockLogger.Verify(x => x.WriteLog(
        "CreateOrder",
        LogCodes.Error,
        It.Is<string>(msg => msg.Contains("Timeout")),
        It.Is<string>(msg => msg.Contains("timeout"))
    ), Times.Once);
}

[Fact]
public async Task ModifyBooking_WhenSendOrderPatchFailsWithArgumentException_LogsAndReturnsFalse()
{
    // Arrange
    var booking = new OrderDocument { Id = "1" };

    mockOrdersRepository.Setup(r => r.UpdateList(It.IsAny<List<OrderDocument>>(), It.IsAny<StringBuilder>()))
                        .Callback<List<OrderDocument>, StringBuilder>((_, sb) => sb.Clear())
                        .Returns(Task.CompletedTask);

    mockMapper.Setup(m => m.Map<PartnerOrderModel>(booking)).Returns(new PartnerOrderModel());

    mockOmegaServiceCommunicator
        .Setup(x => x.SendOrderPatchToOmegaAPI(It.IsAny<PartnerOrderModel>(), null, null, true))
        .ThrowsAsync(new ArgumentException("bad arg"));

    var sut = GetSut();

    // Act
    var result = await sut.ModifyBooking(booking);

    // Assert
    result.Should().BeFalse();

    mockLogger.Verify(x => x.WriteLog(
        "CreateOrder",
        LogCodes.Error,
        It.Is<string>(msg => msg.Contains("Argument exception")),
        It.Is<string>(msg => msg.Contains("bad arg"))
    ), Times.Once);
}

[Fact]
public async Task ModifyBooking_WhenSendOrderPatchFailsWithException_LogsAndReturnsFalse()
{
    // Arrange
    var booking = new OrderDocument { Id = "1" };

    mockOrdersRepository.Setup(r => r.UpdateList(It.IsAny<List<OrderDocument>>(), It.IsAny<StringBuilder>()))
                        .Callback<List<OrderDocument>, StringBuilder>((_, sb) => sb.Clear())
                        .Returns(Task.CompletedTask);

    mockMapper.Setup(m => m.Map<PartnerOrderModel>(booking)).Returns(new PartnerOrderModel());

    mockOmegaServiceCommunicator
        .Setup(x => x.SendOrderPatchToOmegaAPI(It.IsAny<PartnerOrderModel>(), null, null, true))
        .ThrowsAsync(new Exception("omega down"));

    var sut = GetSut();

    // Act
    var result = await sut.ModifyBooking(booking);

    // Assert
    result.Should().BeFalse();

    mockLogger.Verify(x => x.WriteLog(
        "CreateOrder",
        LogCodes.Error,
        It.Is<string>(msg => msg.Contains("Error sending order")),
        It.Is<string>(msg => msg.Contains("omega down"))
    ), Times.Once);
}
