providers: [
  { provide: OwnersService, useValue: mockOwnerService },
  {
    provide: ActivatedRoute,
    useValue: {
      snapshot: {
        params: {},
        queryParams: {},
        data: {},
        url: []
      }
    }
  },
  provideHttpClient(withInterceptorsFromDi()),
  provideHttpClientTesting()
]
