 Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout.Tests.ImagesServiceTests.ReadInformation_WhenCampaignHasNoImages_ShouldReturnFalseAndAddOneError
   Source: ImagesServiceTests.cs line 141
   Duration: 148 ms

  Message: 
Expected result to be False because no images were provided in the campaign, but found True.

  Stack Trace: 
LateBoundTestFramework.Throw(String message)
DefaultAssertionStrategy.HandleFailure(String message)
AssertionScope.AddPreFormattedFailure(String formattedFailureMessage)
AssertionChain.FailWith(Func`1 getFailureReason)
AssertionChain.FailWith(Func`1 getFailureReason)
AssertionChain.FailWith(String message, Object[] args)
BooleanAssertions`1.BeFalse(String because, Object[] becauseArgs)
ImagesServiceTests.ReadInformation_WhenCampaignHasNoImages_ShouldReturnFalseAndAddOneError() line 184
--- End of stack trace from previous location ---



 Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout.Tests.ImagesServiceTests.SendRequestToMarketplaceAsync_WhenServiceReturnsNonEmptyDictionary_ShouldSucceedAndHaveNoErrors
   Source: ImagesServiceTests.cs line 84
   Duration: 11 ms

  Message: 
Expected result to be False because an empty dictionary means no image IDs were returned, but found True.

  Stack Trace: 
LateBoundTestFramework.Throw(String message)
DefaultAssertionStrategy.HandleFailure(String message)
AssertionScope.AddPreFormattedFailure(String formattedFailureMessage)
AssertionChain.FailWith(Func`1 getFailureReason)
AssertionChain.FailWith(Func`1 getFailureReason)
AssertionChain.FailWith(String message, Object[] args)
BooleanAssertions`1.BeFalse(String because, Object[] becauseArgs)
ImagesServiceTests.SendRequestToMarketplaceAsync_WhenServiceReturnsNonEmptyDictionary_ShouldSucceedAndHaveNoErrors() line 135
--- End of stack trace from previous location ---