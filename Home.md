it('should sort leasingPricing by months when orderSelected is 0', () => {
  component.leasingPricing.Pricings = [
    { Calendar: '36 month', DownPayment: 0, Price: '', YearKms: 0, FinanceMode: '', Flag: '', PriceMonth: '', Car: '' },
    { Calendar: '12 month', DownPayment: 0, Price: '', YearKms: 0, FinanceMode: '', Flag: '', PriceMonth: '', Car: '' }
  ];
  component.orderSelected = 0;

  component.btnSortClick();

  const calendarA = parseInt(component.leasingPricing.Pricings[0].Calendar);
  const calendarB = parseInt(component.leasingPricing.Pricings[1].Calendar);
  expect(calendarA <= calendarB).toBeTrue();
  expect(component.currentOrder).toBe('months');
});

it('should sort leasingPricing by down payment when orderSelected is 1', () => {
  component.leasingPricing.Pricings = [
    { DownPayment: 3000, Calendar: '', Price: '', YearKms: 0, FinanceMode: '', Flag: '', PriceMonth: '', Car: '' },
    { DownPayment: 1000, Calendar: '', Price: '', YearKms: 0, FinanceMode: '', Flag: '', PriceMonth: '', Car: '' }
  ];
  component.orderSelected = 1;

  component.btnSortClick();

  expect(component.leasingPricing.Pricings[0].DownPayment <= component.leasingPricing.Pricings[1].DownPayment).toBeTrue();
  expect(component.currentOrder).toBe('down payment');
});
