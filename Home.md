const orderDetailMock: IOrderViewModel = {
  id: 1,
  owner: 'testOwner',
  omegaId: 'omega123',
  mkOrderId: 'MK123',
  orderStatus: 'Pending',
  campaignInfo: {
    campaignCountryId: 'ES',
    campaignOmegaId: 'omega123',
    campaignName: 'Test Campaign'
  },
  marketplaceType: 'Amz',
  amazonBillingAgreementId: 'BA123',
  countryMarketplaceId: 'CMP123',
  guidIdentification: 'GUID123',
  estimatedDeliveryDate: new Date(),
  kmatDelivery: '12345',
  numberPlate: '1234ABC',
  insuranceReference: 'INS123',
  iban: 'ES7620770024003102575766',
  accountName: 'John Doe',
  startDate: new Date(),
  vehicleReadinessDate: new Date(),
  countryURI: 'https://test-country-uri.com',
  countryValidationDate: new Date(),
  cancelationReason: 'Client canceled',
  returnInformation: {
    kmrunatReturnRequestDay: '50000',
    damageConditions: 'None',
    returnOutcome: 'Completed',
    returnOutcomeDay: new Date(),
    returnDate: new Date(),
    address1: 'Street 1',
    address2: 'Floor 2',
    businessName: 'Test S.L.',
    city: 'Madrid',
    fulfilmentType: 'Home',
    locationCode: 'LC123',
    postCode: '28001'
  },
  orderPricingInfo: {
    pricingId: 'P123',
    price: 20000,
    monthFee: 300,
    termInMonths: 36,
    yearKms: 10000
  }
} as any;
