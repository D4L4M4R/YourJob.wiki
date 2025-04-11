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