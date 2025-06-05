El test:

        [Fact]
        public void FillObjectsProcessResultFeed_WithErrors_SetsPublishingErrorStatus()
        {
            var campaignOffer = GetCampaignOfferSQL();
            var submissionResult = SubmissionResultFactory.NewSubmissionResultCampaignOk();
            FeedStatus feedStatus = FeedStatus.Submitted;
            CampaignMessage busCampaign;
            int publishedOK;
            string errorDetail;
            CampaignOfferStatusEnum newStatus;

            var errors = new List<MarketplaceResultLine>
            {
                new TestMarketplaceResultLine("Error 1")
            };

            _processFeedCampaignOffer.Object.FillObjectsProcessResultFeed(
                submissionResult,
                out newStatus,
                ref feedStatus,
                out busCampaign,
                out publishedOK,
                out errorDetail,
                campaignErrors: errors,
                campaignWarnings: new List<MarketplaceResultLine>(),
                campaignOffer
            );

            newStatus.Should().Be(CampaignOfferStatusEnum.PublishingError);
            feedStatus.Should().Be(FeedStatus.ProcessedKO);
            publishedOK.Should().Be(0);
            errorDetail.Should().Contain("Error 1");
            busCampaign.Should().NotBeNull();
        }

Devuelve este mensaje:

  Message: 
    Expected newStatus to be CampaignOfferStatusEnum.PublishingError {value: 3}, but found CampaignOfferStatusEnum.Published {value: 2}.

  Stack Trace: 
    LateBoundTestFramework.Throw(String message)
    TestFrameworkProvider.Throw(String message)
    DefaultAssertionStrategy.HandleFailure(String message)
    AssertionScope.FailWith(Func`1 failReasonFunc)
    AssertionScope.FailWith(Func`1 failReasonFunc)
    AssertionScope.FailWith(String message, Object[] args)
    EnumAssertions`2.Be(TEnum expected, String because, Object[] becauseArgs)
    ProcessFeedCampaignOfferTest_L0.FillObjectsProcessResultFeed_WithErrors_SetsPublishingErrorStatus() line 193
    RuntimeMethodHandle.InvokeMethod(Object target, Void** arguments, Signature sig, Boolean isConstructor)
    MethodBaseInvoker.InvokeWithNoArgs(Object obj, BindingFlags invokeAttr)