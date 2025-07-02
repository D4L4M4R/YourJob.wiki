it('should call setFormStatus and setCurrentPricing on addItem()', () => {
  component.addItem();

  expect(mockService.setFormStatus).toHaveBeenCalledWith(jasmine.anything(), PricingType.lease);
  expect(mockService.setCurrentPricing).toHaveBeenCalledWith({
    index: -1,
    data: undefined,
    type: PricingType.lease
  });
});
