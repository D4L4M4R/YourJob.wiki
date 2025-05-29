[Fact]
public async Task ValidatePutImages_WithValidationErrors_ShouldReturnErrorDictionary()
{
    // Arrange
    var command = new Fixture().Create<ImageUpdateCommand>();
    var validationFailures = new List<ValidationFailure> {
        new ValidationFailure("field", "error") { ErrorCode = "ERR01" }
    };

    _imagesUpdateValidator.Setup(v => v.ValidateAsync(command, default)).ReturnsAsync(new ValidationResult(validationFailures));

    // Act
    var result = await _campaignImagesService.Object.ValidatePutImages(command);

    // Assert
    result.Should().ContainKey("ERR01");
    result["ERR01"].Should().Contain("error");
}

