mockTransactionsService = jasmine.createSpyObj('TransactionsService', ['transactionsCriteriaChanged'], {
  transactions$: of({
    results: [{ OrderId: 2 } as any], // Esto evita el error
    paginatedInfo: { totalCount: 1, offset: 0, pageSize: 10, totalPages: 1 }
  })
});
