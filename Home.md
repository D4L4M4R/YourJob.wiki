Pero si el test que tú me has pasado era así:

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


Sin embargo este sí que funciona:

        [Theory]
        [InlineData("CancelError")]
        [InlineData("PublishingError")]
        [InlineData("SoldWithError")]
        public async Task RetryOperations_WithValidCampaignStatus_ShouldReturnOkOrNoContent(string campaignStatus)
        {
            // Arrange
            campaignService.Setup(x => x.GetCampaignsErrored(It.IsAny<CampaignsErroredQueryCommand>()))
                .ReturnsAsync(new PagedResult<CampaignErroredData> { Results = new List<CampaignErroredData>() });

            var result = await campaignsController.Object.RetryOperations("ES", campaignStatus, null, null);

            // Assert
            (result is OkObjectResult || result is NoContentResult).Should().BeTrue("The result should be OK or NoContent");
        }