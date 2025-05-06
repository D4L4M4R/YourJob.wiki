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
