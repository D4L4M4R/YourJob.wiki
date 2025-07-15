  it('should delete country delegation if confirmed', () => {
    spyOn(window, 'confirm').and.returnValue(true);
    spyOn(component, 'getData');
    spyOn(component as any, 'openDialog');

    component.ownerCode = 'ES';
    mockService.deleteCountryDelegation.and.returnValue(of({}));

    component.deleteCountryDelegation(5);

    expect(mockService.deleteCountryDelegation).toHaveBeenCalledWith('ES', 5);
    expect(component.getData).toHaveBeenCalled();
    expect((component as any).openDialog).toHaveBeenCalledWith('Country delegation 5 deleted correctly');
  });


Dice esto:

Argument of type 'Observable<{}>' is not assignable to parameter of type 'Observable<void | EntityTrackerError>'.
  Type '{}' is not assignable to type 'void | EntityTrackerError'.ts(2345)