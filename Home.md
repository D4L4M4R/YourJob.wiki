let navServiceSpy: jasmine.SpyObj<NavigatorService>;
let activatedRouteMock: any;

beforeEach(async () => {
  mockService = jasmine.createSpyObj(['summaryCriteriaChanged', 'criteriaChanged']);
  mockService.ordersSummary$ = of(ordersSummaryMocked);

  navServiceSpy = jasmine.createSpyObj('NavigatorService', ['setPreviousUrl']);

  activatedRouteMock = {
    data: of({ isCancellations: false }),
    queryParamMap: of({
      get: (key: string) => {
        const params: any = {
          orderId: 'ORD123',
          dates: '2023-01-01',
          status: 'VALIDATED',
          countryCampaignId: 'CC01',
          pageNumber: '2',
          pageSize: '20'
        };
        return params[key];
      }
    })
  };

  await TestBed.configureTestingModule({
    declarations: [
      OrderSummaryComponent,
      MockOwnerComponent,
      MockLoadingSpinnerComponent,
      MockOrderList,
      MockTabNavBar,
      MockTabLink
    ],
    imports: [
      BrowserAnimationsModule,
      MatDialogModule,
      MatTableModule,
      NgChartsModule,
      MatPaginatorModule,
      MatDatepickerModule,
      MatFormFieldModule,
      MatNativeDateModule,
      MatIconModule,
      MatCheckboxModule,
      FormsModule,
      ReactiveFormsModule,
      RouterModule
    ],
    providers: [
      { provide: OrderService, useValue: mockService },
      { provide: NavigatorService, useValue: navServiceSpy },
      { provide: ActivatedRoute, useValue: activatedRouteMock },
      MsalService,
      DatePipe,
      {
        provide: MSAL_INSTANCE,
        useFactory: MSALInstanceFactory,
      },
      {
        provide: MSAL_GUARD_CONFIG,
        useFactory: MSALGuardConfigFactory,
      },
      {
        provide: MSAL_INTERCEPTOR_CONFIG,
        useFactory: MSALInterceptorConfigFactory,
      },
      provideHttpClient(withInterceptorsFromDi()),
      provideHttpClientTesting()
    ]
  }).compileComponents();

  fixture = TestBed.createComponent(OrderSummaryComponent);
  component = fixture.componentInstance;
});


it('should call setPreviousUrl on navService and build tabs if executeQuery is true', () => {
  component['ownersService'] = {
    ownerComponentQueryParameterAction$: of({ executeQuery: true })
  } as any;

  fixture.detectChanges(); // Llama ngOnInit internamente

  expect(navServiceSpy.setPreviousUrl).toHaveBeenCalledWith(location.pathname);
  expect(component.isOrdersCancellations).toBeFalse();
  expect(component.filterOrderId).toBe('ORD123');
  expect(component.dates).toBe('2023-01-01');
  expect(component.currentStatus).toBe('VALIDATED');
  expect(component.filterCountryCampaignId).toBe('CC01');
  expect(component.pageIndex).toBe(2);
  expect(component.size).toBe(20);
  expect(mockService.summaryCriteriaChanged).toHaveBeenCalled();
});

it('should not call buildSummaryTabs if executeQuery is false', () => {
  component['ownersService'] = {
    ownerComponentQueryParameterAction$: of({ executeQuery: false })
  } as any;

  fixture.detectChanges(); // Llama ngOnInit

  expect(navServiceSpy.setPreviousUrl).toHaveBeenCalledWith(location.pathname);
  expect(component.isOrdersCancellations).toBeFalse();
  expect(mockService.summaryCriteriaChanged).not.toHaveBeenCalled();
});
