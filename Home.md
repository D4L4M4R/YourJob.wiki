import { TestBed } from '@angular/core/testing';
import { MarketPricingsService } from './market-pricings.service';
import { CampaignMarketplaceDetail, PricingDetail, SalePriceDetail } from '../../campaign-detail';

fdescribe('PricingPerMarketService tests', () => {
  let service: MarketPricingsService;

  const globalLeasePricings: PricingDetail[] = [
    { termInMonths: 24, monthFee: 300, pricingId: '123456' } as PricingDetail
  ];
  const globalLoanPricings: PricingDetail[] = [
    { termInMonths: 36, monthFee: 250, pricingId: '456789' } as PricingDetail
  ];
  const globalSalePrices: SalePriceDetail[] = [
    { pricingId: '321654', price: 15000 } as SalePriceDetail
  ];

  beforeEach(() => {
    TestBed.configureTestingModule({});
    service = TestBed.inject(MarketPricingsService);
  });

  it('should be created', () => {
    expect(service).toBeTruthy();
  });

  it('should check the AvailableChecked one corresponding to the finance mode', () => {
    //Arrange
    const campaignMarketplacesDetails: CampaignMarketplaceDetail[] = [
      {
        marketplaceId: 'LDA',
        availableFinanceModes: ['lease', 'sale'],
        pricings: [],
        loanPrices: [],
        salePrices: undefined,
        status: 'active',
        publicationDate: null,
        cancelDate: null,
        errorDetail: '',
        externalId: ''
      }
    ];

    //Act
    const results = service.setAllMarketplacePrices(
      campaignMarketplacesDetails,
      globalLeasePricings,
      globalSalePrices,
      globalLoanPricings
    );

    const result = results.find(cfg =>
      cfg.marketplaceId == 'LDA'
    );
    
    //Assert
    expect(result).not.toBeUndefined();
    expect(result!.leaseAvailableChecked).toEqual(true);
    expect(result!.loanAvailableChecked).toEqual(false);
    expect(result!.saleAvailableChecked).toEqual(true);
  });

  it('should return no prices if availableFinanceModes has values but there are no customized pricings (leaseGlobalInfoChecked, loanGlobalInfoChecked and saleGlobalInfoChecked checked)', () => {
    //Arrange
    const campaignMarketplacesDetails: CampaignMarketplaceDetail[] = [
      {
        marketplaceId: 'LDA',
        availableFinanceModes: ['lease', 'loan', 'sale'],
        // We let these arrays empty to force to calculate "Global Info Checked = true" in setAllMarketplacePrices method
        pricings: [],
        loanPrices: [],
        salePrices: [],
        status: 'active',
        publicationDate: null,
        cancelDate: null,
        errorDetail: '',
        externalId: ''
      }
    ];

    //Act
    service.setAllMarketplacePrices(
      campaignMarketplacesDetails,
      globalLeasePricings,
      globalSalePrices,
      globalLoanPricings
    );

    const result = service.getMarkeplacePrices('LDA');

    //Assert
    expect(result?.pricings).toEqual([]);
    expect(result?.loanPrices).toEqual([]);
    expect(result?.salePrices).toEqual([]);
  });

  it('should return customized pricings when they exist (pricings and salePrices)', () => {
    //Assert

    //In order to have: 
    // leaseGlobalInfoChecked=false we need pricings not to be empty
    // loanGlobalInfoChecked=false we need loanPrices not to be empty
    // saleGlobalInfoChecked=false we need salePrices not to be empty
    const campaignMarketplacesDetails: CampaignMarketplaceDetail[] = [
      {
        marketplaceId: 'LDA',
        availableFinanceModes: ['lease', 'loan', 'sale'],
        pricings: [
          { termInMonths: 24, monthFee: 300, pricingId: '321321' } as PricingDetail
        ],
        loanPrices: undefined,
        salePrices: [
          { pricingId: '654654', price: 15000 } as SalePriceDetail
        ],
        status: 'active',
        publicationDate: null,
        cancelDate: null,
        errorDetail: '',
        externalId: ''
      }
    ];

    //Act
    service.setAllMarketplacePrices(
      campaignMarketplacesDetails,
      globalLeasePricings,
      globalSalePrices,
      globalLoanPricings
    );

    const result = service.getMarkeplacePrices('LDA');

    expect(result?.pricings).toEqual([
      jasmine.objectContaining({ termInMonths: 24, monthFee: 300, pricingId: '321321' })
    ]);
    expect(result?.loanPrices).toEqual([]);
    expect(result?.salePrices).toEqual([
      jasmine.objectContaining({ pricingId: '654654', price: 15000 })
    ]);
  });
});
