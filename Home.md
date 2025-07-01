  it('should emit onEditItem with index when editPricing is called', () => {
    const index = 2;
    component.index = index;

    spyOn(component.onEditItem, 'emit');

    component.editPricing();

    expect(component.onEditItem.emit).toHaveBeenCalledOnceWith(index);
  });
