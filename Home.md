it('should return false and initialize empty models when result is null', () => {
  const result = component.manageResult(null as any);

  expect(result).toBeFalse();
  expect(component.allDataModel!.offersCreateEmptyOffersVM).toBeDefined();
  expect(component.allDataModel!.offersCreateViewModel).toBeDefined();
});
