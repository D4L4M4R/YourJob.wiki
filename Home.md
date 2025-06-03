internal protected virtual void

        [Theory]
        [MemberData(nameof(GetManageCancelCampaignTestData))]
        public void ManageCancelCampaign_ShouldSetCorrectPublicationStatusAndDate(CampaignMarketplaceStatus currentStatus, string errorDetail, string expectedPublicationStatus, bool shouldSetCancelDate)
        {
            // Arrange
            var delegation = new CampaignGroupFeeds.CountryDelegationFeed();

            // Act
            var method = typeof(ProcessFeedOtherCampaignOperations)
                .GetMethod("ManageCancelCampaign", BindingFlags.NonPublic | BindingFlags.Instance);

            method.Invoke(_processFeedStockCampaign.Object, [errorDetail, delegation, currentStatus]);

            // Assert
            delegation.PublicationStatus.Should().Be(expectedPublicationStatus);

            if (shouldSetCancelDate)
                delegation.CancelPublicationDate.Should().NotBeNull();
            else
                delegation.CancelPublicationDate.Should().BeNull();
        }