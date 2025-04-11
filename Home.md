OmegaAdminAPI.Tests.Controllers.CampaignsControllerTest_L0.RetryOperations_WithInvalidCampaignStatus_ShouldThrowValidationException(campaignStatus: "InvalidStatus")
  Source: CampaignsControllerTest_L0.cs line 320
  Duration: 4 ms

 Message: 
   Expected a <FluentValidation.ValidationException> to be thrown, but found <System.NullReferenceException>:
   System.NullReferenceException: Object reference not set to an instance of an object.
      at OmegaAdminAPI.Controllers.CampaignsController.RetryOperations(String countryCode, String campaignStatus, Nullable`1 pageSize, Nullable`1 page) in C:\Projects\Omega-API\Plasma2API\OmegaAdminAPI\Controllers\CampaignsController.cs:line 253
      at OmegaAdminAPI.Tests.Controllers.CampaignsControllerTest_L0.<>c__DisplayClass29_0.<<RetryOperations_WithInvalidCampaignStatus_ShouldThrowValidationException>b__0>d.MoveNext() in C:\Projects\Omega-API\Plasma2API\XUnitTestOmegaAdminAPI\Controllers\CampaignsControllerTest_L0.cs:line 323
   --- End of stack trace from previous location ---
      at FluentAssertions.Specialized.AsyncFunctionAssertions`2.InvokeWithInterceptionAsync(Func`1 action).

 Stack Trace: 
   XUnit2TestFramework.Throw(String message)
   TestFrameworkProvider.Throw(String message)
   DefaultAssertionStrategy.HandleFailure(String message)
   AssertionScope.FailWith(Func`1 failReasonFunc)
   AssertionScope.FailWith(Func`1 failReasonFunc)
   AssertionScope.FailWith(String message, Object[] args)
   DelegateAssertionsBase`2.ThrowInternal[TException](Exception exception, String because, Object[] becauseArgs)
   AsyncFunctionAssertions`2.ThrowAsync[TException](String because, Object[] becauseArgs)
   CampaignsControllerTest_L0.RetryOperations_WithInvalidCampaignStatus_ShouldThrowValidationException(String campaignStatus) line 326
   --- End of stack trace from previous location ---