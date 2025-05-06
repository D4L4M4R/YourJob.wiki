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
