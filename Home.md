it('should open modal with lease pricing data when pricingType is lease', () => {
  const fakeLeasePricings = [{ pricingId: 'lease1' }] as any;
  component.campaignLeasePricings = fakeLeasePricings;

  // Simula un clic (posición del botón)
  const mockEvent = {
    target: {
      getBoundingClientRect: () => ({ left: 100 })
    }
  } as MouseEvent;

  const popupSpy = spyOn(component['popupService'], 'openPopup').and.returnValue(of([]));

  component.openModal(mockEvent, PricingType.lease);

  expect(popupSpy).toHaveBeenCalledWith(
    'Global lease pricings',
    PricingType.lease,
    fakeLeasePricings,
    150,
    100
  );
});


it('should open modal with loan pricing data when pricingType is loan', () => {
  const fakeLoanPricings = [{ pricingId: 'loan1' }] as any;
  component.campaignLoanPrices = fakeLoanPricings;

  const mockEvent = {
    target: {
      getBoundingClientRect: () => ({ left: 200 })
    }
  } as MouseEvent;

  const popupSpy = spyOn(component['popupService'], 'openPopup').and.returnValue(of([]));

  component.openModal(mockEvent, PricingType.loan);

  expect(popupSpy).toHaveBeenCalledWith(
    'Global loan pricings',
    PricingType.loan,
    fakeLoanPricings,
    150,
    200
  );
});

it('should open modal with sale pricing data when pricingType is sale', () => {
  const fakeSalePricings = [{ pricingId: 'sale1' }] as any;
  component.campaignSalePrices = fakeSalePricings;

  const mockEvent = {
    target: {
      getBoundingClientRect: () => ({ left: 300 })
    }
  } as MouseEvent;

  const popupSpy = spyOn(component['popupService'], 'openPopup').and.returnValue(of([]));

  component.openModal(mockEvent, PricingType.sale);

  expect(popupSpy).toHaveBeenCalledWith(
    'Global sale pricings',
    PricingType.sale,
    fakeSalePricings,
    150,
    300
  );
});
