En:

mockService.getPartner.and.returnValue(of({}));

Tengo este error:

Argument of type 'Observable<{}>' is not assignable to parameter of type 'Observable<Partner | EntityTrackerError>'.
  Type '{}' is not assignable to type 'Partner | EntityTrackerError'.ts(2345)

Y en:

  it('should load partner and settings', () => {
    const partnerMock = {
      code: 'ABC123',
      name: 'Partner Example',
      settings: {
        setting1: 'value1',
        setting2: 'value2'
      }
    };

    spyOn<any>(component, 'onSaveError');
    spyOn(console, 'log');

    mockService.getPartner.and.returnValue(of(partnerMock));

    component.getPartner('ABC123');

    expect(mockService.getPartner).toHaveBeenCalledWith('ABC123');
    expect(component.partner).toEqual(partnerMock);
    expect(component.partnerSettings.length).toBe(2);
    expect(component.partnerSettings).toContain({ name: 'setting1', value: 'value1' });
    expect(component.partnerSettings).toContain({ name: 'setting2', value: 'value2' });
  });

en partnerMock tengo este error:

Argument of type 'Observable<{ code: string; name: string; settings: { setting1: string; setting2: string; }; }>' is not assignable to parameter of type 'Observable<Partner | EntityTrackerError>'.
  Type '{ code: string; name: string; settings: { setting1: string; setting2: string; }; }' is not assignable to type 'Partner | EntityTrackerError'.
    Type '{ code: string; name: string; settings: { setting1: string; setting2: string; }; }' is missing the following properties from type 'Partner': id, Code, locale, CountrySource, and 4 more.ts(2345)