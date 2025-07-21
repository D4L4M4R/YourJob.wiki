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
