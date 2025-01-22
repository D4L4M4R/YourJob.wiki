campaign-marketplace-detail-config.spec.ts

import { CampaignMarketplaceDetailConfig } from './campaignMarketplaceDetailConfig';
import { CampaignMarketplaceDetail, PricingDetail, SalePriceDetail } from '../../campaign-detail';

describe('CampaignMarketplaceDetailConfig', () => {

  it('debería inicializar correctamente con datos básicos', () => {
    const detail: CampaignMarketplaceDetail = {
      marketplaceId: 'mk-1',
      availableFinanceModes: ['lease', 'loan'],
      pricings: [{ name: 'p1', amount: 100 }],
      loanPrices: [{ name: 'loan1', amount: 1000 }],
      salePrices: []
    };

    const config = new CampaignMarketplaceDetailConfig(
      detail,
      true,  // withLeaseGlobal
      true,  // withLoanGlobal
      false  // withCashGlobal
    );

    expect(config.marketplaceId).toBe('mk-1');
    expect(config.availableFinanceModes).toEqual(['lease', 'loan']);
    expect(config.pricings).toEqual(detail.pricings);
    expect(config.loanPrices).toEqual(detail.loanPrices);
    expect(config.salePrices).toBeUndefined(); // no hay salePrices en el detail

    // Global info booleans
    expect(config.thereIsLeaseGlobalInfo).toBeTrue();
    expect(config.thereIsLoanGlobalInfo).toBeTrue();
    expect(config.thereIsSaleGlobalInfo).toBeFalse();
  });

  it('debería marcar leaseAvailableChecked/loanAvailableChecked/saleAvailableChecked según el contenido de availableFinanceModes', () => {
    const detail: CampaignMarketplaceDetail = {
      marketplaceId: 'mk-2',
      availableFinanceModes: ['lease', 'sale'], // No se incluye "loan"
      pricings: [],
      loanPrices: [],
      salePrices: []
    };

    const config = new CampaignMarketplaceDetailConfig(detail, false, false, true);
    expect(config.leaseAvailableChecked).toBeTrue();
    expect(config.saleAvailableChecked).toBeTrue();
    expect(config.loanAvailableChecked).toBeFalse();
  });

  it('debería setear *GlobalInfoChecked a true solo si hay global info y no hay precios locales', () => {
    // Caso: conLeaseGlobal = true, pero el detail tiene pricings locales => leaseGlobalInfoChecked debería ser false
    const detail: CampaignMarketplaceDetail = {
      marketplaceId: 'mk-3',
      availableFinanceModes: ['lease'],
      pricings: [{ name: 'leaseDetail', amount: 200 }],
      loanPrices: [],
      salePrices: []
    };

    const config = new CampaignMarketplaceDetailConfig(detail, true, false, false);

    // Como ya existen pricings locales, el constructor pone .leaseGlobalInfoChecked = false
    expect(config.leaseGlobalInfoChecked).toBeFalse();
    // Como no hay loan ni sale, no aplica
  });

  it('debería tener saleGlobalInfoChecked = true cuando withCashGlobal = true y no hay salePrices', () => {
    const detail: CampaignMarketplaceDetail = {
      marketplaceId: 'mk-4',
      availableFinanceModes: ['sale'],
      pricings: [],
      loanPrices: [],
      salePrices: []
    };

    const config = new CampaignMarketplaceDetailConfig(detail, false, false, true);
    expect(config.saleGlobalInfoChecked).toBeTrue();
  });

  describe('Getters customLeasePricings / customSalePricings / customLoanPricings', () => {
    it('customLeasePricings => retorna los pricings si leaseAvailableChecked es true y no se usa global info', () => {
      const detail: CampaignMarketplaceDetail = {
        marketplaceId: 'mk-5',
        availableFinanceModes: ['lease'],
        pricings: [{ name: 'p-lease', amount: 400 }],
        loanPrices: [],
        salePrices: []
      };
      // Con true => hay info global, pero al haber un pricing local, leaseGlobalInfoChecked será false.
      const config = new CampaignMarketplaceDetailConfig(detail, true, false, false);
      expect(config.leaseAvailableChecked).toBeTrue();

      // Verificamos la condición en get customLeasePricings
      // - thereIsLeaseGlobalInfo = true
      // - leaseGlobalInfoChecked = false
      // => debería retornar los pricings
      expect(config.customLeasePricings).toEqual([{ name: 'p-lease', amount: 400 }]);
    });

    it('customLeasePricings => undefined si leaseAvailableChecked = false', () => {
      const detail: CampaignMarketplaceDetail = {
        marketplaceId: 'mk-6',
        availableFinanceModes: [], // no "lease"
        pricings: [{ name: 'leaseTest', amount: 999 }],
        loanPrices: [],
        salePrices: []
      };
      const config = new CampaignMarketplaceDetailConfig(detail, true, false, false);
      expect(config.leaseAvailableChecked).toBeFalse();
      expect(config.customLeasePricings).toBeUndefined();
    });

    it('customSalePricings => retorna salePrices si saleAvailableChecked = true y saleGlobalInfoChecked = false', () => {
      const detail: CampaignMarketplaceDetail = {
        marketplaceId: 'mk-7',
        availableFinanceModes: ['sale'],
        pricings: [],
        loanPrices: [],
        salePrices: [{ saleName: 'cash-1', price: 5000 }]
      };
      // withCashGlobal = true, pero al haber salePrices locales => saleGlobalInfoChecked = false
      const config = new CampaignMarketplaceDetailConfig(detail, false, false, true);

      expect(config.saleAvailableChecked).toBeTrue();
      expect(config.saleGlobalInfoChecked).toBeFalse();
      expect(config.customSalePricings).toEqual([{ saleName: 'cash-1', price: 5000 }]);
    });

    it('customLoanPricings => undefined si loanAvailableChecked = true pero loanGlobalInfoChecked = true y thereIsLoanGlobalInfo = true (no hay precios locales)', () => {
      // Esto simularía el caso donde se usa la info global para "loan"
      const detail: CampaignMarketplaceDetail = {
        marketplaceId: 'mk-8',
        availableFinanceModes: ['loan'],
        pricings: [],
        loanPrices: [],
        salePrices: []
      };
      // withLoanGlobal = true, sin loanPrices => constructor debe poner loanGlobalInfoChecked = true
      const config = new CampaignMarketplaceDetailConfig(detail, false, true, false);

      expect(config.loanAvailableChecked).toBeTrue();
      expect(config.loanGlobalInfoChecked).toBeTrue();
      // Al ser true, interpretamos que se usan los precios "globales" => no hay custom
      expect(config.customLoanPricings).toBeUndefined();
    });
  });
});
