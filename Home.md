el test ListOrderToCompleteDetails_WithOrders_ShouldReturnExpected me devuelve esto:

Message: 
  Expected result to contain a single item, but the collection is empty.

Stack Trace: 
  LateBoundTestFramework.Throw(String message)
  TestFrameworkProvider.Throw(String message)
  DefaultAssertionStrategy.HandleFailure(String message)
  AssertionScope.FailWith(Func`1 failReasonFunc)
  AssertionScope.FailWith(Func`1 failReasonFunc)
  AssertionScope.FailWith(String message)
  GenericCollectionAssertions`3.ContainSingle(String because, Object[] becauseArgs)
  OrderRepositoryOrderHeaderTest_ExtendedL1.ListOrderToCompleteDetails_WithOrders_ShouldReturnExpected() line 270
  RuntimeMethodHandle.InvokeMethod(Object target, Void** arguments, Signature sig, Boolean isConstructor)
  MethodBaseInvoker.InvokeWithNoArgs(Object obj, BindingFlags invokeAttr)
