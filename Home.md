Message: 
System.InvalidOperationException : The LINQ expression 'DbSet<AmzPaySettlemetsReportViewSQL>()
    .Where(a => a.CountryDelegationId == __countryDelegationId_0 && a.TransactionPostedDate != null && DateTime.Parse(a.TransactionPostedDate) >= __fromDate_1 && DateTime.Parse(a.TransactionPostedDate) <= __toDate_2)' could not be translated. Additional information: Translation of method 'System.DateTime.Parse' failed. If this method can be mapped to your custom function, see https://go.microsoft.com/fwlink/?linkid=2132413 for more information.
Translation of method 'System.DateTime.Parse' failed. If this method can be mapped to your custom function, see https://go.microsoft.com/fwlink/?linkid=2132413 for more information. Either rewrite the query in a form that can be translated, or switch to client evaluation explicitly by inserting a call to 'AsEnumerable', 'AsAsyncEnumerable', 'ToList', or 'ToListAsync'. See https://go.microsoft.com/fwlink/?linkid=2101038 for more information.

  Stack Trace: 
QueryableMethodTranslatingExpressionVisitor.Translate(Expression expression)
RelationalQueryableMethodTranslatingExpressionVisitor.Translate(Expression expression)
QueryCompilationContext.CreateQueryExecutor[TResult](Expression query)
Database.CompileQuery[TResult](Expression query, Boolean async)
QueryCompiler.CompileQueryCore[TResult](IDatabase database, Expression query, IModel model, Boolean async)
<>c__DisplayClass12_0`1.<ExecuteAsync>b__0()
CompiledQueryCache.GetOrAddQuery[TResult](Object cacheKey, Func`1 compiler)
QueryCompiler.ExecuteAsync[TResult](Expression query, CancellationToken cancellationToken)
EntityQueryProvider.ExecuteAsync[TResult](Expression expression, CancellationToken cancellationToken)
EntityQueryable`1.GetAsyncEnumerator(CancellationToken cancellationToken)
ConfiguredCancelableAsyncEnumerable`1.GetAsyncEnumerator()
EntityFrameworkQueryableExtensions.ToListAsync[TSource](IQueryable`1 source, CancellationToken cancellationToken)
ViewsRepository.GetViewAmzPaySettlementsReportWithContext(SQLContext _dbContext, Int32 countryDelegationId, DateTime fromDate, DateTime toDate) line 177
ViewsRepositoryTest_L1.GetViewAmzPaySettlementsReportWithContext_ShouldReturnFilteredResults() line 265
--- End of stack trace from previous location ---