let mockMarketPricingsService: jasmine.SpyObj<MarketPricingsService>;
let mockPricingModificationService: jasmine.SpyObj<PricingService>;


mockMarketPricingsService = jasmine.createSpyObj('MarketPricingsService', [
  'getCampaignMarketplaceModify',
  'getMarkeplacePricesDetailConfig',
  'setLeaseAvailableChecked',
  'setLoanAvailableChecked',
  'setSaleAvailableChecked',
  'setLeaseGlobalInfoChecked',
  'setLoanGlobalInfoChecked',
  'setSaleGlobalInfoChecked',
  'setAllMarketplacePrices',
  'setLeasePrices',
  'setSalePrices',
  'setLoanPrices'
]);

mockPricingModificationService = jasmine.createSpyObj('PricingService', [
  'updatePricings',
  'deletePricings'
]);







{ provide: MarketPricingsService, useValue: mockMarketPricingsService },
{ provide: CampaignModificationService, useValue: mockPricingModificationService },
