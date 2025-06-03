[Fact]
        public async Task Run_ShouldHandleCampaignGroupProcessing_AndParentPublishingStatus()
        {
            // Arrange
            var service = CreateService();
            var campaign = _fixture.Create<CampaignGroupSubmission.CampaignSubmission>();
            var parentDelegation = new CampaignGroupSubmission.CampaignParentSubmission.CampaignParentCountryDelegation
            {
                CountryDelegationId = 1,
                PublicationStatus = CampaignMarketplaceStatus.PublishingPendingToProcess.ToString()
            };
            var parent = new CampaignGroupSubmission.CampaignParentSubmission
            {
                SKU = "parentSKU",
                CampaignParentCountryDelegation = new List<CampaignGroupSubmission.CampaignParentSubmission.CampaignParentCountryDelegation> { parentDelegation }
            };
            var group = new CampaignGroupSubmission
            {
                SKU = "sku1",
                Campaigns = new List<CampaignGroupSubmission.CampaignSubmission> { campaign },
                CampaignParent = parent,
                CampaignGroupCountryDelegation = new List<CampaignGroupFeeds.CountryDelegationFeed>
                {
                    new CampaignGroupFeeds.CountryDelegationFeed { CountryDelegationId = 1, PublicationStatus = CampaignMarketplaceStatus.PublishingPendingToProcess.ToString() }
                }
            };

            var result = new SubmissionResult
            {
                SubmissionId = 1,
                CountryDelegationId = 1,
                Country = "ES",
                FeedSubmissionId = "feed1",
                FeedType = EnumFeedType.FeedSubmitCampaign.ToString(),
                MarketplaceResult = new MarketplaceResultCampaign
                {
                    Results = new List<MarketplaceResultLine> { }
                }
            };

            _groupRepo.Setup(g => g.GetCampaignGroupsBySubmission(It.IsAny<int>(), It.IsAny<int>()))
                      .Returns(new List<CampaignGroupSubmission> { group });

            // Act
            Func<Task> act = async () => await service.Run(result);

            // Assert
            await act.Should().NotThrowAsync();
        }