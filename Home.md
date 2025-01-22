import { TestBed } from '@angular/core/testing';
import { MarketPricingsService } from './market-pricings.service';
import { CampaignMarketplaceDetail, PricingDetail, SalePriceDetail } from '../../campaign-detail';
import { CampaignMarketplaceDetailConfig } from './campaignMarketplaceDetailConfig';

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

    const result = results.find(cfg => cfg.marketplaceId === 'LDA');
    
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
        // Forzamos arrays vacíos para que setAllMarketplacePrices marque
        // leaseGlobalInfoChecked, loanGlobalInfoChecked y saleGlobalInfoChecked como true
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
    //Arrange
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

    //Assert
    expect(result?.pricings).toEqual([
      jasmine.objectContaining({ termInMonths: 24, monthFee: 300, pricingId: '321321' })
    ]);
    // Loan no tiene custom, el globalInfoChecked por defecto está en false si loanPrices está vacío? Vamos a ver:
    // En setAllMarketplacePrices, si no hay loanPrices local, se asignan globalLoanPricings al config,
    // pero al mismo tiempo loanGlobalInfoChecked se marca en true si el array local es vacío => transformMarketplace => []
    // Por tanto, esperamos vacío.
    expect(result?.loanPrices).toEqual([]);
    expect(result?.salePrices).toEqual([
      jasmine.objectContaining({ pricingId: '654654', price: 15000 })
    ]);
  });

  // -------------------------------------------------------------------------------------------
  // TESTS ADICIONALES

  it('should add a new marketplace detail config if none is found (setMarketplacePrices)', () => {
    //Arrange
    const newConfig: CampaignMarketplaceDetailConfig = {
      marketplaceId: 'NEW',
      availableFinanceModes: ['lease'],
      leaseAvailableChecked: true,
      loanAvailableChecked: false,
      saleAvailableChecked: false,
      thereIsLeaseGlobalInfo: true,
      thereIsLoanGlobalInfo: false,
      thereIsSaleGlobalInfo: false,
      leaseGlobalInfoChecked: false,
      loanGlobalInfoChecked: false,
      saleGlobalInfoChecked: false,
      pricings: [],
      loanPrices: [],
      salePrices: []
    };

    //Act
    service.setMarketplacePrices(newConfig);
    const storedConfig = service.getMarkeplacePricesDetailConfig('NEW');

    //Assert
    expect(storedConfig).toBeDefined();
    expect(storedConfig?.marketplaceId).toBe('NEW');
    expect(storedConfig?.leaseAvailableChecked).toBeTrue();
  });

  it('should do nothing if a marketplace detail config with the same marketplaceId already exists (setMarketplacePrices)', () => {
    //Arrange
    const existingDetails: CampaignMarketplaceDetail[] = [
      {
        marketplaceId: 'MKT',
        availableFinanceModes: ['lease'],
        pricings: [{ termInMonths: 12, monthFee: 100, pricingId: 'abc' }],
        loanPrices: [],
        salePrices: [],
        status: 'active',
        publicationDate: null,
        cancelDate: null,
        errorDetail: '',
        externalId: ''
      }
    ];

    // Se inicializa con un marketplace para que quede en this.marketplacesPricesConfig
    service.setAllMarketplacePrices(
      existingDetails,
      globalLeasePricings,
      globalSalePrices,
      globalLoanPricings
    );

    const newConfig: CampaignMarketplaceDetailConfig = {
      marketplaceId: 'MKT',
      availableFinanceModes: ['lease', 'loan'],
      leaseAvailableChecked: false,
      loanAvailableChecked: true,
      saleAvailableChecked: false,
      thereIsLeaseGlobalInfo: true,
      thereIsLoanGlobalInfo: true,
      thereIsSaleGlobalInfo: false,
      leaseGlobalInfoChecked: false,
      loanGlobalInfoChecked: false,
      saleGlobalInfoChecked: false,
      pricings: [],
      loanPrices: [{ termInMonths: 12, monthFee: 100, pricingId: 'newLoan' }],
      salePrices: []
    };

    //Act
    service.setMarketplacePrices(newConfig);

    //Assert
    // Esperamos que NO haya machacado la config original.
    // La implementación actual NO actualiza el item existente, solo hace push si no existe
    // Por tanto, revisamos si la config NO se ha sustituido.
    const storedConfig = service.getMarkeplacePricesDetailConfig('MKT');
    expect(storedConfig).toBeDefined();

    // Comprobamos que la propiedad leaseAvailableChecked siga estando en 'true'
    // tal cual la dejaba setAllMarketplacePrices por defecto cuando no había pricing global.
    // La original provenía de "availableFinanceModes: ['lease']"
    // y setAllMarketplacePrices => leaseAvailableChecked = true
    expect(storedConfig?.leaseAvailableChecked).toBeTrue();

    // Comprobamos que NO introdujo la nueva loanPrices
    expect(storedConfig?.loanPrices).toEqual(globalLoanPricings); 
    // Asignado por setAllMarketplacePrices, 
    // y no ha sido pisado por setMarketplacePrices
  });

  it('should update lease prices for an existing marketplace (setLeasePrices)', () => {
    //Arrange
    const campaignMarketplacesDetails: CampaignMarketplaceDetail[] = [
      {
        marketplaceId: 'MKT',
        availableFinanceModes: ['lease'],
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

    service.setAllMarketplacePrices(
      campaignMarketplacesDetails,
      globalLeasePricings,
      globalSalePrices,
      globalLoanPricings
    );

    const newLeasePrices: PricingDetail[] = [
      { termInMonths: 60, monthFee: 200, pricingId: 'new123' }
    ];

    //Act
    service.setLeasePrices('MKT', newLeasePrices);

    //Assert
    const result = service.getMarkeplacePrices('MKT');
    expect(result?.pricings).toEqual(newLeasePrices);
  });

  it('should do nothing if the marketplace does not exist (setLeasePrices)', () => {
    //Arrange
    const newLeasePrices: PricingDetail[] = [
      { termInMonths: 60, monthFee: 200, pricingId: 'nonExisting' }
    ];

    //Act
    service.setLeasePrices('NON_EXISTING', newLeasePrices);

    //Assert
    // No debe romper y no debe asignar nada
    const result = service.getMarkeplacePrices('NON_EXISTING');
    expect(result).toBeUndefined();
  });

  it('should set a single SalePrice for an existing marketplace (setSalePrice)', () => {
    //Arrange
    const details: CampaignMarketplaceDetail[] = [
      {
        marketplaceId: 'SMP',
        availableFinanceModes: ['sale'],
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

    service.setAllMarketplacePrices(details, globalLeasePricings, globalSalePrices, globalLoanPricings);

    const newSalePrice: SalePriceDetail = { pricingId: 'unique', price: 99999 };

    //Act
    service.setSalePrice('SMP', newSalePrice);

    //Assert
    const result = service.getMarkeplacePrices('SMP');
    expect(result?.salePrices).toEqual([newSalePrice]);
  });

  it('should toggle leaseGlobalInfoChecked and return or remove global lease pricing in getMarkeplacePrices', () => {
    //Arrange
    const details: CampaignMarketplaceDetail[] = [
      {
        marketplaceId: 'TOGGLE',
        availableFinanceModes: ['lease'],
        pricings: [], // Para que se detecte que no tiene custom pricing
        loanPrices: [],
        salePrices: [],
        status: 'active',
        publicationDate: null,
        cancelDate: null,
        errorDetail: '',
        externalId: ''
      }
    ];

    // Al no haber pricing local, setAllMarketplacePrices marcará leaseGlobalInfoChecked = true
    service.setAllMarketplacePrices(details, globalLeasePricings, globalSalePrices, globalLoanPricings);

    let result = service.getMarkeplacePrices('TOGGLE');
    // Si leaseGlobalInfoChecked está en true => transformMarketplace => [] en lease
    expect(result?.pricings).toEqual([]);

    //Act
    // Ahora forzamos a que leaseGlobalInfoChecked sea false
    service.setLeaseGlobalInfoChecked('TOGGLE', false);

    //Assert
    // Con leaseGlobalInfoChecked = false, getMarkeplacePrices debe devolver el leasePricing global
    result = service.getMarkeplacePrices('TOGGLE');
    expect(result?.pricings).toEqual(globalLeasePricings);
  });

  it('should toggle leaseAvailableChecked and update availableFinanceModes accordingly', () => {
    //Arrange
    const details: CampaignMarketplaceDetail[] = [
      {
        marketplaceId: 'CHK',
        availableFinanceModes: ['lease', 'sale'],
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

    service.setAllMarketplacePrices(details, globalLeasePricings, globalSalePrices, globalLoanPricings);

    //Act
    // Lo desactivamos
    service.setLeaseAvailableChecked('CHK', false);

    //Assert
    const cfgAfterUncheck = service.getMarkeplacePricesDetailConfig('CHK');
    expect(cfgAfterUncheck?.leaseAvailableChecked).toBeFalse();
    // Debe haberse quitado 'lease' de availableFinanceModes
    expect(cfgAfterUncheck?.availableFinanceModes).toEqual(['sale']);

    //Act
    // Lo volvemos a activar
    service.setLeaseAvailableChecked('CHK', true);

    //Assert
    const cfgAfterRecheck = service.getMarkeplacePricesDetailConfig('CHK');
    expect(cfgAfterRecheck?.leaseAvailableChecked).toBeTrue();
    expect(cfgAfterRecheck?.availableFinanceModes?.map(v => v.toLowerCase())).toContain('lease');
  });
});
