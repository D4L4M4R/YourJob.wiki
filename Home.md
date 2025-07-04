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
