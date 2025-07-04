  it('should return of(null) if popup is already open', (done) => {
    (service as any).isPopupOpen = true;

    service.openPopup('Already Open', PricingType.lease).subscribe(value => {
      expect(value).toBeNull();
      done();
    });
  });


  it('should create and configure popup correctly when none is open', () => {
    const result$ = service.openPopup('Lease Popup', PricingType.lease, ['data'], 100, 200);

    expect(resolverSpy.resolveComponentFactory).toHaveBeenCalled();
    expect(fakeInstance.title).toBe('Lease Popup');
    expect(fakeInstance.priceType).toBe(PricingType.lease);
    expect(fakeInstance.data).toEqual(['data']);
    expect(fakeInstance.positionTop).toBe(100);
    expect(fakeInstance.positionLeft).toBe(200);
    expect((service as any).isPopupOpen).toBeTrue();
    expect(result$).toBeTruthy();
  });


  it('should emit value through returned observable when onCloneItem emits', (done) => {
    const result$ = service.openPopup('Emit Test', PricingType.sale);

    const emittedValue = { clone: 'test' };

    result$.subscribe(value => {
      expect(value).toEqual(emittedValue);
      done();
    });

    fakeInstance.onCloneItem.next(emittedValue);
  });
});
