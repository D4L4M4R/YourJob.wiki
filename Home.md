  it('should return of(null) if popup is already open', () => {
    (service as any).isPopupOpen = true;

    const result$ = service.openPopup('Test Title', PricingType.lease);

    result$.subscribe(value => {
      expect(value).toBeNull();
    });
  });

  it('should create and configure popup component correctly', () => {
    (service as any).isPopupOpen = false;

    const factoryMock = {
      create: () => fakeComponentRef
    };

    resolverSpy.resolveComponentFactory.and.returnValue(factoryMock as any);

    const result$ = service.openPopup('Test Title', PricingType.lease, ['data'], 100, 200);

    expect(resolverSpy.resolveComponentFactory).toHaveBeenCalled();
    expect(appRefSpy.attachView).toHaveBeenCalledWith(fakeComponentRef.hostView);
    expect((service as any).isPopupOpen).toBeTrue();
    expect(fakeComponentInstance.title).toBe('Test Title');
    expect(fakeComponentInstance.priceType).toBe(PricingType.lease);
    expect(fakeComponentInstance.data).toEqual(['data']);
    expect(fakeComponentInstance.positionTop).toBe(100);
    expect(fakeComponentInstance.positionLeft).toBe(200);
  });

  it('should emit value from onCloneItem observable', (done) => {
    (service as any).isPopupOpen = false;

    const factoryMock = {
      create: () => fakeComponentRef
    };

    resolverSpy.resolveComponentFactory.and.returnValue(factoryMock as any);

    const result$ = service.openPopup('Title', PricingType.sale);

    const emittedValue = { clone: true };

    result$.subscribe(value => {
      expect(value).toEqual(emittedValue);
      done();
    });

    fakeComponentInstance.onCloneItem.next(emittedValue);
  });
});
