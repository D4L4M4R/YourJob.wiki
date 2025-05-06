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
