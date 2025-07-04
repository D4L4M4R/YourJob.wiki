let component: MarketplacePricingsComponent;
let fixture: ComponentFixture<MarketplacePricingsComponent>;

let mockCampaignModificationService: jasmine.SpyObj<PricingService>;
let mockMarketPricingsService: jasmine.SpyObj<MarketPricingsService>;

let fakeCampaignMarketplaceDetailConfig: any;



beforeEach(async () => {
  fakeCampaignMarketplaceDetailConfig = {
    leaseAvailableChecked: false,
    loanAvailableChecked: false,
    saleAvailableChecked: false,
    leaseGlobalInfoChecked: false,
    saleGlobalInfoChecked: false,
    loanGlobalInfoChecked: false,
    thereIsLeaseGlobalInfo: true,
    thereIsSaleGlobalInfo: true,
    thereIsLoanGlobalInfo: true,
    SetSalePrices: jasmine.createSpy('SetSalePrices'),
    CleanSalePrices: jasmine.createSpy('CleanSalePrices'),
    SetLeasePrices: jasmine.createSpy('SetLeasePrices'),
    CleanLeasePrices: jasmine.createSpy('CleanLeasePrices'),
    SetLoanPrices: jasmine.createSpy('SetLoanPrices'),
    CleanLoanPrices: jasmine.createSpy('CleanLoanPrices')
  };

  mockMarketPricingsService = jasmine.createSpyObj<MarketPricingsService>('MarketPricingsService', [
    'getMarkeplacePricesDetailConfig',
    'getCampaignMarketplaceModify',
    'setLeaseAvailableChecked',
    'setLoanAvailableChecked',
    'setSaleAvailableChecked',
    'setLeaseGlobalInfoChecked',
    'setLoanGlobalInfoChecked',
    'setSaleGlobalInfoChecked',
    'setAllMarketplacePrices',
    'setLeasePrices',
    'setSalePrices',
    'setLoanPrices',
  ]);

  mockMarketPricingsService.getMarkeplacePricesDetailConfig.and.returnValue(fakeCampaignMarketplaceDetailConfig);
  mockMarketPricingsService.getCampaignMarketplaceModify.and.returnValue({}); // default return, can be overridden in tests

  mockCampaignModificationService = jasmine.createSpyObj<PricingService>('PricingService', [
    'updatePricings',
    'deletePricings'
  ]);

  const activatedRouteStub = {
    paramMap: of(new Map<string, string>([['marketplaceId', '123']])),
    parent: {
      parent: {
        parent: {
          data: of({
            resolvedData: {
              campaignDetail: {
                id: 1,
                vat: 21,
                currency: 'EUR',
                pricings: [],
                loanPrices: [],
                salePrices: [],
                draft: false,
                campaignMarketplaces: []
              },
              masterData: {
                [TabType.Metadata]: [
                  {
                    field: FieldType[FieldType.mileage_unit_of_measure],
                    code: 'KM',
                    tenant: 'any',
                    value: 'Kilómetros',
                    id: '1'
                  }
                ]
              }
            }
          })
        }
      }
    }
  };

  await TestBed.configureTestingModule({
    declarations: [
      MarketplacePricingsComponent,
      PricingOrchestratorComponent,
      PricingEditComponent,
      PricingListComponent,
      CustomizationSameDifferentComponent,
      SalePriceComponent
    ],
    imports: [
      MatDialogModule,
      MatRadioModule,
      ReactiveFormsModule,
      RouterTestingModule,
      BrowserAnimationsModule,
      MatCard,
      MatSlideToggle,
      MatExpansionPanel,
      MatCheckbox,
      MatCardContent,
      MatIcon,
      MatAccordion,
      MatExpansionPanelHeader,
      MatExpansionPanelTitle
    ],
    providers: [
      { provide: CampaignModificationService, useValue: mockCampaignModificationService },
      { provide: MarketPricingsService, useValue: mockMarketPricingsService },
      { provide: ActivatedRoute, useValue: activatedRouteStub },
      MsalService,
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
      provideHttpClientTesting(),
      {
        provide: MatDialog,
        useValue: {
          open: () => ({
            afterClosed: () => of(true)
          })
        }
      }
    ]
  }).compileComponents();

  fixture = TestBed.createComponent(MarketplacePricingsComponent);
  component = fixture.componentInstance;

  component.campaignMarketplaceDetailConfig = fakeCampaignMarketplaceDetailConfig;
  fixture.detectChanges();
});
