

let routerSpy: jasmine.SpyObj<Router>;

beforeEach(async () => {
  routerSpy = jasmine.createSpyObj('Router', ['navigate']);

  await TestBed.configureTestingModule({
    declarations: [ ResultCountryDelegationEmailWizardComponent ],
    schemas: [NO_ERRORS_SCHEMA],
    imports: [MatDialogModule],
    providers: [ 
      DatePipe,     
      {
        provide: ActivatedRoute,
        useValue: {
          paramMap: of({ get: () => 'mockMarketplaceId' }),
          parent: {
            data: of({
              resolvedData: {
                allDataModel: {
                  templateConfig: {
                    Id: 'TEMPLATE_ID',
                    ownerCountrySource: 'ES'
                  },
                  searchCountryDelegationEmail: {
                    id: '123',
                    owner: 'ES'
                  }
                }
              }
            })
          }
        }
      },
      { provide: Router, useValue: routerSpy },
      { provide: MatDialogRef, useValue: {} },
      { provide: MAT_DIALOG_DATA, useValue: {} },
      MsalService,
      { provide: MSAL_INSTANCE, useFactory: MSALInstanceFactory },
      { provide: MSAL_GUARD_CONFIG, useFactory: MSALGuardConfigFactory },
      { provide: MSAL_INTERCEPTOR_CONFIG, useFactory: MSALInterceptorConfigFactory },
      provideHttpClient(withInterceptorsFromDi()),
      provideHttpClientTesting()
    ]
  }).compileComponents();

  fixture = TestBed.createComponent(ResultCountryDelegationEmailWizardComponent);
  component = fixture.componentInstance;
  fixture.detectChanges();
});
