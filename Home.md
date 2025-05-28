El test ValidateMarketplaceIdsAsync_WhenExceptionThrown_ShouldLogAndThrow me devuelve:

Message: 
  Assert.Throws() Failure: No exception was thrown
  Expected: typeof(System.Exception)

Stack Trace: 
  CampaignValidationServiceTest_L0.ValidateMarketplaceIdsAsync_WhenExceptionThrown_ShouldLogAndThrow() line 257
  --- End of stack trace from previous location ---


El test ValidateMarketplaceIdsAsync_WhenMainDelegationExists_ShouldReturnInCountryDelegations me devuelve:

Message: 
  Assert.Single() Failure: The collection was empty

Stack Trace: 
  CampaignValidationServiceTest_L0.ValidateMarketplaceIdsAsync_WhenMainDelegationExists_ShouldReturnInCountryDelegations() line 123
  --- End of stack trace from previous location ---


El test ValidateMarketplaceIdsAsync_WhenSecondaryDelegationFound_ShouldAddToCountryDelegations me devuelve:

Message: 
  Assert.Equal() Failure: Values differ
  Expected: 2
  Actual:   0

Stack Trace: 
  CampaignValidationServiceTest_L0.ValidateMarketplaceIdsAsync_WhenSecondaryDelegationFound_ShouldAddToCountryDelegations() line 219
  --- End of stack trace from previous location ---
