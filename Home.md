it('should update countryId and call loadInfo in onNewCriteria', () => {
    spyOn(component as any, 'loadInfo');
    component.onNewCriteria({ countryId: 'FR' });

    expect(component.countryId).toBe('FR');
    expect(component['loadInfo']).toHaveBeenCalled();
  });