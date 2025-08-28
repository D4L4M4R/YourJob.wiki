Y por qué en este test:

        [Fact]
        public async Task SendListing_WhenListingIdExists_ShouldReturnNeedsModificationTrue_AndSkipManageImagesAndDoCreateCall()
        {
            // arrange
            var handler = new Mock<HttpMessageHandler>(MockBehavior.Loose);
            var client = CreateHttpClient(handler);

            var sut = new Mock<AutoscoutSubmitCampaign>(
                "https://api.example.com/customers/{0}/listings",
                new UrlSettings(),
                client,
                new AutoscoutSettings(),
                TestHelper.GetMappingDictionary())
            { CallBase = true };

            var campaign = TestHelper.FillCampaign("myCampaign");

            var car = campaign.I18NItems.First().Car;
            car.CustomAttributes ??= [];
            car.CustomAttributes.Add(new CustomAttribute
            {
                Key = Constants.ListingId,
                Value = "ext1234"
            });

            sut.Setup(p => p.SendCampaign(It.IsAny<Campaign>())).ReturnsAsync(true);

            // act
            var resultSendCampaign = await sut.Object.SendCampaign(campaign);
            resultSendCampaign.Should().BeTrue();

            var resultSendListing = await sut.Object.SendListing(campaign, new AutoscoutListing());

            // assert
            resultSendListing.Should().BeTrue();

            sut.Verify(x => x.ManageImages(It.IsAny<string>(), It.IsAny<Car>(), It.IsAny<Campaign>()), Times.Never);
            sut.Verify(x => x.DoCreateCall(It.IsAny<Campaign>(), It.IsAny<AutoscoutListing>()), Times.Never);
        }

Me da este error?

Message: 
System.NullReferenceException : Object reference not set to an instance of an object.

  Stack Trace: 
AutoscoutSubmitCampaign.ManageImages(String id, Car car, Campaign campaignParam) line 411
AutoscoutSubmitCampaign.SendListing(Campaign campaign, AutoscoutListing requestObject) line 333
AutoscoutSubmitCampaignTests_L0.SendListing_WhenListingIdExists_ShouldReturnNeedsModificationTrue_AndSkipManageImagesAndDoCreateCall() line 184
--- End of stack trace from previous location ---

El problema es que cuando llama a ManageImages, campaignParam es nulo porque _campaign es nulo

¿por qué? cómo lo sobreescribo con mi variable campaign?