  it('should sort leasingPricing by months when orderSelected is 0', () => {
    component.orderSelected = 0;
    component.btnSortClick();

    const monthsA = parseInt(component.leasingPricing.Pricings[0].Calendar);
    const monthsB = parseInt(component.leasingPricing.Pricings[1]?.Calendar ?? '999');
    expect(monthsA <= monthsB).toBeTrue();
    expect(component.currentOrder).toBe('months');
  });

  it('should sort leasingPricing by down payment when orderSelected is 1', () => {
    component.orderSelected = 1;
    component.btnSortClick();

    const dpA = component.leasingPricing.Pricings[0].DownPayment;
    const dpB = component.leasingPricing.Pricings[1]?.DownPayment ?? Number.MAX_VALUE;
    expect(dpA <= dpB).toBeTrue();
    expect(component.currentOrder).toBe('down payment');
  });

  it('should sort leasingPricing by price when orderSelected is 2', () => {
    component.leasingPricing.Pricings[0].Price = '+50 €';
    component.leasingPricing.Pricings[1].Price = '+100 €';
    component.orderSelected = 2;

    component.btnSortClick();

    const priceA = parseInt(component.leasingPricing.Pricings[0].Price.replace('+', '').replace(' €', ''));
    const priceB = parseInt(component.leasingPricing.Pricings[1].Price.replace('+', '').replace(' €', ''));
    expect(priceA <= priceB).toBeTrue();
    expect(component.currentOrder).toBe('price');
  });

  it('should sort leasingPricing by kms when orderSelected is 3', () => {
    component.leasingPricing.Pricings[0].YearKms = 10000;
    component.leasingPricing.Pricings[1].YearKms = 20000;
    component.orderSelected = 3;

    component.btnSortClick();

    const kmsA = component.leasingPricing.Pricings[0].YearKms;
    const kmsB = component.leasingPricing.Pricings[1]?.YearKms ?? Number.MAX_VALUE;
    expect(kmsA <= kmsB).toBeTrue();
    expect(component.currentOrder).toBe('kms');
  });

  it('should reset orderSelected to 0 when it reaches the end', () => {
    component.orderSelected = 3;
    component.btnSortClick(); // ejecuta 'kms', deja orderSelected en 4 → se resetea a 0

    expect(component.orderSelected).toBe(0);
  });
