  it('should clean sale prices', () => {
    config.SetSalePrices([{ pricingId: 'S1', price: 100, priceExcludingTaxes: 82.64, type: 'cash' }]);
    config.CleanSalePrices();
    expect(config.salePrices).toBeUndefined();
  });

  it('should set sale prices', () => {
    const salePrices: SalePriceDetail[] = [{ pricingId: 'S1', price: 100, priceExcludingTaxes: 82.64, type: 'cash' }];
    config.SetSalePrices(salePrices);
    expect(config.salePrices).toEqual(salePrices);
  });

  it('should clean lease prices', () => {
    config.SetLeasePrices([{ pricingId: 'L1', monthFee: 300, downPayment: 0, termInMonths: 36 } as PricingDetail]);
    config.CleanLeasePrices();
    expect(config.pricings).toBeUndefined();
  });

  it('should set lease prices', () => {
    const leasePrices: PricingDetail[] = [{ pricingId: 'L1', monthFee: 300, downPayment: 0, termInMonths: 36 }];
    config.SetLeasePrices(leasePrices);
    expect(config.pricings).toEqual(leasePrices);
  });

  it('should clean loan prices', () => {
    config.SetLoanPrices([{ pricingId: 'LN1', termInMonths: 48, downPayment: 1000 } as LoanDetail]);
    config.CleanLoanPrices();
    expect(config.loanPrices).toBeUndefined();
  });

  it('should set loan prices', () => {
    const loanPrices: LoanDetail[] = [{ pricingId: 'LN1', termInMonths: 48, downPayment: 1000 }];
    config.SetLoanPrices(loanPrices);
    expect(config.loanPrices).toEqual(loanPrices);
  });
