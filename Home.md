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
