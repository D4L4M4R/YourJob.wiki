Message: 
  System.InvalidOperationException : The ConnectionString property has not been initialized.

Stack Trace: 
  SqlConnection.PermissionDemand()
  SqlConnectionFactory.PermissionDemand(DbConnection outerConnection)
  DbConnectionInternal.TryOpenConnectionInternal(DbConnection outerConnection, DbConnectionFactory connectionFactory, TaskCompletionSource`1 retry, DbConnectionOptions userOptions)
  DbConnectionClosed.TryOpenConnection(DbConnection outerConnection, DbConnectionFactory connectionFactory, TaskCompletionSource`1 retry, DbConnectionOptions userOptions)
  SqlConnection.TryOpen(TaskCompletionSource`1 retry, SqlConnectionOverrides overrides)
  SqlConnection.Open(SqlConnectionOverrides overrides)
  SqlConnection.Open()
  SqlServerConnection.OpenDbConnection(Boolean errorsExpected)
  RelationalConnection.OpenInternal(Boolean errorsExpected)
  RelationalConnection.Open(Boolean errorsExpected)
  RelationalCommand.ExecuteReader(RelationalCommandParameterObject parameterObject)
  Enumerator.InitializeReader(Enumerator enumerator)
  <>c.<MoveNext>b__21_0(DbContext _, Enumerator enumerator)
  SqlServerExecutionStrategy.Execute[TState,TResult](TState state, Func`3 operation, Func`3 verifySucceeded)
  Enumerator.MoveNext()
  List`1.ctor(IEnumerable`1 collection)
  Enumerable.ToList[TSource](IEnumerable`1 source)
  LogRepository.GetLogs() line 72
  LogRepositoryTest_L1.GetLogs_ShouldWork() line 50
  RuntimeMethodHandle.InvokeMethod(Object target, Void** arguments, Signature sig, Boolean isConstructor)
  MethodBaseInvoker.InvokeWithNoArgs(Object obj, BindingFlags invokeAttr)