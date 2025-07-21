it('should unsubscribe on ngOnDestroy', () => {
  component.sub = { unsubscribe: jasmine.createSpy() } as any;
  component.sub2 = { unsubscribe: jasmine.createSpy() } as any;

  component.ngOnDestroy();

  expect(component.sub!.unsubscribe).toHaveBeenCalled();
  expect(component.sub2!.unsubscribe).toHaveBeenCalled();
});

it('should show error dialog and navigate back on resolver error', () => {
  const mockDialog = spyOn(component as any, 'openDialog');
  const mockNavigate = spyOn(component['router'], 'navigate');
  
  component['route'].data = of({
    ownerDataResolver: {
      error: 'Fake error'
    }
  });

  component.ngOnInit();

  expect(mockDialog).toHaveBeenCalledWith('Fake error');
  expect(mockNavigate).toHaveBeenCalledWith(['/owners']);
});

it('should assign owner and customAttributes on success', () => {
  component['route'].data = of({
    ownerDataResolver: {
      owner: {
        customAttributesKeys: 'foo,bar,baz'
      }
    }
  });

  component.ngOnInit();

  expect(component.owner).toBeTruthy();
  expect(component.customAttributes).toEqual(['bar', 'baz', 'foo']); // sorted
});

it('should split and sort custom attributes correctly', () => {
  const result = component.splitCustomAttributes('z,b,a');
  expect(result).toEqual(['a', 'b', 'z']);
});

it('should navigate to country delegations on showCountryDelegations', () => {
  component.owner = { countryCode: 'ES' } as any;
  const routerSpy = spyOn(component['router'], 'navigate');

  component.showCountryDelegations();

  expect(routerSpy).toHaveBeenCalledWith(['/owners', 'ES', 'countryDelegations']);
});

it('should navigate back on onBack', () => {
  const routerSpy = spyOn(component['router'], 'navigate');
  component.onBack();
  expect(routerSpy).toHaveBeenCalledWith(['/owners']);
});

it('should call getOwner and assign data', () => {
  const fakeOwner = { countryCode: 'ES' };
  const ownerServiceSpy = spyOn(component['ownerService'], 'getOwner').and.returnValue(of(fakeOwner as any));

  component.getOwner('ES');

  expect(ownerServiceSpy).toHaveBeenCalledWith('ES');
  expect(component.owner).toEqual(fakeOwner as any);
});
