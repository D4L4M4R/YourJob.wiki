it('should return early in onSubmit if marketplaceId is not defined', () => {
  component.marketplaceId = undefined;

  // Espía para asegurarse de que NO se llama a nada más
  spyOn<any>(component, 'checkValidData');

  component.onSubmit();

  expect(component['checkValidData']).not.toHaveBeenCalled();
});

it('should call deletePricings when samePricesAsGlobals is true', () => {
  component.marketplaceId = '123';
  component.samePricesAsGlobals = true;
  component.campaignDetail = {
    id: 1,
    countrySource: 'ES'
  } as any;

  spyOn(component, 'checkValidData').and.returnValue(true);

  const mockDelete$ = of({});
  mockCampaignModificationService.deletePricings.and.returnValue(mockDelete$);

  component.onSubmit();

  expect(mockCampaignModificationService.deletePricings).toHaveBeenCalledWith(
    1, '123', 'ES', true, false
  );
});

it('should return early from onSubmit if checkValidData returns false', () => {
  component.marketplaceId = '123';
  component.samePricesAsGlobals = true;

  spyOn(component, 'checkValidData').and.returnValue(false);

  const mockDelete$ = of({});
  mockCampaignModificationService.deletePricings.and.returnValue(mockDelete$);

  component.onSubmit();

  expect(mockCampaignModificationService.deletePricings).not.toHaveBeenCalled();
});
