it('should load partner and settings', () => {
  const partnerMock = {
    code: 'ABC123',
    name: 'Partner Example',
    settings: {
      setting1: 'value1',
      setting2: 'value2'
    }
  };

  // Espiar openDialog para que no falle si se llama
  spyOn<any>(component, 'onSaveError');
  spyOn(console, 'log'); // silenciar console.log opcionalmente

  mockService.getPartner.and.returnValue(of(partnerMock));

  component.getPartner('ABC123');

  expect(mockService.getPartner).toHaveBeenCalledWith('ABC123');
  expect(component.partner).toEqual(partnerMock);
  expect(component.partnerSettings.length).toBe(2);
  expect(component.partnerSettings).toContain({ name: 'setting1', value: 'value1' });
  expect(component.partnerSettings).toContain({ name: 'setting2', value: 'value2' });
});


it('should call onSaveError if getPartner fails', () => {
  const errorMock = { friendlyMessage: 'Some error' };
  const onSaveErrorSpy = spyOn<any>(component, 'onSaveError');

  mockService.getPartner.and.returnValue(of().pipe(() => { throw errorMock }));

  component.getPartner('FAIL');

  expect(onSaveErrorSpy).toHaveBeenCalledWith(errorMock);
});
