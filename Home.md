it('should sort leasingPricing by price when orderSelected is 2', () => {
  component.leasingPricing.Pricings = [
    { Price: '+50 €', Calendar: '', DownPayment: 0, YearKms: 0, FinanceMode: '', Flag: '', PriceMonth: '', Car: '' },
    { Price: '+100 €', Calendar: '', DownPayment: 0, YearKms: 0, FinanceMode: '', Flag: '', PriceMonth: '', Car: '' }
  ];
  component.orderSelected = 2;

  component.btnSortClick();

  const priceA = parseInt(component.leasingPricing.Pricings[0].Price.replace('+', '').replace(' €', ''));
  const priceB = parseInt(component.leasingPricing.Pricings[1].Price.replace('+', '').replace(' €', ''));
  expect(priceA <= priceB).toBeTrue();
  expect(component.currentOrder).toBe('price');
});

it('should sort leasingPricing by kms when orderSelected is 3', () => {
  component.leasingPricing.Pricings = [
    { YearKms: 10000, Price: '', Calendar: '', DownPayment: 0, FinanceMode: '', Flag: '', PriceMonth: '', Car: '' },
    { YearKms: 20000, Price: '', Calendar: '', DownPayment: 0, FinanceMode: '', Flag: '', PriceMonth: '', Car: '' }
  ];
  component.orderSelected = 3;

  component.btnSortClick();

  const kmsA = component.leasingPricing.Pricings[0].YearKms;
  const kmsB = component.leasingPricing.Pricings[1].YearKms;
  expect(kmsA <= kmsB).toBeTrue();
  expect(component.currentOrder).toBe('kms');
});
