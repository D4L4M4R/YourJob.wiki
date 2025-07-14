it('should call getPartners if code is empty', () => {
  const getPartnersSpy = spyOn(component, 'getPartners');
  component.deletePartner('Partner Name', '');
  expect(getPartnersSpy).toHaveBeenCalled();
});

it('should not call deletePartner if user cancels confirm dialog', () => {
  spyOn(window, 'confirm').and.returnValue(false);
  const getPartnersSpy = spyOn(component, 'getPartners');
  mockService.deletePartner = jasmine.createSpy().and.returnValue(of({}));

  component.deletePartner('Partner Name', '123');

  expect(mockService.deletePartner).not.toHaveBeenCalled();
  expect(getPartnersSpy).not.toHaveBeenCalled();
});

it('should call deletePartner and getPartners if user confirms', () => {
  spyOn(window, 'confirm').and.returnValue(true);
  const getPartnersSpy = spyOn(component, 'getPartners');
  mockService.deletePartner = jasmine.createSpy().and.returnValue(of({}));
  const dialogSpy = spyOn(component, 'openDialog');

  component.deletePartner('Partner Name', '123');

  expect(mockService.deletePartner).toHaveBeenCalledWith('123');
  expect(getPartnersSpy).toHaveBeenCalled();
  expect(dialogSpy).toHaveBeenCalledWith('Partner Partner Name deleted correctly');
});
