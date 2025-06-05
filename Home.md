Este test:

        [Fact]
        public async Task SendCampaignBus_WhenSendSucceeds_ShouldSaveServiceBusMessage()
        {
            // Arrange
            var id = 1;
            var campaignCountryId = "ES";
            var ownerCode = "ES";
            var countryCode = "ES";
            var launchDate = DateTime.UtcNow;
            var dueDate = DateTime.UtcNow.AddDays(3);
            var omegaId = "OMEGA123";
            var groupSKU = "SKU123";
            var parentSKU = "PSKU123";
            var ownerSubscriptionFilter = "FILTER";
            var campaignGroupId = 1;
            var errorDetail = "errorDetail";
            var validationStatus = "OK";

            var campaignFeed = new CampaignGroupFeeds.CampaignFeed(omegaId, id, campaignCountryId,  ownerCode,  ownerSubscriptionFilter,  countryCode,  groupSKU,  campaignGroupId,  errorDetail, launchDate, dueDate, parentSKU, validationStatus);
            var settings = new ServiceSettings { SendServiceBusMessage = true };

            _serviceSettings.Setup(x => x.Value).Returns(settings);

            _serviceBusGeneric
                .Setup(x => x.SendGenericMessageAsync(It.IsAny<string>(), It.IsAny<BaseMessage>())).ReturnsAsync(new Response());

            _serviceBusMessageRepository
                .Setup(x => x.AddNewServiceBusMessageDataAsync(It.IsAny<ServiceBusMessageData>()))
                .Returns(Task.CompletedTask)
                .Verifiable();

            // Act
            var result = await _processResultCampaign.Object.SendCampaignBus(campaignFeed, "error", 1, "status");

            // Assert
            result.Should().BeTrue();
            _serviceBusMessageRepository.Verify();
        }

Me da este error:

Message: 
  Expected result to be True, but found False.

Stack Trace: 
  LateBoundTestFramework.Throw(String message)
  TestFrameworkProvider.Throw(String message)
  DefaultAssertionStrategy.HandleFailure(String message)
  AssertionScope.FailWith(Func`1 failReasonFunc)
  AssertionScope.FailWith(Func`1 failReasonFunc)
  AssertionScope.FailWith(String message, Object[] args)
  BooleanAssertions`1.BeTrue(String because, Object[] becauseArgs)
  ProcessResultCampaignTest_L0.SendCampaignBus_WhenSendSucceeds_ShouldSaveServiceBusMessage() line 105
  --- End of stack trace from previous location ---