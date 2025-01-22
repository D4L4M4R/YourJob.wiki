import { TestBed } from '@angular/core/testing';
import { MarketPricingsService } from './market-pricings.service';
import { CampaignMarketplaceDetailConfig } from './campaignMarketplaceDetailConfig';
import { CampaignMarketplaceDetail, PricingDetail, SalePriceDetail } from '../../campaign-detail';

describe('MarketPricingsService', () => {
  let service: MarketPricingsService;

  beforeEach(() => {
    TestBed.configureTestingModule({
      providers: [MarketPricingsService],
    });
    service = TestBed.inject(MarketPricingsService);
  });

  it('debería crearse correctamente', () => {
    expect(service).toBeTruthy();
  });

  describe('setAllMarketplacePrices', () => {
    it('debería setear el array de marketplacesPricesConfig cuando se pasan detalles válidos', () => {
      const mockDetails: CampaignMarketplaceDetail[] = [
        {
          marketplaceId: 'mk-1',
          availableFinanceModes: ['lease', 'loan'],
          pricings: [{ name: 'p1', amount: 100 }],
          loanPrices: [{ name: 'loan1', amount: 5000 }],
          salePrices: []
        },
        {
          marketplaceId: 'mk-2',
          availableFinanceModes: ['sale'],
          pricings: [],
          loanPrices: [],
          salePrices: [{ saleName: 'cash1', price: 7000 }]
        }
      ];
      const mockLease: PricingDetail[] = [{ name: 'someGlobalLease', amount: 999 }];
      const mockLoan: PricingDetail[] = [{ name: 'someGlobalLoan', amount: 1234 }];
      const mockSale: SalePriceDetail[] = [{ saleName: 'someGlobalSale', price: 20000 }];

      service.setAllMarketplacePrices(mockDetails, mockLease, mockSale, mockLoan);

      service.marketplacesPrices$.subscribe(configs => {
        expect(configs.length).toBe(2);
        expect(configs[0] instanceof CampaignMarketplaceDetailConfig).toBeTrue();
        expect(configs[0].marketplaceId).toBe('mk-1');
        expect(configs[1].marketplaceId).toBe('mk-2');
      });

      // También podríamos testear flags internos del config
      const config1 = service.getMarkeplacePricesDetailConfig('mk-1');
      expect(config1?.thereIsLeaseGlobalInfo).toBe(true);
      expect(config1?.thereIsLoanGlobalInfo).toBe(true);
      expect(config1?.thereIsSaleGlobalInfo).toBe(true);
    });

    it('no hace nada si campaignMarketplacesDetails es undefined', () => {
      service.setAllMarketplacePrices(undefined, undefined, undefined, undefined);
      // Esperamos que no haya configs
      service.marketplacesPrices$.subscribe(configs => {
        expect(configs.length).toBe(0);
      });
    });
  });

  describe('setLeasePrices', () => {
    beforeEach(() => {
      // Inicializamos algo de data en el servicio
      const mockDetails: CampaignMarketplaceDetail[] = [
        { marketplaceId: 'mk-1', availableFinanceModes: ['lease'], pricings: [], loanPrices: [], salePrices: [] }
      ];
      service.setAllMarketplacePrices(mockDetails, [], [], []);
    });

    it('debería setear las lease prices en el config correcto', () => {
      const newLeasePrices: PricingDetail[] = [{ name: 'newLease', amount: 123 }];
      service.setLeasePrices('mk-1', newLeasePrices);

      service.marketplacesPrices$.subscribe(configs => {
        const targetConfig = configs.find(c => c.marketplaceId === 'mk-1');
        expect(targetConfig?.pricings).toEqual(newLeasePrices);
      });
    });

    it('si no encuentra el marketplace no hace nada', () => {
      const newLeasePrices: PricingDetail[] = [{ name: 'newLease', amount: 123 }];
      service.setLeasePrices('not-found', newLeasePrices);

      service.marketplacesPrices$.subscribe(configs => {
        // Comprobamos que no dio error y la data quedó igual
        expect(configs.length).toBe(1);
        expect(configs[0].pricings).toEqual([]);
      });
    });
  });

  describe('setLoanPrices', () => {
    beforeEach(() => {
      const mockDetails: CampaignMarketplaceDetail[] = [
        { marketplaceId: 'mk-2', availableFinanceModes: ['loan'], pricings: [], loanPrices: [], salePrices: [] }
      ];
      service.setAllMarketplacePrices(mockDetails, [], [], []);
    });

    it('debería setear las loan prices en el config correcto', () => {
      const newLoanPrices: PricingDetail[] = [{ name: 'loan1', amount: 5000 }];
      service.setLoanPrices('mk-2', newLoanPrices);

      service.marketplacesPrices$.subscribe(configs => {
        const targetConfig = configs.find(c => c.marketplaceId === 'mk-2');
        expect(targetConfig?.loanPrices).toEqual(newLoanPrices);
      });
    });
  });

  describe('setSalePrice', () => {
    beforeEach(() => {
      const mockDetails: CampaignMarketplaceDetail[] = [
        { marketplaceId: 'mk-3', availableFinanceModes: ['sale'], pricings: [], loanPrices: [], salePrices: [] }
      ];
      service.setAllMarketplacePrices(mockDetails, [], [], []);
    });

    it('debería setear las sale prices en el config correcto (array de 1)', () => {
      const newSalePrice: SalePriceDetail = { saleName: 'cash-luxury', price: 99999 };
      service.setSalePrice('mk-3', newSalePrice);

      service.marketplacesPrices$.subscribe(configs => {
        const targetConfig = configs.find(c => c.marketplaceId === 'mk-3');
        expect(targetConfig?.salePrices).toEqual([newSalePrice]);
      });
    });
  });

  describe('setLeaseAvailableChecked, setLoanAvailableChecked y setSaleAvailableChecked', () => {
    beforeEach(() => {
      const mockDetails: CampaignMarketplaceDetail[] = [
        { marketplaceId: 'mk-4', availableFinanceModes: [], pricings: [], loanPrices: [], salePrices: [] }
      ];
      service.setAllMarketplacePrices(mockDetails, [], [], []);
    });

    it('debería actualizar leaseAvailableChecked y la lista de availableFinanceModes', () => {
      service.setLeaseAvailableChecked('mk-4', true);

      service.marketplacesPrices$.subscribe(configs => {
        const config = configs.find(c => c.marketplaceId === 'mk-4');
        expect(config?.leaseAvailableChecked).toBeTrue();
        expect(config?.availableFinanceModes).toContain('lease');
      });
    });

    it('debería desmarcar leaseAvailableChecked y quitar "lease" de availableFinanceModes', () => {
      // Primero lo marcamos
      service.setLeaseAvailableChecked('mk-4', true);
      // Luego lo desmarcamos
      service.setLeaseAvailableChecked('mk-4', false);

      service.marketplacesPrices$.subscribe(configs => {
        const config = configs.find(c => c.marketplaceId === 'mk-4');
        expect(config?.leaseAvailableChecked).toBeFalse();
        expect(config?.availableFinanceModes).not.toContain('lease');
      });
    });

    it('debería actualizar loanAvailableChecked y la lista de availableFinanceModes', () => {
      service.setLoanAvailableChecked('mk-4', true);

      service.marketplacesPrices$.subscribe(configs => {
        const config = configs.find(c => c.marketplaceId === 'mk-4');
        expect(config?.loanAvailableChecked).toBeTrue();
        expect(config?.availableFinanceModes).toContain('loan');
      });
    });

    it('debería actualizar saleAvailableChecked y la lista de availableFinanceModes', () => {
      service.setSaleAvailableChecked('mk-4', true);

      service.marketplacesPrices$.subscribe(configs => {
        const config = configs.find(c => c.marketplaceId === 'mk-4');
        expect(config?.saleAvailableChecked).toBeTrue();
        expect(config?.availableFinanceModes).toContain('sale');
      });
    });
  });

  describe('setLeaseGlobalInfoChecked, setLoanGlobalInfoChecked, setSaleGlobalInfoChecked', () => {
    beforeEach(() => {
      const mockDetails: CampaignMarketplaceDetail[] = [
        {
          marketplaceId: 'mk-5',
          availableFinanceModes: ['lease', 'loan', 'sale'],
          pricings: [],
          loanPrices: [],
          salePrices: []
        }
      ];
      service.setAllMarketplacePrices(mockDetails, [], [], []);
    });

    it('debería actualizar leaseGlobalInfoChecked', () => {
      service.setLeaseGlobalInfoChecked('mk-5', false);

      service.marketplacesPrices$.subscribe(configs => {
        const config = configs.find(c => c.marketplaceId === 'mk-5');
        expect(config?.leaseGlobalInfoChecked).toBeFalse();
      });
    });

    it('debería actualizar loanGlobalInfoChecked', () => {
      service.setLoanGlobalInfoChecked('mk-5', false);

      service.marketplacesPrices$.subscribe(configs => {
        const config = configs.find(c => c.marketplaceId === 'mk-5');
        expect(config?.loanGlobalInfoChecked).toBeFalse();
      });
    });

    it('debería actualizar saleGlobalInfoChecked', () => {
      service.setSaleGlobalInfoChecked('mk-5', false);

      service.marketplacesPrices$.subscribe(configs => {
        const config = configs.find(c => c.marketplaceId === 'mk-5');
        expect(config?.saleGlobalInfoChecked).toBeFalse();
      });
    });
  });

  describe('getMarkeplacePricesDetailConfig', () => {
    beforeEach(() => {
      const mockDetails: CampaignMarketplaceDetail[] = [
        { marketplaceId: 'mk-6', availableFinanceModes: ['lease'], pricings: [], loanPrices: [], salePrices: [] }
      ];
      service.setAllMarketplacePrices(mockDetails, [], [], []);
    });

    it('debería devolver el config correcto dado un marketplaceId existente', () => {
      const config = service.getMarkeplacePricesDetailConfig('mk-6');
      expect(config).toBeDefined();
      expect(config?.marketplaceId).toBe('mk-6');
    });

    it('debería devolver undefined si el marketplaceId no existe', () => {
      const config = service.getMarkeplacePricesDetailConfig('inexistente');
      expect(config).toBeUndefined();
    });
  });

  describe('getCampaignMarketplaceModify', () => {
    beforeEach(() => {
      const mockDetails: CampaignMarketplaceDetail[] = [
        {
          marketplaceId: 'mk-7',
          availableFinanceModes: ['lease', 'loan'],
          pricings: [{ name: 'p1', amount: 100 }],
          loanPrices: [{ name: 'loan1', amount: 500 }],
          salePrices: []
        }
      ];
      service.setAllMarketplacePrices(mockDetails, [], [], []);
    });

    it('debería devolver un objeto CampaignMarketplaceModify para el marketplaceId correcto', () => {
      const modify = service.getCampaignMarketplaceModify('mk-7');
      expect(modify).toBeDefined();
      expect(modify?.availableFinanceModes).toEqual(['lease', 'loan']);
      // Dependiendo de tus datos y flags, customLeasePricings podría coincidir con la data original
      expect(modify?.pricings).toEqual([{ name: 'p1', amount: 100 }]);
    });

    it('debería devolver undefined si no existe el marketplaceId', () => {
      const modify = service.getCampaignMarketplaceModify('inexistente');
      expect(modify).toBeUndefined();
    });
  });
});
