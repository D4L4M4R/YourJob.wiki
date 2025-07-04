it('should call deletePricings when samePricesAsGlobals is true', () => {
  component.marketplaceId = '123';
  component.samePricesAsGlobals = true;

  // Este objeto debe tener al menos `id` y `countrySource`
  component.campaignDetail = {
    id: '1',
    countrySource: 'ES'
  } as any;

  spyOn(component, 'checkValidData').and.returnValue(true);
  mockCampaignModificationService.deletePricings.and.returnValue(of({}));

  component.onSubmit();

  expect(mockCampaignModificationService.deletePricings).toHaveBeenCalledWith(
    '1', '123', 'ES', true, false
  );
});
