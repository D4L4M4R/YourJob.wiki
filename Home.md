it('should return false in checkValidData if no pricing options are selected when samePricesAsGlobals is false', () => {
  component.samePricesAsGlobals = false;
  component.campaignMarketplaceDetailConfig = {
    leaseAvailableChecked: false,
    loanAvailableChecked: false,
    saleAvailableChecked: false
  } as any;

  spyOn<any>(component, 'openDialog');

  const result = (component as any).checkValidData();

  expect(result).toBeFalse();
  expect(component['openDialog']).toHaveBeenCalledWith("If you check the 'Different prices for this marketplace' option you need to select at least one option of price available.");
});


it('should return false in checkValidData if leasePricingNeeded is true', () => {
  component.samePricesAsGlobals = false;
  component.campaignMarketplaceDetailConfig = {
    leaseAvailableChecked: true,
    loanAvailableChecked: false,
    saleAvailableChecked: false,
    leasePricingNeeded: true
  } as any;

  spyOn<any>(component, 'openDialog');

  const result = (component as any).checkValidData();

  expect(result).toBeFalse();
  expect(component['openDialog']).toHaveBeenCalledWith('If you select the available Lease option, you need to fill at least one price.');
});


it('should return false in checkValidData if salePricingNeeded or sale form invalid', () => {
  component.samePricesAsGlobals = false;

  const invalidFormGroup = new FormGroup({});
  spyOn(component.mainForm, 'get').and.returnValue(invalidFormGroup);
  spyOnProperty(invalidFormGroup, 'valid', 'get').and.returnValue(false);

  component.campaignMarketplaceDetailConfig = {
    leaseAvailableChecked: false,
    loanAvailableChecked: false,
    saleAvailableChecked: true,
    salePricingNeeded: true,
    checkSalePricingValid: true
  } as any;

  spyOn<any>(component, 'openDialog');

  const result = (component as any).checkValidData();

  expect(result).toBeFalse();
  expect(component['openDialog']).toHaveBeenCalledWith('Sale data is not valid.');
});


it('should return true in checkValidData when valid configuration is provided', () => {
  component.samePricesAsGlobals = false;

  const validFormGroup = new FormGroup({});
  spyOn(component.mainForm, 'get').and.returnValue(validFormGroup);
  spyOnProperty(validFormGroup, 'valid', 'get').and.returnValue(true);

  component.campaignMarketplaceDetailConfig = {
    leaseAvailableChecked: true,
    loanAvailableChecked: false,
    saleAvailableChecked: true,
    leasePricingNeeded: false,
    loanPricingNeeded: false,
    salePricingNeeded: false,
    checkSalePricingValid: true
  } as any;

  const result = (component as any).checkValidData();

  expect(result).toBeTrue();
});
