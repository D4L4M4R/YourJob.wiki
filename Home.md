[Theory]
[InlineData("CancelError")]
[InlineData("PublishingError")]
[InlineData("SoldWithError")]
public async Task RetryOperations_WithValidCampaignStatus_ShouldReturnOkOrNoContent(string campaignStatus)
{
    // Arrange
    campaignService.Setup(x => x.GetCampaignsErrored(It.IsAny<CampaignsErroredQueryCommand>()))
        .ReturnsAsync(new PagedResult<Campaign> { Results = new List<Campaign>() });

    var result = await campaignsController.Object.RetryOperations("ES", campaignStatus, null, null);

    // Assert
    result.Should().BeOfType<NoContentResult>().Or.BeOfType<OkObjectResult>();
}


[Theory]
[InlineData("InvalidStatus")]
[InlineData("SomethingElse")]
public async Task RetryOperations_WithInvalidCampaignStatus_ShouldThrowValidationException(string campaignStatus)
{
    // Act
    Func<Task> act = async () => await campaignsController.Object.RetryOperations("ES", campaignStatus, null, null);

    // Assert
    await act.Should().ThrowAsync<ValidationException>();
}
