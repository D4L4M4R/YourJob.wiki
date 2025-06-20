Message: 
  Expected result to contain 2 item(s), but found <null>.

Stack Trace: 
  LateBoundTestFramework.Throw(String message)
  TestFrameworkProvider.Throw(String message)
  DefaultAssertionStrategy.HandleFailure(String message)
  AssertionScope.FailWith(Func`1 failReasonFunc)
  AssertionScope.FailWith(Func`1 failReasonFunc)
  AssertionScope.FailWith(String message, Object[] args)
  GenericCollectionAssertions`3.HaveCount(Int32 expected, String because, Object[] becauseArgs)
  ViewsRepositoryTest_L1.GetEntityEvolution_ShouldReturnFilteredOrderedResults() line 121
  --- End of stack trace from previous location ---