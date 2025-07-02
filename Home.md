  it('should return mileage unit if present in master data', () => {
    component.pricingType = PricingType.lease;
    component.mileageUnits = [{ code: 'KM', value: 'Kilometers' }];
    component.pricing = {
      annualMileageUnit: 'KM'
    } as PricingDetail;

    const result = component.getMileageUnitTextToShow();
    expect(result).toBe('KM');
  });


  it('should return mileage unit even if not in master data', () => {
    component.pricingType = PricingType.loan;
    component.mileageUnits = [{ code: 'MI', value: 'Miles' }];
    component.pricing = {
      annualMileageUnit: 'UNKNOWN'
    } as PricingDetail;

    const result = component.getMileageUnitTextToShow();
    expect(result).toBe('UNKNOWN');
  });

  it('should return dash if pricingType is not lease or loan', () => {
    component.pricingType = PricingType.sale;
    component.pricing = {
      annualMileageUnit: 'KM'
    } as PricingDetail;
    component.mileageUnits = [{ code: 'KM', value: 'Kilometers' }];

    const result = component.getMileageUnitTextToShow();
    expect(result).toBe('-');
  });

  it('should return dash if annualMileageUnit is empty', () => {
    component.pricingType = PricingType.lease;
    component.pricing = {
      annualMileageUnit: ''
    } as PricingDetail;
    component.mileageUnits = [{ code: 'KM', value: 'Kilometers' }];

    const result = component.getMileageUnitTextToShow();
    expect(result).toBe('-');
  });
