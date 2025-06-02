[Fact]
public void ValidateAllowPost_ShouldReturnErrors_WhenValidationFails()
{
    // Arrange
    var command = new CreateReservationCommand();
    var validationResult = new FluentValidation.Results.ValidationResult(new[]
    {
        new FluentValidation.Results.ValidationFailure("Quantity", "Must be greater than 0")
    });

    _validator.Setup(v => v.Validate(command)).Returns(validationResult);
    var service = CreateService();

    // Act
    var result = service.ValidateAllowPost(command);

    // Assert
    Assert.Contains("Quantity", result.Keys);
    Assert.Single(result["Quantity"]);
}
