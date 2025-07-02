it('should remove item from formArray and reset status on deleteItem()', () => {
  const spyRemove = spyOn(component.formArray, 'removeAt');
  const campaignStatusService = jasmine.createSpyObj('CampaignModificationFormStatusService', ['setFormStatuses']);
  (component as any).campaignModificationFormStatusService = campaignStatusService;

  component.deleteItem(0);

  expect(spyRemove).toHaveBeenCalledWith(0);
  expect(mockService.setFormStatus).toHaveBeenCalledWith(0, PricingType.lease);
  expect(mockService.setCurrentPricing).toHaveBeenCalledWith({ index: -1, data: undefined, type: PricingType.lease });
  expect(campaignStatusService.setFormStatuses).toHaveBeenCalled();
});
