En:

mockTransactionsService = {
      transactions$: of({ results: [], paginatedInfo: {} }),
      transactionsCriteriaChanged: jasmine.createSpy('transactionsCriteriaChanged')
    };

transactions$ está subrayado y da el siguiente error:

Type 'Observable<{ results: never[]; paginatedInfo: {}; }>' is not assignable to type 'Observable<PaginatedTransaction>'.
  Type '{ results: never[]; paginatedInfo: {}; }' is not assignable to type 'PaginatedTransaction'.
    Types of property 'paginatedInfo' are incompatible.
      Type '{}' is missing the following properties from type 'PaginationInfoAPIHeader': totalCount, offset, pageSize, totalPages, and 6 more.ts(2322)
transactions.service.ts(24, 3): The expected type comes from property 'transactions$' which is declared here on type 'TransactionsService'
(property) TransactionsService.transactions$: Observable<PaginatedTransaction>