{
  provide: ActivatedRoute,
  useValue: {
    snapshot: {
      queryParams: {}
    },
    parent: {
      data: of({
        resolvedData: {
          allOrderDataModel: {
            leftOrder: { id: 123, owner: 'OWNER' },
            rightOrder: undefined
          }
        }
      })
    }
  }
}
