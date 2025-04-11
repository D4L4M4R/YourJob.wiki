[Theory]
[InlineData("InvalidStatus")]
[InlineData("RandomStuff")]
public async Task RetryOperations_WithInvalidCampaignStatus_ShouldThrowValidationException(string campaignStatus)
{
    // Arrange: simulas que el servicio lanza una ValidationException cuando se usa un status inválido
    campaignService.Setup(x => x.GetCampaignsErrored(It.IsAny<CampaignsErroredQueryCommand>()))
                   .Throws(new ValidationException("CampaignStatus not valid"));

    // Act
    Func<Task> act = async () => await campaignsController.Object.RetryOperations("ES", campaignStatus, null, null);

    // Assert
    await act.Should().ThrowAsync<ValidationException>()
        .WithMessage("CampaignStatus not valid");
}
