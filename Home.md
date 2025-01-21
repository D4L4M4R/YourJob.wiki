import { TestBed } from '@angular/core/testing';
import { MarketPricingsService } from './market-pricings.service';
import { CampaignMarketplaceDetail } from '../../campaign-detail';
import { PricingDetail, SalePriceDetail } from '../../campaign-detail';

describe('MarketPricingsService', () => {
  let service: MarketPricingsService;

  beforeEach(() => {
    TestBed.configureTestingModule({});
    service = TestBed.inject(MarketPricingsService);
  });

  describe('setAllMarketplacePrices y getMarkeplacePrices', () => {

    it(`1) Si campaignMarketplacesDetails.availableFinanceModes está vacío, 
        getMarkeplacePrices tiene que devolver pricings, loanPrices y salePrices vacíos`, () => {
      // Datos de prueba
      const campaignMarketplacesDetails: CampaignMarketplaceDetail[] = [
        {
          marketplaceId: 'test-marketplace',
          availableFinanceModes: [],
          pricings: [],      // O undefined, según tu escenario
          loanPrices: [],    // O undefined
          salePrices: [],    // O undefined
          status: 'active',
          publicationDate: null,
          cancelDate: null,
          errorDetail: '',
          externalId: ''
        }
      ];

      // Aunque tengamos info global en leasePricings, loanPrices y salePrices,
      // si el array availableFinanceModes está vacío, queremos que acabe vacío.
      const globalLeasePricings: PricingDetail[] = [
        { termInMonths: 24, monthFee: 300, pricingId: 'L1' } as PricingDetail
      ];
      const globalLoanPricings: PricingDetail[] = [
        { termInMonths: 36, monthFee: 250, pricingId: 'LN1' } as PricingDetail
      ];
      const globalSalePrices: SalePriceDetail[] = [
        { pricingId: 'S1', price: 15000 } as SalePriceDetail
      ];

      // Ejecutamos el método
      service.setAllMarketplacePrices(
        campaignMarketplacesDetails,
        globalLeasePricings,
        globalSalePrices,
        globalLoanPricings
      );

      // Obtenemos el resultado transformado
      const result = service.getMarkeplacePrices('test-marketplace');

      // Comprobamos que, aunque había datos globales, 
      // el servicio devuelve arrays vacíos al no haber modos habilitados.
      expect(result?.pricings).toEqual([]);
      expect(result?.loanPrices).toEqual([]);
      expect(result?.salePrices).toEqual([]);
    });

    it(`2) Si availableFinanceModes incluye 'lease', 'loan' o 'sale' 
        pero leaseGlobalInfoChecked, loanGlobalInfoChecked y saleGlobalInfoChecked 
        están a true, getMarkeplacePrices tiene que devolver arrays vacíos`, () => {
      // Datos de prueba
      const campaignMarketplacesDetails: CampaignMarketplaceDetail[] = [
        {
          marketplaceId: 'test-marketplace',
          availableFinanceModes: ['lease', 'loan', 'sale'],
          // Dejamos estos arrays vacíos para forzar que 
          // se calculen como "Global Info Checked = true" en el setAllMarketplacePrices.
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

      const globalLeasePricings: PricingDetail[] = [
        { termInMonths: 24, monthFee: 300, pricingId: 'L1' } as PricingDetail
      ];
      const globalLoanPricings: PricingDetail[] = [
        { termInMonths: 36, monthFee: 250, pricingId: 'LN1' } as PricingDetail
      ];
      const globalSalePrices: SalePriceDetail[] = [
        { pricingId: 'S1', price: 15000 } as SalePriceDetail
      ];

      // Ejecutamos el método
      service.setAllMarketplacePrices(
        campaignMarketplacesDetails,
        globalLeasePricings,
        globalSalePrices,
        globalLoanPricings
      );

      // Obtenemos el resultado transformado
      const result = service.getMarkeplacePrices('test-marketplace');

      // Al tener leaseGlobalInfoChecked, loanGlobalInfoChecked y saleGlobalInfoChecked en true,
      // el método transformMarketplace pone los arrays a [].
      expect(result?.pricings).toEqual([]);
      expect(result?.loanPrices).toEqual([]);
      expect(result?.salePrices).toEqual([]);
    });

    it(`3) Si availableFinanceModes incluye alguno de estos valores ('lease', 'loan', 'sale') 
        y leaseGlobalInfoChecked, loanGlobalInfoChecked o saleGlobalInfoChecked está a false, 
        getMarkeplacePrices debe devolver los arrays con datos`, () => {

      // En este caso, para que leaseGlobalInfoChecked sea false,
      // necesitamos que 'pricings' NO esté vacío en el detalle (y análogamente para loanPrices / salePrices).
      // Así setAllMarketplacePrices fijará leaseGlobalInfoChecked = false.
      const campaignMarketplacesDetails: CampaignMarketplaceDetail[] = [
        {
          marketplaceId: 'test-marketplace',
          availableFinanceModes: ['lease', 'loan', 'sale'],
          pricings: [ 
            { termInMonths: 24, monthFee: 300, pricingId: 'L1' } as PricingDetail 
          ],
          loanPrices: [
            { termInMonths: 36, monthFee: 250, pricingId: 'LN1' } as PricingDetail
          ],
          salePrices: [
            { pricingId: 'S1', price: 15000 } as SalePriceDetail
          ],
          status: 'active',
          publicationDate: null,
          cancelDate: null,
          errorDetail: '',
          externalId: ''
        }
      ];

      // Aun cuando haya info global, lo importante es que la del detalle NO está vacía.
      // Eso forzará leaseGlobalInfoChecked, loanGlobalInfoChecked, saleGlobalInfoChecked = false.
      const globalLeasePricings: PricingDetail[] = [
        { termInMonths: 48, monthFee: 350, pricingId: 'L_GLOBAL' } as PricingDetail
      ];
      const globalLoanPricings: PricingDetail[] = [
        { termInMonths: 60, monthFee: 200, pricingId: 'LN_GLOBAL' } as PricingDetail
      ];
      const globalSalePrices: SalePriceDetail[] = [
        { pricingId: 'S_GLOBAL', price: 20000 } as SalePriceDetail
      ];

      service.setAllMarketplacePrices(
        campaignMarketplacesDetails,
        globalLeasePricings,
        globalSalePrices,
        globalLoanPricings
      );

      const result = service.getMarkeplacePrices('test-marketplace');

      // Ahora esperamos que los arrays que ya estaban rellenados NO se vacíen,
      // ya que leaseGlobalInfoChecked = false (etc.) y transformMarketplace 
      // respeta esos arrays sin sobreescribirlos por [].
      expect(result?.pricings).toEqual([
        jasmine.objectContaining({ termInMonths: 24, monthFee: 300, pricingId: 'L1' })
      ]);
      expect(result?.loanPrices).toEqual([
        jasmine.objectContaining({ termInMonths: 36, monthFee: 250, pricingId: 'LN1' })
      ]);
      expect(result?.salePrices).toEqual([
        jasmine.objectContaining({ pricingId: 'S1', price: 15000 })
      ]);
    });

  });
});
